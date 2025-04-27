# Estrategia de Pruebas

## Aplicación bajo pruebas

- Nombre de la aplicación: Vinilos
- Versión: v1.0

### Descripción

La aplicación de Vinilos es una nueva App Móvil que le brinda al usuario la capacidad de compartir sus álbumes, artistas y canciones favoritas. En esta app hay 2 tipos de usuarios, los coleccionistas y los visitantes.

### Funcionalidades Core

| HU                                                   | Nombre                                      |
| ---------------------------------------------------- | ------------------------------------------- |
| [01](https://github.com/galoryzen/vinilos/issues/1)  | Consultar catálogo de álbumes               |
| [02](https://github.com/galoryzen/vinilos/issues/2)  | Consultar información detallada de un álbum |
| [03](https://github.com/galoryzen/vinilos/issues/3)  | Consultar el listado de artistas            |

### Diagramas

Puede acceder a los diagramas en la [siguiente página](https://github.com/galoryzen/vinilos/wiki/Diseno_arquitectura_sprint1)

## Contexto

### Objetivos

El objetivo principal de la estrategia de pruebas, es probar la parte funcional de nuestra aplicación, verificando la correcta implementación y el cumplemiento de los criterios de aceptación. Lo anterior se puede desglosar de la siguiente manera.

1. Probar los flujos principales de la aplicación del listado de funcionalidades (HUs) del Sprint 1.
2. Detectar defectos en las funcionalidades para corregir sea en este o el siguiente sprint.
3. Generar la primera versión del inventario de pruebas por medio de pruebas manuales exploratorias.

### Duración de la estrategia

La iteración se desarrollará en 2 semanas que corresponden al Sprint 1.
- Inicio: 07-04-2025
- Fin: 25-04-2025

Se especifica que en la semana del 13 - 20 de Abril no se cuenta dentro de esta estrategia.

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

| Nombre                                                              | Precio | Tipo |
| ------------------------------------------------------------------- | ------ | ---- |
| [Espresso](https://developer.android.com/training/testing/espresso) | 0      | E2E  |

### TNT (Técnicas, Niveles y Tipos) de pruebas

| Nivel      | Tipo                               | Técnica       | Estilo                | Objetivo |
| ---------- | ---------------------------------- | ------------- | --------------------- | -------- |
| Sistema    | E2E, Funcionales                   | Automatizadas | Continuas             | 1,2      |
| Aceptación | Funcionales, positivas y negativas | Manuales      | Final de la iteración | 1,3      |

#### Justificación

1. Es necesario combinar el uso de pruebas Manuales y Automatizadas para probar los flujos de la aplicación. Sobretodo al encontrar un error poder corregirlo y dejar la respectiva prueba automatizada que nos asegure que el error no se presente nuevamente en siguientes iteraciones.
2. Con el fin de mantener la calidad del software a desarrollar, se hace necesario documentar un banco de pruebas que se tomarán en cuenta para mantener el estándar en futuras entregas.

### Resultados de estrategias de pruebas

#### Pruebas de sistema, E2E, Funcionales, Automatizadas, Continuas

Para realizar estas pruebas se utilizó el api de automatización de espresso, donde se crearon pruebas de interfaz gráfica a la aplicación desarrollada. 

[HU01](https://github.com/galoryzen/vinilos/issues/1)
Para esta HU se realizó el test listAlbums, validando que se muestre correctamente la pantalla y aparezca al menos un álbum
![image](https://github.com/user-attachments/assets/47525aff-7686-4f16-b3bd-feefc5b957cd)


[HU02](https://github.com/galoryzen/vinilos/issues/2)
Para esta HU se realizó el test detailAlbum, validando que se muestre correctamente la pantalla, el nombre del álbum sea correcto, y que el cover sea visible 
![image](https://github.com/user-attachments/assets/bcfad80f-628d-4f46-bc03-a7ebd463aa7a)


Se observa que ambos tests se ejecutan de manera correcta
![image](https://github.com/user-attachments/assets/4d0b9f3b-69c8-4fa5-94a6-b1f6f84e798c)


[HU03](https://github.com/galoryzen/vinilos/issues/3)
Para esta HU se realizó el test listArtists, validando que se muestre correctamente la pantalla, que se muestre la foto del artista, y que el nombre sea correcto
![image](https://github.com/user-attachments/assets/694d111b-12e4-428e-9068-2d3c624c33b5)

Se observa que el test se ejecuta de manera correcta
![image](https://github.com/user-attachments/assets/b2e1dc86-0123-48e2-9f91-d5cf39c8c512)

#### Aceptación, Funcionales, positivas y negativas, Manuales, Final de la iteración

Para las pruebas manuales se creó el excel [Inventario de pruebas.xls](https://uniandes-my.sharepoint.com/:x:/g/personal/i_blancoa_uniandes_edu_co/EcmKNKqlFb1LtoC4omfAVhABtutKJUI26NyMNwW-_aht-Q) donde se evidencia la ejecución de las pruebas con la respectiva evidencia 

Además se detalla la ejecución de la prueba manual de cada HU en los siguientes issues
* [Ejecución de pruebas manueles ejecutadas sobre la HU01 (Consultar información detallada de un álbum)](https://github.com/galoryzen/vinilos/issues/24)
* [Ejecución de pruebas manueles ejecutadas sobre la HU02 (Consultar información detallada de un álbum)](https://github.com/galoryzen/vinilos/issues/23)
* [Ejecución de pruebas manueles ejecutadas sobre la HU03 (Consultar el listado de artistas)](https://github.com/galoryzen/vinilos/issues/28)

## Distribución de esfuerzo

Para el sprint 2 se propone un esfuerzo por cada ingeniero de 8 horas por semana. A continuación se muestra la distribución de estas horas por semana teniéndo en cuenta el desarrollo de cada Historia de usuario, actividades relacionadas a pruebas de la aplicación y actividades relacionadas con el proceso de scrum.

### Semana 1
Tarea | Ingeniero 1 | Ingeniero 2 | Ingeniero 3 | Ingeniero 4
-- | -- | -- | -- | --
Elaboración estrategia de pruebas | 1 | 1 | 1 | 1
Service Adapter | 1 | 1 | 1 | 1
Jetpack | 1 | 1 | 1 | 1
MVVM | 1 | 1 | 1 | 1
Desarrollo de Historias de Usuario | 4 | 4 | 4 | 4 |

### Semana 2
Tarea | Ingeniero 1 | Ingeniero 2 | Ingeniero 3 | Ingeniero 4
-- | -- | -- | -- | --
Desarrollo de Historias de Usuario | 3 | 3 | 3 | 3
Elaboración de pruebas Espresso | 3 | 3 | 3 | 0
Elaboración de pruebas Manuales | 0 | 0 | 0 | 3
Análisis y documentación de resultados | 1 | 1 | 1 | 1
Cierre de sprint y retrospectiva | 1 | 1 | 1 | 1


