Instalación y configuración de Logstash

1. Descargar llave pública para verificar paquetes de Elasticsearch

```bash
wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo gpg --dearmor -o /usr/share/keyrings/elastic-keyring.gpg
```

2. Instalar HTTPS para el transporte para apt

```bash
sudo apt-get install apt-transport-https
``` 

3. Añadir el repositorio de Elasticsearch a las fuentes apt. Nos ayuda añadir el repositorio de Elastiseach configurando la clave de firma correcta.

```bash
echo "deb [signed-by=/usr/share/keyrings/elastic-keyring.gpg] https://artifacts.elastic.co/packages/8.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elastic-8.x.list
```

4. Actualizar los paquetes e instalar Logstash

```bash
sudo apt-get update && sudo apt-get install logstash
```

5. Verificar el estado de Logstash

```bash
sudo systemctl status logstash
```

6. Verificar si Logstash esta corriendo

```bash
sudo systemctl status logstash
```

***

Configuración de Input, Filter y Output en logstash.

Debemos crer un archivo `.config` en la ruta `/etc/logstash/conf.d/logstash.conf` y agregar la configuración de entrada de informacion, filtrado de la información y salida de información. Ejemplo:

```bash
input {
  file {
    path => "/path/to/your/logfile.log"
    start_position => "beginning"
  }
}

filter {
  grok {
    match => { "message" => "%{COMBINEDAPACHELOG}" }
  }
  date {
    match => [ "timestamp" , "dd/MMM/yyyy:HH:mm:ss Z" ]
  }
}

output {
  elasticsearch {
    hosts => ["localhost:9200"]
    index => "logstash-%{+YYYY.MM.dd}"
  }
  stdout { codec => rubydebug }
} 
```

Reiniciar Logstash para que tome lo cambios 

```bash
sudo systemctl restart logstash
```

***


### OPCIONAL _SI TU SERVIDOR ESTA CONFIGURADO CON MENOS DE 8GB DE RAM_ (PRUEBAS)

Configurar tu archivo `java.options` para minimizar o maximizar la memoria, en nuestro caso vamos a minimizar de 4gb a 1gb ajustando los parámetros -Xms y -Xmx

```bash
-Xms1g
-Xmx1g
```
