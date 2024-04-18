Leaftracker uses the Repository pattern for storing data and I may venture into CQRS for retrieval. For the backend I'll be looking at:

- Elasticsearch
- ArangoDB

These are used extensively on SuttaCentral.net and I'd like to get to know both. I'll share anything I learn here.

# Elasticsearch

### Elasticsearch uses optimistic concurrency:

https://www.elastic.co/guide/en/elasticsearch/reference/current/optimistic-concurrency-control.html

> Elasticsearch can then use the sequence number of operations to make sure a newer document version is never overridden by a change that has a smaller sequence number assigned to it.

### Elasticsearch can be backed up

https://www.elastic.co/guide/en/elasticsearch/reference/current/snapshot-restore.html

### Python has 2 APIs

The "thin layer" API:

https://elasticsearch-py.readthedocs.io/en/latest/

The "domain specific language" API:

https://elasticsearch-dsl.readthedocs.io/en/latest/