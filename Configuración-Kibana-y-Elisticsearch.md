### Configuración 

1. Genera el token de inscripción en Elasticsearch. Dentro de `/elsticsearch-8.14.1` el comando, se generara el token que debemos meter en kibana.

```bash
./bin/elasticsearch-create-enrollment-token -s kibana
```

2. Una vez generado el token lo insertaremos en donde se encuentra el archivo `/kibana-8-14-1` con el siguiente comando:

```bash
./bin/kibana-setup --enrollment-token <TOKEN_GENERADO>
```

3. Detenemos el servicio de elasticsearch y ubicamos el archivo elasticsearch.yml accedemos para editar

```bash
sudo nano config/elasticsearch.yml
```

4. Modificar valores de X-pack de _`true`_ a _`false`_

```bash
xpack.security.enabled: false
```

```bash
xpack.security.enrollment.enabled: false
```