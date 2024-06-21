# Instalación Elasticsearch y JAVA - Ubuntu

Instalación JAVA

* Como primera instancia necesitamos instalar JAVA ya que elasticsearch funciona con Lucene.

* Actualizamos el indice de paquetes apt para la descarga

```bash
sudo apt update
```

instalamos JAVA
```bash
sudo apt install -y default-jdk 
```

* Verificar version instalada

```bash
java --version
```

***

Instalación Elasticsearh

* Para hacer la instalación debemos correr los siguientes comandos:

```bash
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-8.14.1-linux-x86_64.tar.gz
```
* Descargar archivo sh512

```bash
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-8.14.1-linux-x86_64.tar.gz.sha512
```

* Compara el SHA del `.tar.gz` archivo descargado y la suma de comprobación publicada, que debería generar `elasticsearch-{version}-linux-x86_64.tar.gz: OK.`

```bash
shasum -a 512 -c elasticsearch-7.17.21-linux-x86_64.tar.gz.sha512
```

* Este directorio se conoce como `$ES_HOME`

```bash
tar -xzf elasticsearch-7.17.21-linux-x86_64.tar.gz
```

```bash
cd elasticsearch-7.17.21/
```

* Siguiendo estos pasos deberíamos tener lista la instalación de Elasticsearch

* Como último paso levantamos elasticseacrh
```bash
./bin/elasticsearch
```
