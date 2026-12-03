# Recepción de Mercancía (APK)

Archivos del repositorio (en la raíz): `index.html` (la app), `icon.jpg` (el icono) y `.github/workflows/build-apk.yml`.

1. Sube los tres al repositorio (rama `main`).
2. Pestaña **Actions** → **Compilar APK** → **Run workflow** (o se compila solo en cada push).
3. Cuando termine (unos 5-8 min), abre la ejecución y descarga **Recepcion-Mercancia-APK** (Artifacts). Es un .zip con `app-debug.apk` dentro.
4. Instala el APK en el teléfono (permite "instalar apps desconocidas").

Para actualizar la app: reemplaza `index.html` y vuelve a compilar.
Para cambiar el icono: reemplaza `icon.jpg` (cuadrado, 1024x1024) y vuelve a compilar.

Los archivos que exporta la app (PDF, CSV, JSON) se guardan en la carpeta **Descargas** del teléfono.
