# Carpeta media

Una carpeta por proyecto. Para que un proyecto muestre imagen y vídeo de previsualización al pasar el ratón por encima, basta con dejar dos archivos con estos nombres:

- `poster.jpg`: captura principal, formato 16:9, unos 1280 px de ancho.
- `preview.mp4`: fragmento de 5 a 10 segundos, sin audio, H.264, 960x540, idealmente por debajo de 3 MB.

Carpetas ya preparadas:

| Carpeta | Proyecto |
| --- | --- |
| `feather-rise/` | Feather Rise (ya tiene contenido) |
| `candela-bros/` | Candela Bros |
| `andyengine/` | AndyEngine |
| `andy-validator/` | Andy Validator |
| `ale-joyride/` | Ale Joyride (aún sin tarjeta con vídeo) |
| `bolera-virtual/` | Bolera virtual (aún sin tarjeta con vídeo) |

Si falta `poster.jpg`, la web usa la portada de itch.io (si existe) o un bloque de color. Si falta `preview.mp4`, simplemente no hay vídeo.

Aviso: la subida desde la web de GitHub admite archivos de hasta 25 MB. Con `git push` el límite es de 100 MB, pero conviene mantener los vídeos pequeños.
