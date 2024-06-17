### Configuración 

1. Genera el token de inscripción en Elasticsearch

```bash
./bin/elasticsearch-create-enrollment-token -s kibana
```

2. Ubicar el archivo elasticsearch.yml y acceder para editar

```bash
nano config/elasticsearch.yml
```

3. Modificar valores de X-pack de _`true`_ a _`false`_

```bash
xpack.security.enabled: false
```

```bash
xpack.security.enrollment.enabled: false
```