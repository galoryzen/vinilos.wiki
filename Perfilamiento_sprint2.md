# Perfilamiento Sprint 2

## Flujo bajo prueba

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

## Dispositivos

| # | Dispositivo                    | RAM | CPU                                           | Versión Android (GB) |
| - | ------------------------------ | --- | --------------------------------------------- | -------------------- |
| 1 | Xiaomi Poco X5 Pro             | 8GB | Octa-core (1x2.4 GHz & 3x2.2 GHz & 4x1.9 GHz) | 14 (UpsideDownCake)  |
| 2 | Samsung Galaxy A56             | 8GB | Octa-core (1x2.9 GHz & 3x2.6 GHz & 4x1.9 GHz) | 15 (VanillaIceCream) |
| 3 | Medium_Phone_API_36 (Emulador) | 2GB | cpu.ncore = 10                                | 16 (Baklava)         |

## Telemetría [Commit a88bee](https://github.com/galoryzen/vinilos/commit/a88bee831c61a3bcdbda123e7ca0ff909dfa75dd)

![Screenshot from 2025-05-10 16-29-36](https://github.com/user-attachments/assets/e276e661-cfa7-4fc8-b701-c2d3bbda79db)
*Figura 1: Dispositivo #1*

![Screenshot from 2025-05-10 16-42-37](https://github.com/user-attachments/assets/4cc8da8e-97b5-4055-b7fe-a57ad1642d19)
*Figura 2: Dispositivo #2*

![Screenshot from 2025-05-10 16-36-02](https://github.com/user-attachments/assets/f594a484-f4b6-4311-9c72-b480683845ad)
*Figura 3: Dispositivo #3*

# Mediciones Exhaustivas [Commit f1a342f](https://github.com/galoryzen/vinilos/commit/f1a342f57a22b409a10630aca37579dec53f45f6)

## Flujo bajo prueba

1. "Ingresar como coleccionista"
2. Detalle del primer coleccionista
3. Detalle del segundo coleccionista
4. Lista de álbumes
5. Detalle del primer álbum
6. Detalle del segundo álbum
7. Detalle del tercer álbum
8. Detalle del cuarto álbum
9. Lista de artistas
10. Detalle del primer artista
11. Lista de coleccionistas
12. Repetir pasos 2-11

![image](https://github.com/user-attachments/assets/7b3f531c-053e-4b08-90d8-7aa928ac2a3d)
*Figura 7: Dispositivo #1 Medición exhaustiva*

![image](https://github.com/user-attachments/assets/838bafdb-15b1-4e43-b165-55a9528bceb5)
*Figura 8: Dispositivo #2 Medición exhaustiva*

![image](https://github.com/user-attachments/assets/bbfe6099-4340-481b-9d18-702b0e0127a3)
*Figura 9: Dispositivo #3 Medición exhaustiva*

# Conclusiones

En cuanto a las mediciones que realizamos podemos ver como los recursos de los sistemas se comportan de la manera que se espera. Se observa el uso de threads aparte para mucha lógica de la aplicación. El uso de memoria no es desorbitado y no hay indicios de que ocurran memory leaks.

El uso de cpu tampoco es muy elevado y no se presentan ANR.

Si comparamos la primera medición con la segunda en los diferentes dispositivos:
1. Dispositivo 1: 170MB -> 203MB
2. Dispositivo 2: 231MB -> 319MB
3. Dispositivo 3: 102MB -> 112MB

Es decir con un flujo pequeño y sin tener todas las funcionalidades hasta después a tener todas las funcionalidades y probarlas exhaustivamente no se presentan muchas diferencias.


### En resumen

Creemos que contamos con una aplicación optimizada y que cumple con los estándares de calidad que se nos piden. Es una app que no cuenta con problemas de desempeño y se ajusta a los parámetros comunes de estas aplicaciones.
