### Configuración 

1. Genera el token de inscripción en Elasticsearch

`./bin/elasticsearch-create-enrollment-token -s kibana`

2. Ubicar el archivo elasticsearch.yml y acceder para editar

`nano config/elasticsearch.yml`

3. Modificar valores de X-pack de _`true`_ a _`false`_

`xpack.security.enabled: false`

`xpack.security.enrollment.enabled: false`