# Pruebas de reconocimiento

# Adb Monkeys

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
| 10.000 Eventos | Ejecución masiva de 10.000 eventos con 5 milisegundos de intervalo  | `adb shell monkey -p com.example.vinilos --throttle 5 --kill-process-after-error -v 10000`  | Se encontraron múltiples bugs en cuanto al flujo de la app, los cuales fuimos corrigiendo para que no se repitieran. También algunos errores que no pertenecían a la app.                        | [#52](https://github.com/galoryzen/vinilos/issues/52) [#53](https://github.com/galoryzen/vinilos/issues/53) [#54](https://github.com/galoryzen/vinilos/issues/54) [#55](https://github.com/galoryzen/vinilos/issues/55) |
| 1.000 Eventos  | Ejecución masiva de 1.000 eventos con 5 milisegundos de intervalo   | `adb shell monkey -p com.example.vinilos --throttle 5 --kill-process-after-error -v 1000`   | No se encontraron Issues, el monkey se ejecutó sin problemas |                                                                                                                                                                                                                         |
| 10.000 Eventos | Ejecución masiva de 10.000 eventos con 50 milisegundos de intervalo | `adb shell monkey -p com.example.vinilos --throttle 50 --kill-process-after-error -v 10000` | No se encontraron Issues, el monkey se ejecutó sin problemas |                                                                                                                                                                                                                         |

### Análisis y conclusiones

- Los monkeys fueron muy útiles para encontrar el mismo tipo de bugs de flujos en nuestra app los cuales corregimos en el [commit c349d2fc4110b8d45af9f30c8f06278a466f2219](https://github.com/galoryzen/vinilos/commit/c349d2fc4110b8d45af9f30c8f06278a466f2219).
- Si bien son muy útiles para temas de flujo, como vimos en la materia de pruebas previamente, no son muy buenos para las Historias de Usuario que implementamos este sprint (Validar creación de datos). Pues siempre ponían los datos mal asi que no lograron crear nada.
- Mientras se ejecutaba el monkey se encontraron algunos errores extraños que no pertenecían a la app. Por ejemplo un error en el teclado de google mientras se encontraba por fuera de la app buscando en google.

# Firebase

Se realizan puebas de reconocimiento mediante la herramienta Test Lab en Firebase

## Procedimiento

1. Crear un proyecto en firebase
2. Subir APK a la prueba Robo de Test Lab
3. Esperar los resultados de la ejecución

### Versión de prueba

- Aplicación: Vinilos
- Commit: [c349d2fc4110b8d45af9f30c8f06278a466f2219](https://github.com/galoryzen/vinilos/commit/c349d2fc4110b8d45af9f30c8f06278a466f2219)
- Dispositivo: Pixel 5 (Default de firebase)

### Resultados 

![image](https://github.com/user-attachments/assets/0b83d933-b5d1-41a7-8e9b-f671f86131ab)
![image](https://github.com/user-attachments/assets/ed9cff3d-55df-4001-b4b0-3a6216a7d896)
![image](https://github.com/user-attachments/assets/3dd5a967-46a6-41e5-9106-59c2d7908a5d)

### Ánalisis y conclusiones

- Sorprendidos con la herramienta de firebase y todas las funcionalidades que nos brinda
- Aunque no encontramos issues nos trae screenshots, video de ejecución, entre otras cosas lo cual es muy útil.
- El rendimiento del dispositivo es muy similar a los ya vistos en el perfilamiento.
