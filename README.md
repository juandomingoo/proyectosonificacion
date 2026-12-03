# Sonógrafo · escucha una imagen

**Taller de Diseño de Interfaces · Unidad 1: Interfaces Sonoras · Entrega 04: Sonificación de datos e imágenes**
**Autor:** Juan Domingo Pastorino · Universidad Adolfo Ibáñez · 2026

🔊 **Demo:** https://juandomingoo.github.io/proyectosonificacion/
🎬 **Video:** [ver video](https://www.youtube.com/watch?v=N1FkPw1tBaE)

---

## Descripción

El Sonógrafo es un instrumento web que **convierte imágenes y datos en sonido**. Una línea recorre la imagen de izquierda a derecha y cada fila de píxeles se transforma en una nota: lo que está arriba suena agudo, lo de abajo grave, y lo más brillante suena más fuerte. Es como leer un espectrograma al revés.

También tiene un modo **Datos → sonido**: se pega una serie de números (por ejemplo, una columna de Excel) y se escucha como una melodía.

**Público y contexto:** cualquier persona que quiera "escuchar" una imagen o un conjunto de datos. Sirve para clases de arte, música o ciencia, para explorar la sonificación como otra forma de leer información y como herramienta accesible para personas con baja visión.

## Mapeo de variables a parámetros sonoros

### Imagen → sonido
| Variable visual | Parámetro sonoro |
|---|---|
| Posición horizontal | Tiempo (línea de escaneo) |
| Altura (fila) | Tono: arriba agudo, abajo grave |
| Brillo de la banda | Volumen de esa nota |
| Modo Musical | Bandas afinadas en escala pentatónica, con onda triangular |
| Modo Espectral | Frecuencias continuas (escala logarítmica), con onda senoidal |

### Datos → sonido
| Variable | Parámetro sonoro |
|---|---|
| Valor | Altura de la nota (pentatónica, de 1 a 4 octavas) |
| Orden en la serie | Tiempo |
| Posición en la serie | Paneo izquierda → derecha |
| Cambio brusco respecto al valor anterior | Nota acentuada (más fuerte) |

## Cómo usarlo

1. Abre la demo en Chrome o Edge.
2. Elige una **imagen de ejemplo** (Cordillera, Ondas, Constelación, Palabra), **sube una propia** o **toma una foto con la cámara**.
3. Aprieta **Reproducir**. Con un clic sobre la imagen saltas a ese punto.
4. Ajusta el modo, la duración, el tono base, las bandas, el eco y el volumen.
5. **Grabar** descarga lo que suena como archivo de audio.
6. En la pestaña **Datos → sonido**, pega números o carga el ejemplo y aprieta **Reproducir datos**.

## Tecnologías

- **Web Audio API**: un oscilador por banda, compresor, eco (ConvolverNode con respuesta generada por código), paneo estéreo y grabación (MediaRecorder).
- **Canvas 2D**: lectura de píxeles, línea de escaneo, espectro en vivo y gráfico de datos.
- **getUserMedia**: foto con la cámara.
- HTML, CSS y JavaScript en un solo archivo, publicado con GitHub Pages. Todo se procesa localmente en el navegador.

## Proceso e iteraciones

**Versión 1 (entrega original).** Funcionaba, pero tenía problemas:
- Sumaba 40 senoidales sin escala, y el resultado sonaba como un zumbido o ruido poco musical.
- Las imágenes claras saturaban el sonido, porque el volumen no se equilibraba.
- Había que subir una imagen para probarla, y no se podía saltar ni repetir.
- Solo sonificaba imágenes; faltaba la parte de datos.

**Versión 2 (esta).**
- **Modo Musical** en escala pentatónica, para que cualquier imagen suene armónica.
- **Volumen normalizado por columna** y umbral de contraste: el fondo oscuro no suena y no satura.
- **Imágenes de ejemplo** generadas con código y **foto con cámara**.
- **Clic para saltar**, **repetición**, **espectro en vivo** con nombres de notas y **eco** ajustable.
- **Grabación** del audio.
- Nuevo modo **Datos → sonido** con mapeo documentado.

## Qué mejoraría

- Elegir otras escalas (mayor, menor, cromática) e instrumentos.
- Escaneo vertical o radial, además del horizontal.
- Cargar archivos CSV directamente.
