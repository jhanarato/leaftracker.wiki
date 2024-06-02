_2 June 2024_

# The Project so Far

By October last year I had the *repository*, *unit-of-work*, *service-layer* and *aggregate* patterns implemented in Python, following the first part [Architecture Patterns with Python](http://www.cosmicpython.com/) book. I then got distracted by another project and got back here in April. Since then I've learned a little about Elasticsearch and decided to use it to persist the data. I also plan to develop a user interface in Gnome, but for now I'm focusing on storing data.

# TDD & Refactoring

I've adopted test-driven design and refactoring, with "many small steps" and found myself reverting changes again and again. So the number of lines of code doesn't reflect the amount of work involved. In particular, splitting the responsibilities between the Elasticsearch unit-of-work and repository classes was especially difficult. A lot was moved back and forth before I was happy with the overall structure. Elasticsearch does not have transactions, so the design is somewhat different to the book whilst maintaining similar abstractions. The main abstractions are expressed as protocol classes. Let us first have a look at those.

# Protocols

The `UnitOfWork` and `Repository` patterns are intentionally coupled and work together. Here are the interfaces expressed as protocols:

```py
# leaftracker/service_layer/unit_of_work.py
class UnitOfWork(Protocol):
    def __enter__(self) -> Self: ...

    def __exit__(self, *args): ...

    def commit(self) -> None: ...

    def rollback(self) -> None: ...

    def batches(self) -> BatchRepository: ...

    def sources(self) -> SourceRepository: ...

    def species(self) -> SpeciesRepository: ...

# leaftracker/adapters/repository.py
class SpeciesRepository(Protocol):
    def add(self, species: Species): ...

    def get(self, reference: str) -> Species | None: ...
```

I have several repositories planned, but I've only implemented the SpeciesRepository at this point.

# The ElasticsearchUnitOfWork class

Again, this was test-driven and certainly didn't come to mind fully formed. It did turn out to be very simple in the end.

```py
# leaftracker/service_layer/elastic_uow.py
class ElasticUnitOfWork:
    def __init__(self, index_prefix: str = ""):
        self._species = SpeciesRepository(index_prefix + SPECIES_INDEX)

    def __enter__(self) -> Self:
        return self

    def __exit__(self, *args):
        self.rollback()

    def commit(self) -> None:
        self._species.commit()

    def rollback(self) -> None:
        self._species.rollback()

    def batches(self) -> BatchRepository:  # type: ignore
        pass

    def sources(self) -> SourceRepository:  # type: ignore
        pass

    def species(self) -> SpeciesRepository:
        return self._species
```

This could actually be more generic, but I haven't got that far. All it cares about is that our repositories implement their own `commit()` and `rollback()` methods. There is of course the possibility that one repository could commit and another fail, but I don't have transactions to work with so we'll accept the risk. 

# The SpeciesRepository

Here's where we get into the Elasticsearch code. There's a bit more flesh here, but it's not overly complicated. We're setting the index mappings and adding/retrieving documents.

To start with we have a couple of constants for the Elasticsearch index. "Mappings" are essentially schemas.

```py
SPECIES_INDEX = "species"

SPECIES_MAPPINGS = {
    "properties": {
        "genus": {"type": "text"},
        "species": {"type": "text"},
    }
}
```


I've used a couple of functions to translate model objects into Elasticsearch documents and back again.

```py
def document_to_species(document: Document) -> Species:
    return Species(
        reference=document.document_id,
        name=ScientificName(
            genus=document.source["genus"],
            species=document.source["species"]
        )
    )


def species_to_document(species: Species) -> Document:
    return Document(
        document_id=species.reference,
        source={
            "genus": species.scientific_names[0].genus,
            "species": species.scientific_names[0].species,
        }
    )
```

Now we implement the `SpeciesRepository` protocol. We commit and rollback the changes for this particular repository and our unit of work will call them as needed. My `Index` class wraps the [Elasticsearch Python API](https://elasticsearch-py.readthedocs.io). Note that we need to refresh the index when we add documents in order to make them immediately available. Generally you shouldn't use Elasticsearch like this as a refresh has major performance implications, but for my purposes in a single user application it's fine.

```py
class SpeciesRepository:
    def __init__(self, index_name: str = SPECIES_INDEX):
        self.index = Index(index_name, SPECIES_MAPPINGS)
        self.index.create()

        self._added: list[Species] = []

    def add(self, species: Species):
        self._added.append(species)

    def get(self, reference: str) -> Species | None:
        try:
            document = self.index.get_document(reference)
        except NotFoundError:
            return None

        return document_to_species(document)

    def added(self) -> list[Species]:
        return self._added

    def commit(self):
        for species in self.added():
            document = species_to_document(species)
            species.reference = self.index.add_document(document)

        self.index.refresh()
        self._added.clear()

    def rollback(self):
        self._added.clear()
```

# The Payoff

So all of this scaffolding - why bother? And what is the `Species` class I've referred to above? Well, it's this:

```py
class Species:
    def __init__(self, name: ScientificName, reference: str | None = None):
        self.reference = reference
        self.scientific_names: list[ScientificName] = [name]
        self.common_names: list[str] = []
        self.web_references: list[WebReference] = []
        self.photos: list[Photo] = []

    def __repr__(self):
        return f"<Species {self.reference}>"

    def __eq__(self, other):
        if not isinstance(other, Species):
            return False
        return other.reference == self.reference

    def __hash__(self):
        return hash(self.reference)

    def new_scientific_name(self, name: ScientificName):
        self.scientific_names.append(name)

    def current_scientific_name(self) -> ScientificName:
        return self.scientific_names[-1]
```

It's a pure Python class with a few dependencies on the standard library, mainly the dataclasses. It represents an entity in the domain. From time to time a species will have it's scientific name changed. I refer to it as a "scientific name" since our domain is revegetation. Sometimes I'll need to order the same plant, but it has a new name, or the name changes after it has been planted in a plot. 

A "species" is an entity [in DDD speak](https://martinfowler.com/bliki/EvansClassification.html) whilst we can model our scientific names as value objects. 

We're not writing software for taxonomists, so our "ubiquitous language" doesn't refer to this as a "taxon name". Taxonomy is a complicated domain in itself, and renaming a plant has [all sorts of rules and logic behind it](https://florabase.dbca.wa.gov.au/search/current/743). 

Our scaffolding lets us model species and how they change over time and interact with other parts of the domain. When we use the `Species` class in the service layer we only refer to the `UnitOfWork` protocol, not its Elasticsearch implementation. When we rename a species, we don't need to know that an index refresh is required to make the changes available for retrieval. So what does that look like?

# The Service Layer

The use cases are implemented in such a way as to not expose the domain to the client code. Here's how we manage our species:

```py
def add_species(genus: str, species: str, uow: UnitOfWork) -> str:
    species = Species(
        ScientificName(genus=genus, species=species)
    )

    with uow:
        uow.species().add(species)
        uow.commit()

    return species.reference


def rename_species(reference: str, genus: str, species: str, uow: UnitOfWork) -> None:
    new_name = ScientificName(genus=genus, species=species)

    with uow:
        species = uow.species().get(reference)
        species.new_scientific_name(new_name)
        uow.commit()
```

No mention of Elasticsearch at all! And we can test these functions with a fake or two:

```py
def test_rename_species():
    uow = FakeUnitOfWork()
    reference = add_species("Baumea", "juncea", uow)
    assert reference == "species-0001"
    species = uow.species().get("species-0001")
    assert species.current_scientific_name() == ScientificName("Baumea", "juncea")
    rename_species("species-0001", "Machaerina", "juncea", uow)
    species = uow.species().get("species-0001")
    assert species.current_scientific_name() == ScientificName("Machaerina", "juncea")
```

# Conclusion

I've dipped my toe into the deep pool that is Domain Driven Design. My domain is fairly simple, but could become more complex over time as features are added. I have not yet hooked up everything to a user interface but I can see how that can be a thin layer over a feature-rich model. I haven't gone so far as to introduce an event bus, as described in Part 2 of *Architecture Patterns with Python*. That could be interesting, but I wanted to limit the scope.

Also to keep in mind: there are holes everywhere. It all hangs together, but some things won't be persisted, many errors will be ignored and so forth. As the application side of things comes together I'll fill in the holes as I go. 

