# Configuración de Filebeat y Metricbeat para el envió de logs y archivos de log a Elasticsearch.

### Filebeat

1. Agregar clave privada de Elastisearch

```bash
wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo gpg --dearmor -o /usr/share/keyrings/elastic-keyring.gpg
```

2. Instalar HTTPS transport para apt

```bash
sudo apt-get install apt-transport-https
```

3. Añadir al repositorio de las fuentes `apt`

```bash
echo "deb [signed-by=/usr/share/keyrings/elastic-keyring.gpg] https://artifacts.elastic.co/packages/8.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elastic-8.x.list
```

4. Actualizar paquetes y agregar `Filebeat`

```bash
sudo apt-get update && sudo apt-get install filebeat
```
### Metricbeat

Realizar los pasos 1,2 y 3

Posteriormente Actualizar paquetes y agregar `Metricbeat`

```bash
sudo apt-get update && sudo apt-get install metricbeat
```


