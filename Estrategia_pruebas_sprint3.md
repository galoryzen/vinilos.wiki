# Estrategia de Pruebas

## Aplicación bajo pruebas

- Nombre de la aplicación: Vinilos
- Versión: v1.0

### Descripción

La aplicación de Vinilos es una nueva App Móvil que le brinda al usuario la capacidad de compartir sus álbumes, artistas y canciones favoritas. En esta app hay 2 tipos de usuarios, los coleccionistas y los visitantes.

### Funcionalidades Core


| HU                                                     | Nombre                                              | Descripción                                                                                                   |
| ------------------------------------------------------ | --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| [HU01](https://github.com/galoryzen/vinilos/issues/1)  | Consultar catálogo de álbumes                       | Como usuario visitante quiero navegar el catalogo de los álbumes para escoger los que mas me interesan        |
| [HU02](https://github.com/galoryzen/vinilos/issues/2)  | Consultar información detallada de un álbum         | Como usuario visitante quiero ver el detalle de un álbum para ampliar la información sobre él.                |
| [HU03](https://github.com/galoryzen/vinilos/issues/3)  | Consultar el listado de artistas                    | Como usuario visitante quiero ver el listado de artistas para escoger lo que más me interesa                  |
| [HU04](https://github.com/galoryzen/vinilos/issues/4)  | Consultar la información detallada de un artista    | Como usuario visitante quiero ver el detalle de un artista para ampliar la información sobre él.              |
| [HU05](https://github.com/galoryzen/vinilos/issues/5)  | Consultar listado de coleccionistas                 | Como usuario visitante quiero consultar el listado de coleccionistas para seleccionar el que mas me interese. |
| [HU06](https://github.com/galoryzen/vinilos/issues/6)  | Consultar la información detallada de coleccionista | Como usuario visitante quiero ver el detalle de un coleccionista para conocer sus gustos musicales.           |
| [HU07](https://github.com/galoryzen/vinilos/issues/7)  | Crear un álbum                                      | Como coleccionista quiero crear un álbum para compartirlo con otros coleccionistas.                           |
| [HU08](https://github.com/galoryzen/vinilos/issues/8)  | Asociar tracks con un álbum                         | Como coleccionista quiero agregar tracks a un álbum para actualizar el catalogo.                              |
| [HU16](https://github.com/galoryzen/vinilos/issues/17) | Implementar home page con inicio por roles          | Como usuario quiero tener un home page donde pueda ingresar como coleccionista o como visitante               |

### Diagramas

Puede acceder a los diagramas en la [siguiente página](https://github.com/galoryzen/vinilos/wiki/Diseno_arquitectura_sprint3)

## Contexto

### Objetivos

El objetivo principal de la estrategia de pruebas, es probar la parte funcional de nuestra aplicación, verificando la correcta implementación y el cumplemiento de los criterios de aceptación. Lo anterior se puede desglosar de la siguiente manera.

1. Probar los flujos principales de la aplicación del listado de funcionalidades (HUs).
2. Detectar defectos en las funcionalidades para corregir sea en este o el siguiente sprint.
3. Encontrar y solucionar errores previo a la entrega, por medio de la implementación de pruebas.
4. Generar la primera versión del inventario de pruebas por medio de pruebas manuales exploratorias.
5. Mantener un alto nivel de desempeño de nuestra aplicación

### Duración de la estrategia

La iteración se desarrollará en 2 semanas que corresponden al Sprint 2.
- Inicio: 12-05-2025
- Fin: 25-05-2025

### Recursos Humanos

Para la realización de las pruebas se cuenta con cuatro ingenieros de pruebas junior, con disponibilidad de 8 horas por persona por semana.

### Recursos Computacionales

#### Hardware

| Nombre | Disponibilidad (H) | SO      | RAM (GB) |
| ------ | ------------------ | ------- | -------- |
| PC 1   | 8                  | Linux   | 32       |
| PC 2   | 8                  | Windows | 16       |
| PC 3   | 8                  | Windows | 16       |
| PC 4   | 8                  | Windows | 16       |

#### Software a Utilizar

| Nombre                                                                                   | Precio | Tipo   |
| ---------------------------------------------------------------------------------------- | ------ | ------ |
| [Espresso](https://developer.android.com/training/testing/espresso)                      | 0      | E2E    |
| [Adb Shell Monkey](https://developer.android.com/studio/test/other-testing-tools/monkey) | 0      | monkey |
| [Firebase](https://firebase.google.com/)                                                 | 0      | monkey |
| [Android Lint](https://developer.android.com/studio/write/lint)                          | 0      | lint   |

### TNT (Técnicas, Niveles y Tipos) de pruebas

| Nivel      | Tipo                                         | Técnica                   | Estilo                | Objetivo |
| ---------- | -------------------------------------------- | ------------------------- | --------------------- | -------- |
| Sistema    | E2E, Funcionales                             | Automatizadas             | Continuas             | 1,2      |
| Aceptación | Funcionales, positivas y negativas           | Manuales                  | Final de la iteración | 1,4      |
| Sistema    | No funcionales (Perfilamiento)               | Manuales (Android Studio) | Final de la iteración | 4        |
| Sistema    | Reconocimiento, exploratorias                | Automatizadas             | Final de la iteración | 2,3      |
| Sistema    | Accesibilidad (Funcionales y No Funcionales) | Automatizadas             | Final de la iteración | 2,3      |

#### Justificación

1. Es necesario combinar el uso de pruebas Manuales y Automatizadas para probar los flujos de la aplicación. Sobretodo al encontrar un error poder corregirlo y dejar la respectiva prueba automatizada que nos asegure que el error no se presente nuevamente en siguientes iteraciones.
2. Con el fin de mantener la calidad del software a desarrollar, se hace necesario documentar un banco de pruebas que se tomarán en cuenta para mantener el estándar en futuras entregas.
3. Si se detectan errores en la aplicación previo a la entrega, se reportarán los incidentes para que los desarrolladores puedan corregirlos.
4. Se realizarán pruebas de desempeño respecto a la interfaz gráfica, la gestión del procesamiento, memoria, energía, y calidad de código, con el fin de optimizar la aplicación continuamente.

> [!NOTE]
> El **análisis de desempeño** surge a partir de las pruebas orientadas al desempeño de la aplicación. Encontradas en la [página de perfilamiento](https://github.com/galoryzen/vinilos/wiki/Perfilamiento_sprint3)

## Distribución de esfuerzo

Para el sprint 3 se propone un esfuerzo por cada ingeniero de 8 horas por semana. A continuación se muestra la distribución de estas horas por semana teniéndo en cuenta el desarrollo de cada Historia de usuario, actividades relacionadas a pruebas de la aplicación y actividades relacionadas con el proceso de scrum.

### Semana 1
| Tarea                              | Ingeniero 1 | Ingeniero 2 | Ingeniero 3 | Ingeniero 4 |
| ---------------------------------- | ----------- | ----------- | ----------- | ----------- |
| Planeación                         | 2           | 2           | 2           | 2           |
| Elaboración estrategia de pruebas  | 1           | 1           | 1           | 1           |
| Service Adapter                    | 1           | 1           | 1           | 1           |
| Jetpack                            | 1           | 1           | 1           | 1           |
| MVVM                               | 1           | 1           | 1           | 1           |
| Desarrollo de Historias de Usuario | 2           | 2           | 2           | 2           |

### Semana 2
| Tarea                                   | Ingeniero 1 | Ingeniero 2 | Ingeniero 3 | Ingeniero 4 |
| --------------------------------------- | ----------- | ----------- | ----------- | ----------- |
| Desarrollo de Historias de Usuario      | 6           | 6           | 0           | 0           |
| Elaboración de pruebas Espresso         | 0           | 0           | 0           | 3           |
| Elaboración de pruebas de accesibilidad | 0           | 0           | 3           | 0           |
| Elaboración de pruebas usando monkeys   | 0           | 0           | 3           | 3           |
| Análisis y documentación de resultados  | 1           | 1           | 1           | 1           |
| Cierre de sprint y retrospectiva        | 1           | 1           | 1           | 1           |


