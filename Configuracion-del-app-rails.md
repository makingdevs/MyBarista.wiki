## Configuración de base de datos

Actualmente la base de datos se configura con el archivo __config/database.yml__, el cual no está versionado y debe de existir en producción. A través de capistrano hacemos un enlace simbólico del archivo que actualmente existe en _/var/www/barista/shared/config_. Este archivo en cualquier ambiente puede tener el siguiente contenido:

```yaml
development:
  adapter: mysql2
  encoding: utf8
  database: barista
  username: db_username
  password: db_password
  host: 127.0.0.1
  port: 3306
  pool: 5
  timeout: 5000
environment:
  adapter: mysql2
  encoding: utf8
  database: barista
  username: db_username
  password: db_password
  host: 127.0.0.1
  port: 3306
  pool: 5
  timeout: 5000
```

**Nota:** En producción es importante poner todos los parámetros pues por alguna extraña razón no se pueden extender de los _defaults_.

## Configuración de accesos

Se hacen a través del archivo **secrets.yml**, el cual tendría un formato como el siguiente:

Se comporta de la misma forma que la configuración de base de datos(no versionado y en el mismo path que deja capistrano).

```yaml
development:
  secret_key_base: makingdevs

environment:
  secret_key_base: supersecretkeybase
```

**Acceso a foursquare**   
Se agrega las siguientes variables de entorno:  
``` 
export FOURSQUARE_APP_ID=Client ID foursquare   
export FOURSQUARE_APP_SECRET=Client Secret foursquare   
```