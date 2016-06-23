## Crashlytics

Dentro de la app de Android debes de tener un archivo _android_app/app/fabric.properties_, con el API key proveído por fabric.io :

```
apiSecret=ff3fa7def4702b6f1247e4650540ca0c77d0d69c2e6b7f981f9ddc19d504b447
```

## Configuración externa

Se debe de editar o crear el archivo "gradle.properties" que se encuentra en o se creara en _~/.gradle/gradle.properties_

Se debera de agregar las siguientes lineas

```
#define your secret values
urlApiServer="Direccion de tu server"
```

