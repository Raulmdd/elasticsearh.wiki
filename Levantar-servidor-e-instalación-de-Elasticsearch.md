# Instalación Elasticsearch Ubuntu

## 1 instalación JAVA y Elasticsearch

***
Instalación Java

* como primera instancia necesitamos instalar JAVA ya que elasticsearch funciona con Lucene.

`sudo apt install -y default-jdk`

* Verificar version instalada

`javac --version`

***
Instalación Elasticsearh

* Debemos correr los siguientes comandos:

`wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.17.21-linux-x86_64.tar.gz`

`wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.17.21-linux-x86_64.tar.gz.sha512`

* Compara el SHA del `.tar.gz` archivo descargado y la suma de comprobación publicada, que debería generar `elasticsearch-{version}-linux-x86_64.tar.gz: OK.`

`shasum -a 512 -c elasticsearch-7.17.21-linux-x86_64.tar.gz.sha512`

* Este directorio se conoce como `$ES_HOME`

`tar -xzf elasticsearch-7.17.21-linux-x86_64.tar.gz`

`cd elasticsearch-7.17.21/`

* Siguiendo estos pasos deberíamos tener lista la instalación de Elasticsearch

2 Levantar Elastricsearh

* Para levantaar el servicio de Elasticsearch debemos correr el siguiente comando: `./bin/elasticsearch`