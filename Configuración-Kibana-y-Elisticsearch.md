### Configuración

## Token

1. Para generar el token desde Elasticsearh es necesario tener corriendo el servicio. Abriremos una nueva terminal y ubicamos `/elsticsearch-8.14.1`, ahí es en donde vamos a generar el token que debemos insertar en kibana.

```bash
./bin/elasticsearch-create-enrollment-token -s kibana
```

2. Una vez generado el token lo guardamos en bloc de notas o un lugar al cual podamos acceder al el.
Posteriormente entramos al archivo `/kibana-8-14-1` e insertamos el siguiente comando y remplazamos por nuestro Token:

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