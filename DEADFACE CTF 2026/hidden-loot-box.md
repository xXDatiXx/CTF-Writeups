# Hidden Loot Box

| Campo | Valor |
|---|---|
| Reto | Hidden Loot Box |
| Puntos | 15 |
| Categoría | steg / web |
| Autor | @RP-01? |
| Servicio | Página web estática (HTML + CSS + imágenes) |
| Flag | `deadface{uh_I_feel_exposed}` |

## Descripción

"Never judge a book by its cover. Think you can discover this secret?" La página muestra una imagen de cofre, pero el reto indica que el secreto no está en lo que se ve a simple vista.

## Resumen

La página superpone dos imágenes dentro de un mismo contenedor. La imagen de portada (`cover_TTes.jpg`) cubre por completo a la imagen oculta (`hidden_TTes.png`) gracias a `position: absolute` y `z-index`. Al descargar el HTML y abrir los archivos de recursos, la imagen oculta contiene la flag.

## Paso a paso

### 1. Revisar el HTML

Descargar la página y abrir `Hidden Loot Box.html` muestra dos elementos dentro de `.loot-frame`:

```html
<img class="secret" src="Hidden%20Loot%20Box_files/hidden_TTes.png" alt="old loot box">
<img class="cover" src="Hidden%20Loot%20Box_files/cover_TTes.jpg" alt="loot box">
```

El nombre de la clase `secret` y el texto alternativo `old loot box` sugieren que la imagen real está debajo de la portada.

Así se ve la portada que el navegador muestra al usuario:

![Portada del cofre](images/cover_TTes.jpg)

### 2. Revisar el CSS

```css
.loot-frame img { width: 100%; display: block; }
.secret { position: relative; z-index: 1; }
.cover  { position: absolute; inset: 0; z-index: 2; }
```

La portada está posicionada encima de la imagen secreta con `z-index: 2`, por lo que la oculta visualmente. Ocultar contenido con CSS no es un mecanismo de seguridad: el archivo sigue siendo público.

### 3. Abrir la imagen oculta

Los recursos se descargan junto con la página, así que basta con abrir directamente:

```
Hidden Loot Box_files/hidden_TTes.png
```

La imagen muestra el texto:

![Imagen oculta con la flag](images/hidden_TTes.png)

```
deadface{uh_I_feel_exposed}
```

## Flag

```
deadface{uh_I_feel_exposed}
```

## Errores comunes

- Quedarse con la vista del navegador. La portada tapa la imagen, por lo que hay que mirar el código o los archivos descargados.
- Asumir que el contenido está protegido por estar "debajo" de otra capa. La superposición es solo visual.

## Lecciones

- Ocultar contenido con CSS (`z-index`, `display: none`, `opacity: 0`) no lo protege: el archivo se descarga igual.
- Revisa siempre los recursos de la página (imágenes, CSS, JS) además del HTML visible.
- El nombre de las clases y los textos alternativos a veces revelan la intención del desarrollador.
