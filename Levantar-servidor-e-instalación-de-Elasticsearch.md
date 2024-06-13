# Instalación Elasticsearch Ubuntu

## 1 Iniciar sesión en tu servidor 
* Ubicar en tu equipo el archivo `.pem` desde terminal.
* Una vez ubicado el archivo corremos el siguiente comando para iniciar el servidor `-i "TUARCHIVO.pem" ubuntu@IP.us-east-2.compute.amazonaws.com`
* si todo es correcto, se inicia el servidor y podrás ver en tu terminal el root, ejemplo: `ubuntu@TUIP`
* _Opcional_ : _generar carpeta en donde se guardara Elasticsearch, sino se generan guardara en la raiz_

## 2 instalación JAVA y Elasticsearch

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

3 Levantar Elastricsearh

* Para levantaar el servicio de Elasticsearch debemos correr el siguiente comando: `./bin/elasticsearch`