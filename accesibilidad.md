# Accesibilidad en la aplicación

Para el apartado de accesibilidad, utilizamos dos herramientas integradas dentro de nuestro IDE, Android Studio:

- **[Analizador de código estático](https://developer.android.com/guide/topics/ui/accessibility/testing#lint):**  
  Android Studio cuenta con una herramienta que permite analizar el código fuente de nuestra aplicación en busca de errores que no son fáciles de detectar visualmente. Desde la vista de código, es sencillo identificar problemas como la falta de descripción en imágenes o elementos que deberían ser enfocables (focusable) para poder usarse desde el teclado, pero que no lo son.

- **[Accessibility Scanner](https://developer.android.com/guide/topics/ui/accessibility/testing#accessibility-scanner):**  
  Es una aplicación integrada directamente en el IDE que resalta errores de accesibilidad asociados a la interfaz gráfica (parte visible), como problemas de contraste, falta de etiquetas descriptivas o errores en las dimensiones de los elementos.

---

## Ejecución del analizador estático de código

Para obtener estos resultados, seguimos los pasos indicados en la documentación para ejecutar la herramienta, y estos fueron los hallazgos:

![escanereStatico](https://github.com/user-attachments/assets/21935177-108b-46cd-af88-55a6a35d6806)

Los 3 errores encontrados estuvieron relacionados con:

- 2 imágenes sin descripción para los lectores de pantalla.
- 1 botón que debería ser enfocables para permitir su uso mediante teclado.

Puedes ver el commit con la resolución en el siguiente enlace:  
https://github.com/galoryzen/vinilos/pull/51/commits/a434ee9db917e05c899ea182ba1678f8fb17d352

---

## Ejecución del Accessibility Scanner

Para esta herramienta, revisamos todas las vistas dentro de la carpeta de *layout* y fuimos verificando y corrigiendo los problemas encontrados en cada elemento de la interfaz gráfica. A continuación, se presentan algunas imágenes de ejemplo:

![image](https://github.com/user-attachments/assets/7b21021f-7616-4be5-a241-7604ab5a7cd1)
![image](https://github.com/user-attachments/assets/1c008ce1-f466-4645-b4ba-6fa956a0a92b)
![image](https://github.com/user-attachments/assets/b91fb10e-b348-4cab-9ae5-244c0439d30e)


Entre los errores más comunes detectados se encontraron:

- Problemas de contraste (en imágenes, campos de texto y botones).
- Falta de etiquetas descriptivas para los lectores de pantalla.
- Problemas con las dimensiones de ciertos textos.

Puedes ver el commit con la resolución en el siguiente enlace:  
https://github.com/galoryzen/vinilos/pull/51/commits/6891375e4bde1e1ceaee6f4b8ed4835d5d5decf2

>[!NOTE]
> Para ciertas imágenes se optó por ignorar el error, ya que podría tratarse de un falso positivo, debido a que las imágenes eran de referencia; por lo tanto, al momento de la ejecución, este error ya no ocurriría.