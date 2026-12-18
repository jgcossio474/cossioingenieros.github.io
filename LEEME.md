# Sitio web de Cossio Ingenieros: cómo publicarlo gratis en GitHub Pages

El sitio queda en una dirección como `https://cossioingenieros.github.io`. Esa dirección sirve para tres cosas:

1. La página pública de la empresa.
2. La política de privacidad de Tubitos, que pide Google Play: `https://cossioingenieros.github.io/tubitos/privacidad.html`
3. El archivo `app-ads.txt` que pide AdMob, que tiene que estar en la raíz: `https://cossioingenieros.github.io/app-ads.txt`

## Paso 1. Crear la cuenta de GitHub

1. Entra a github.com y dale "Sign up". Usa tu Gmail personal.
2. Como nombre de usuario escoge **cossioingenieros**. Si está ocupado, usa otro parecido, por ejemplo `cossio-ingenieros`. La dirección del sitio usa ese nombre, así que en todo lo que sigue cambias "cossioingenieros" por el que te hayan dado.
3. Verifica el correo que te manda GitHub.

## Paso 2. Crear el repositorio del sitio

1. Arriba a la derecha: "+" > **New repository**.
2. En "Repository name" escribe exactamente `cossioingenieros.github.io` (tu usuario seguido de `.github.io`).
3. Déjalo en **Public** y dale "Create repository".

## Paso 3. Subir los archivos

1. En el repositorio recién creado, haz clic en el enlace **"uploading an existing file"**.
2. Descomprime el .zip del sitio en tu computador. Abre la carpeta `sitio` y arrastra **todo su contenido** a la página de GitHub: `index.html`, `app-ads.txt` y las carpetas `img` y `tubitos`. No arrastres la carpeta `sitio` como tal, sino lo que tiene adentro.
3. Abajo dale "Commit changes".

## Paso 4. Activar GitHub Pages

1. En el repositorio: **Settings** > **Pages**.
2. En "Source" escoge "Deploy from a branch", en "Branch" escoge `main` y la carpeta `/ (root)`, y dale **Save**.
3. Espera uno o dos minutos y abre `https://cossioingenieros.github.io`. Debe aparecer la página.

## Paso 5. Poner la dirección en Play Console y en AdMob

- **Play Console:** cuando te aprueben la cuenta, en la ficha de Tubitos (Presencia en la tienda > Ficha principal y Detalles de la tienda) pon:
  - Sitio web: `https://cossioingenieros.github.io`
  - Política de privacidad: `https://cossioingenieros.github.io/tubitos/privacidad.html`
- **AdMob:** después de publicar el juego y vincularlo con la tienda, en Apps > app-ads.txt AdMob revisa solo el archivo. El archivo ya tiene tu ID de editor (`pub-3821471351037138`).

## Para cambiar algo después

En GitHub entra al archivo, toca el lápiz (Edit), haz el cambio y dale "Commit changes". En uno o dos minutos se ve en la página. Cuando Tubitos esté publicado, cambia el aviso "Muy pronto en Google Play" por el enlace de la tienda, o pásame el enlace y te dejo los archivos listos.
