Leaftracker uses the Repository pattern for storing data and I may venture into CQRS for retrieval. For the backend I'll be looking at:

- Elasticsearch
- ArangoDB

These are used extensively on SuttaCentral.net and I'd like to get to know both. I'll share anything I learn here.

# Elasticsearch & Kibana

When presented with a request from Kibana for an enrollment token, you might need to set the password. On my machine:

`sudo /usr/share/elasticsearch/bin/elasticsearch-reset-password -i -u elastic --url https://localhost:9200`
