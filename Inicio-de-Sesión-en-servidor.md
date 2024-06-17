## Iniciar sesión en tu servidor.

Contar con el archivo `.pem` (Privacy Enhanced Mail)
* Ubicar en tu equipo el archivo `.pem` desde terminal.
* Una vez ubicado el archivo corremos el siguiente comando para iniciar el servidor 

```bash
-i "TUARCHIVO.pem" ubuntu@TUIP.us-east-2.compute.amazonaws.com
```
* Si todo es correcto, se inicia el servidor y podrás ver en tu terminal el root, ejemplo: `ubuntu@TUIP`
* _Opcional_ : _generar carpeta en donde se guardara Elasticsearch, sino se genera guardara en la raiz_