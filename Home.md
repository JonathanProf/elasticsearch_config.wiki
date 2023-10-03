Welcome to the elasticsearch_config wiki!
# Configuración inicial
```bash
sudo docker run --name es02 --net elastic -v /mnt/NAS_PATENTES/elasticsearch_volume:/usr/share/elasticsearch/data -p 9200:9201 -p 9300:9301 -e "discovery.type=single-node" -t docker.elastic.co/elasticsearch/elasticsearch:8.5.2
```