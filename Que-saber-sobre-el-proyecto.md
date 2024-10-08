## Icono de la Aplicación
Para el icono de la aplicaion ocupamos el pauete `icons_launcher` que nos ayuda a genera el icion de la palicaion.

En el pubspec.yaml agregamos lo siguinte

```yaml
icons_launcher:
  image_path: assets/icon_app.png // la ruta de la imagen que utilizaremos de la aplicaion
  platforms:
    android:
      enable: true
    ios:
      enable: true
```
despues de agregar el codigo ejecutamos el siguinte comando `dart run icons_launcher:create`

## Almacenamiento de la aplicación

## Navegación de la Aplicación