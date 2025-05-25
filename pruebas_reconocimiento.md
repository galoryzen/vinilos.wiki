# Pruebas de reconocimiento

## Monkeys

Se realizan puebas de reconocimiento mediante la herramienta de Android Studio [adb monkey](https://developer.android.com/studio/test/other-testing-tools/monkey) con el objetivo de probar la estabilidad de nuestra aplicación. Exponerla a diferentes inputs con el objetivo de detectar fallos.

## Procedimiento

1. Correr la app en el emulador
2. Abrir la terminal
3. Ejecutar los comandos de adb shell a continuación

### Versión de prueba

- Aplicación: Vinilos
- Commit: [89a715a1ae1c79e3b96cb8aff234edbf30ed5b3e](https://github.com/galoryzen/vinilos/commit/89a715a1ae1c79e3b96cb8aff234edbf30ed5b3e)

Tests ejecutados e Issues encontrados

| Test           | Descripción                                                         | Comando                                                                                     | Resultado                                                    | Issues                                                                                                                                                                                                                  |
| -------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 10.000 Eventos | Ejecución masiva de 10.000 eventos con 5 milisegundos de intervalo  | `adb shell monkey -p com.example.vinilos --throttle 5 --kill-process-after-error -v 10000`  | Se encontraron al rededor de 6 Issues                        | [#52](https://github.com/galoryzen/vinilos/issues/52) [#53](https://github.com/galoryzen/vinilos/issues/53) [#54](https://github.com/galoryzen/vinilos/issues/54) [#55](https://github.com/galoryzen/vinilos/issues/55) |
| 1.000 Eventos  | Ejecución masiva de 1.000 eventos con 5 milisegundos de intervalo   | `adb shell monkey -p com.example.vinilos --throttle 5 --kill-process-after-error -v 1000`   | No se encontraron Issues, el monkey se ejecutó sin problemas |                                                                                                                                                                                                                         |
| 10.000 Eventos | Ejecución masiva de 10.000 eventos con 50 milisegundos de intervalo | `adb shell monkey -p com.example.vinilos --throttle 50 --kill-process-after-error -v 10000` | No se encontraron Issues, el monkey se ejecutó sin problemas |                                                                                                                                                                                                                         |