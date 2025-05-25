# Perfilamiento Sprint 3

## Detalle del perfilamiento

### Dispositivos

| # | Dispositivo                    | RAM | CPU                                           | Versión Android (GB) |
| - | ------------------------------ | --- | --------------------------------------------- | -------------------- |
| 1 | Xiaomi Poco X5 Pro             | 8GB | Octa-core (1x2.4 GHz & 3x2.2 GHz & 4x1.9 GHz) | 14 (UpsideDownCake)  |
| 2 | Samsung Galaxy A56             | 8GB | Octa-core (1x2.9 GHz & 3x2.6 GHz & 4x1.9 GHz) | 15 (VanillaIceCream) |
| 3 | Medium_Phone_API_36 (Emulador) | 2GB | cpu.ncore = 10                                | 16 (Baklava)         |

### Versión de prueba

- Apliación: Vinilos
- Commit: [c349d2fc4110b8d45af9f30c8f06278a466f2219](https://github.com/galoryzen/vinilos/commit/c349d2fc4110b8d45af9f30c8f06278a466f2219)

## Prueba Sprint 2

Realizaremos primero un perfilamiento con el mismo flujo que el realizado en el perfilamiento del sprint pasado con el objetivo de obtener una comparativa.

### Flujo bajo prueba

1. Detalle del primer coleccionista
2. Volver
3. Lista de Album
4. Detalle del primer album
5. Volver
6. Detalle del cuarto album
7. Lista de artistas
8. Lista de coleccionistas
9. Detalle del segundo coleccionista
10. Volver


### Telemetría 


*Figura 1: Dispositivo #1*
![Screenshot from 2025-05-24 21-59-37](https://github.com/user-attachments/assets/2b0f71c1-8673-4ca5-9d8e-110c3ffe6357)

*Figura 2: Dispositivo #2*
![Screenshot from 2025-05-24 22-05-13](https://github.com/user-attachments/assets/906ffd43-152d-4e98-9d4b-14a91f4ed517)

*Figura 3: Dispositivo #3*
![Screenshot from 2025-05-24 21-52-40](https://github.com/user-attachments/assets/d3064cbb-168e-47aa-8666-c0ab3de62662)

### Análisis

En cuanto al consumo de memoria vemos un uso mayor en este sprint, debido a más funcionalidades pero también porque habían mas datos en la aplicación que cuando se probó en el sprint 2. Habiendo tenido ya más de 20 albums creados.

El consumo de CPU es muy similar, entre los mismos rangos de %CPU y threads.

### Consumo de red

*Figura 4: Dispositivo #1 Red*
![Screenshot from 2025-05-24 21-59-45](https://github.com/user-attachments/assets/06049fad-208f-4a54-95c0-b04341561881)

*Figura 5: Dispositivo #2 Red*
![Screenshot from 2025-05-24 22-05-17](https://github.com/user-attachments/assets/020863ed-7ad4-4208-9e7e-93b512103d1d)

*Figura 6: Dispositivo #3 Red*
![Screenshot from 2025-05-24 21-52-56](https://github.com/user-attachments/assets/e22f9015-7747-4512-9256-d51c37ba5339)

### Análisis

En la parte de red vemos un pico que se debe al listado de albums. Al hacer varias pruebas contabamos con una lista de al rededor de 20 albums y debido a ello se debe el pico. Pero del resto vemos que la aplicación es bastante estable en su consumo de red.

## Medición Completa del MVP

## Flujo bajo prueba

1. Ingresar como coleccionista
2. Ver detalle del primer coleccionista
3. Volver atrás
4. Ir a albums
5. Ver detalle del cuarto álbum
6. Crear un track de ese álbum
7. Volver a lista de albums
8. Ir a artistas
9. Ver detalle del primer artista
10. Volver a lista de artistas
11. Volver a álbums
12. Ver detalle del cuarto álbum
13. Volver
14. Ir a lista de coleccionistas
15. Ver detalle segundo coleccionista
16. Volver

### Telemetría

*Figura 7: Dispositivo #1 MVP*
![Screenshot from 2025-05-24 22-00-59](https://github.com/user-attachments/assets/f8c2bc1a-eba3-4221-bccd-186ecb1f1da9)

*Figura 8: Dispositivo #2 MVP*
![Screenshot from 2025-05-24 22-06-25](https://github.com/user-attachments/assets/65b37515-8335-442b-b9eb-3dfa31728069)

*Figura 9: Dispositivo #3 MVP*
![Screenshot from 2025-05-24 21-55-55](https://github.com/user-attachments/assets/cbbd8ccc-b7b3-4403-8c83-7ea02fff2ae5)

### Análisis

Se siguie viendo un buen performance de nuestra app aún en el MVP

### Consumo de Red

*Figura 10: Dispositivo #1 MVP Red*
![Screenshot from 2025-05-24 22-01-04](https://github.com/user-attachments/assets/59c3df70-3fd0-48b0-85d8-a66752a2c68b)

*Figura 11: Dispositivo #2 MVP Red*
![Screenshot from 2025-05-24 22-06-33](https://github.com/user-attachments/assets/a3e88f31-aeeb-4fad-be8b-e2342aa8fd0f)

*Figura 12: Dispositivo #3 MVP Red*
![Screenshot from 2025-05-24 21-56-59](https://github.com/user-attachments/assets/09b6247f-0d59-41a1-967f-89ad29410db8)

### Análisis

Mismo pico que se presentaba en el escenario anterior pero del resto un consume estable y nada fuera de lo común. Podría llegar a reducirse si en vez de usar pngs como placeholders se usaran vectores.

# Conclusiones

La inclusión de las funcionalidades de CREATE no impacta significativamente la aplicación. No obstante es cierto que el uso de caché ayudó a la aplicación en cuanto al performance, de no cargar todo el tiempo las listas completas. Especialmente cuando probamos con listas de +20 objetos.

La aplicación demuestra un rendimiento sólido y eficiente en las áreas cruciales de red, memoria y CPU. La estabilidad en el consumo de memoria y el uso moderado de CPU indican una buena optimización general.
