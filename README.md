# Jose Luis Pastor — Web de consultoría geoespacial

Web de una sola página, bilingüe ES/EN, orientada a **vender servicios de consultoría GIS** (captación de leads). Estética de tecnología geoespacial: fondo animado de estrellas, globo terráqueo wireframe y satélites en órbita.

Funnel: **Retos → Servicios → Cómo trabajo → Por qué yo → Experiencia → Proyectos → Contacto** (formulario real + WhatsApp + Calendly).

## Estructura

```
.
├── index.html               # Web comercial fusionada (la definitiva)
├── index-cv-original.html   # Copia de seguridad del portfolio/CV original
├── index-comercial.html     # Versión comercial previa (referencia)
├── css/
│   └── styles.css           # Estilos (tema cosmos oscuro)
├── js/
│   ├── main.js              # Idioma ES/EN, animaciones, formulario, WhatsApp/Calendly
│   └── main.original.js     # Copia de seguridad del JS original
├── assets/
│   └── favicon.svg          # Logo / icono de pestaña
├── CV_ES.pdf                # CV descargable (español)
└── CV_EN.pdf                # CV descargable (inglés)
```

Es un sitio **100% estático**: no necesita build ni servidor. Se puede publicar en cualquier hosting estático.

## ⚙️ Configuración antes de publicar

Edita estos 3 valores para que la web quede operativa:

1. **Formulario de contacto (Web3Forms)** — en `index.html`, busca `TU_ACCESS_KEY_WEB3FORMS`:
   - Entra en <https://web3forms.com>, escribe tu email (`joseluispastoralemany@gmail.com`) y te envían una *access key* gratuita (sin crear cuenta).
   - Pega esa clave en `<input type="hidden" name="access_key" value="AQUÍ">`.
   - Si no la configuras, el formulario cae automáticamente a `mailto` para no perder el contacto.
2. **WhatsApp y Calendly** — en `js/main.js`, al principio, en el objeto `CONFIG`:
   - `whatsapp`: número en formato internacional solo con dígitos (ya puesto: `34667280096`).
   - `calendly`: sustituye `https://calendly.com/TU-USUARIO/reunion` por tu enlace real de Calendly/Cal.com.

## Desarrollo local

Abrir `index.html` en el navegador. Para servirlo con un servidor local (recomendado para rutas relativas):

```bash
# Python
python -m http.server 8000
# o Node
npx serve
```

Luego visita `http://localhost:8000`.

## Publicar en GitHub Pages

1. Crear un repositorio en GitHub (p. ej. `cv-web` o `jose-luis-pastor.github.io`).
2. Desde esta carpeta:

   ```bash
   git init
   git add .
   git commit -m "Primera versión del portfolio web"
   git branch -M main
   git remote add origin https://github.com/USUARIO/REPO.git
   git push -u origin main
   ```

3. En GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, rama `main`, carpeta `/ (root)`. Guardar.
4. En 1-2 minutos estará online en `https://USUARIO.github.io/REPO/`.
5. (Opcional) **Dominio propio**: en *Settings → Pages → Custom domain*, escribe tu dominio y añade los registros DNS que indique GitHub. HTTPS es gratis.

Cada `git push` a `main` actualiza la web automáticamente.

## Notas

- El botón "Descargar CV" descarga `CV_ES.pdf` o `CV_EN.pdf` según el idioma seleccionado en la web: mantén ambos junto al `index.html`.
- El formulario de contacto envía el mensaje directamente a tu email vía Web3Forms (AJAX, sin backend propio). Incluye honeypot anti-spam.
- Botones de WhatsApp (con mensaje prerredactado, adaptado al idioma) y Calendly en la sección de contacto, más un botón flotante de WhatsApp.
- Textos ES/EN mediante atributos `data-es` / `data-en`; el idioma se cambia con los botones ES/EN de la barra.
- Selector de **tema claro/oscuro** (interruptor ☀/☾ en la barra). Por defecto oscuro; recuerda la elección en `localStorage` y se aplica antes de pintar (sin parpadeo). El fondo animado se recolorea según el tema.
