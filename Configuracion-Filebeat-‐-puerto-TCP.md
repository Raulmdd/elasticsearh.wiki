# Configuración para recibir datos (input) Filebeat puerto TCP

Desde raíz de nuestro servidor ubicamos el archivo `filebeat.yml` con el siguiente comando:

```bash
/etc/filebeat/filebeat.yml
```

A continuación editaremos el archivo:

```bash
sudo nano filebeat.yml
````

Se abrira el archivo y ubicamos el Filebeat inputs, agregaremos los siguientes datos para habilitar y lograr tener la comunicación con el puerto TCP 

```bash
  enabled: true
  listen_address: 0.0.0.0
  listen_port: 8000
  url: "/"
  response_code: 200
  response_body: '{"status": "ok"}'
```


***

### El envio de datos recibidos, en este caso, será a `Filebeat` por lo que es importante modificar el `Output` del mismo archivo `filebeat.yml` por lo cual ubicamos Elasticsearch Output y comentamos las lineas:

```bash
  #output.elasticsearch:
  # Array of hosts to connect to.
  # hosts: ["localhost:9200"]
```

Localizamos Filebeat output y descomentamos las lineas:

```bash
  output.logstash:
  # The Logstash hosts
  hosts: ["localhost:5044"]
```

### Siguiendo estos pasos tenemos habilitado el puerto TCP y configurado para recibir datos en Filebeat.