# Configuración Logstash - Filebeat

* Para recibir los datos obtenidos por _filebeat_ es necesario crear el archivo `logstash.conf` en la siguiente ubicacion de logstash:

```bash
/etc/logstash/conf.d/logstash.conf
```

* Entramos a modificar el archivo y pegamos lo siguiente:

```bash
input {
  beats {
    port => 5044
  }
}

filter {
  json {
    source => "message"
  }
}

output {
  elasticsearch {
    hosts => ["localhost:9200"]
    index => "filebeat-%{+YYYY.MM.dd}"
  }
  stdout {
    codec => rubydebug
  }
}
```

* Este indica a _logstash_ el puerto que escuchara para recibir los datos de filebeat(_input_), el filtrado que hara(_filter_), en este caso el mensaje que recibirá y la salida(_output_) a la cual redireccionará la data.