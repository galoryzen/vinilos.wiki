# Resultados de estrategias de pruebas

## E2E

Para realizar estas pruebas se utilizó el API de automatización de [Espresso](https://developer.android.com/training/testing/espresso), donde se crearon pruebas de UI a la aplicación desarrollada. 

### HU07

Para esta [HU07](https://github.com/galoryzen/vinilos/issues/7) se realizó el test [createAlbumNotVisibleForVisitor](https://github.com/galoryzen/vinilos/blob/f5bc11c56f2630c2495877514ac6031759c9c8b3/app/src/androidTest/java/com/example/vinilos/AlbumTest.kt#L93C9-L93C40), [createAlbum](https://github.com/galoryzen/vinilos/blob/f5bc11c56f2630c2495877514ac6031759c9c8b3/app/src/androidTest/java/com/example/vinilos/AlbumTest.kt#L115), [createAlbumNotFilledFrm](https://github.com/galoryzen/vinilos/blob/f5bc11c56f2630c2495877514ac6031759c9c8b3/app/src/androidTest/java/com/example/vinilos/AlbumTest.kt#L176) y [createAlbumInvalidURL](https://github.com/galoryzen/vinilos/blob/f5bc11c56f2630c2495877514ac6031759c9c8b3/app/src/androidTest/java/com/example/vinilos/AlbumTest.kt#L219) , validando que se muestre correctamente la pantalla, que el visitante no pueda ver el boton de creacion, que la creacion sea exitosa y validaciones como fecha y URL invalidos.

### HU08

Para esta [HU08](https://github.com/galoryzen/vinilos/issues/6) se realizó el test [createTrackNotVisibleForVisitor](https://github.com/galoryzen/vinilos/blob/f5bc11c56f2630c2495877514ac6031759c9c8b3/app/src/androidTest/java/com/example/vinilos/AlbumTest.kt#L280), [createTrack](https://github.com/galoryzen/vinilos/blob/f5bc11c56f2630c2495877514ac6031759c9c8b3/app/src/androidTest/java/com/example/vinilos/AlbumTest.kt#L317), [createTrackInvalidTimestamp](https://github.com/galoryzen/vinilos/blob/f5bc11c56f2630c2495877514ac6031759c9c8b3/app/src/androidTest/java/com/example/vinilos/AlbumTest.kt#L378) y [createTrackEmptyFields](https://github.com/galoryzen/vinilos/blob/f5bc11c56f2630c2495877514ac6031759c9c8b3/app/src/androidTest/java/com/example/vinilos/AlbumTest.kt#L444) validando que se muestre correctamente la pantalla, que se permita la creacion de las canciones, que los visitantes no vean el boton de creacion y validaciones como estampillas de tiempo invalidas.

## Bug Reports

Las tareas de bugs como:

1. https://github.com/galoryzen/vinilos/issues/41
2. https://github.com/galoryzen/vinilos/issues/47
3. https://github.com/galoryzen/vinilos/issues/48

fueron comprobadas de forma manual y agregadas dentro del inventario de pruebas manuales.

### Resultados

![Resultados](https://github.com/user-attachments/assets/fa43d149-99fe-4fa4-8f19-44d5e5e65bee)

## Manuales Exploratorias

Para las pruebas manuales se creó el excel [Inventario de pruebas.xls](https://uniandes-my.sharepoint.com/:x:/g/personal/i_blancoa_uniandes_edu_co/EcmKNKqlFb1LtoC4omfAVhABtutKJUI26NyMNwW-_aht-Q) donde se evidencia la ejecución de las pruebas con la respectiva evidencia 

## Pruebas de Reconocimiento

Se explican a detalle en la sección de la Wiki [Pruebas de reconocimiento](https://github.com/galoryzen/vinilos/wiki/pruebas_reconocimiento).

Pero de antemano se reportaron varios issues: [#52](https://github.com/galoryzen/vinilos/issues/52) [#53](https://github.com/galoryzen/vinilos/issues/53) [#54](https://github.com/galoryzen/vinilos/issues/54) [#55](https://github.com/galoryzen/vinilos/issues/55)

## Pruebas de Rendimiento

Se explican a detalle en la sección de la wiki [Perfilamiento](https://github.com/galoryzen/vinilos/wiki/Perfilamiento_sprint3). Donde también se llega a una conclusión acerca de nuestra aplicación la cual fue la siguiente.

La aplicación demuestra un rendimiento sólido y eficiente en las áreas cruciales de red, memoria y CPU. La estabilidad en el consumo de memoria y el uso moderado de CPU indican una buena optimización general.

## Pruebas de accesibilidad

Se encuentran en la sección de [Accesibilidad](https://github.com/galoryzen/vinilos/wiki/accesibilidad)