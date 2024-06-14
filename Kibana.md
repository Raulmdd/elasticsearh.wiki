## Instalación y configuración de Kibana

1. Descarga el archivo tar.gz de Kibana

`curl -O https://artifacts.elastic.co/downloads/kibana/kibana-8.14.1-linux-x86_64.tar.gz`

2. Verifica la integridad del archivo descargado

`curl https://artifacts.elastic.co/downloads/kibana/kibana-8.14.1-linux-x86_64.tar.gz.sha512 | shasum -a 512 -c -`

3. Extrae el contenido del archivo tar.gz

`tar -xzf kibana-8.14.1-linux-x86_64.tar.gz`

4. Cambia al directorio de Kibana

`cd kibana-8.14.1/`

5. inicia Kibana:

`./bin/kibana`