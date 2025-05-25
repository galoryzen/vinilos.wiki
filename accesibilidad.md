Para el apartado de accesibilidad, nos encargamos de usar dos herramientas integradas dentro de nuestro IDE de Android Studio:

- Analizador de codigo estatico: Android Studio cuenta con una herramienta que nos permite analizar el codigo fuente de nuestra aplicacion en busqueda de errores que no estan relacionados (o no son faciles de detactar) de manera visual, sin embargo, desde una vista de codigo es facil de terminar como lo pueden ser los errores de falta de descripcion en las imagenes o elementos que no son enfocables (focusable) y deberian serlo para ser usados desde el teclado.


# Ejecuccion del analizador estatico del codigo

![escanereStatico](https://github.com/user-attachments/assets/21935177-108b-46cd-af88-55a6a35d6806)

Donde los 3 errores estaban relacionados:
- 2 a imagenes sin descripcion para los lectores de pantalla
- 1 a un boton que deberia ser enfocable para poder ser usado desde un teclado

Commit con la resolucion: https://github.com/galoryzen/vinilos/pull/51/commits/a434ee9db917e05c899ea182ba1678f8fb17d352


# 

