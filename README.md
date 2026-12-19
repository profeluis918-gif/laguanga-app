# La Guanga FM 102.1 — Aplicación instalable

Emisora escolar de la Institución Educativa San Juan, Ipiales, Nariño.
PWA para Android e iPhone; sin APK, App Store, Google Play ni dependencias.
Señal de radio: https://stream.zeno.fm/rh2kqsdgp67tv

## Publicar gratuitamente mediante GitHub Pages

1. Inicia sesión en GitHub, preferiblemente con una cuenta propia de La Guanga FM.
2. Crea un repositorio público llamado `laguanga-app`.
3. Descomprime el archivo ZIP. En el repositorio, selecciona **Add file > Upload files** y sube todos los archivos descomprimidos y la carpeta `icons` conservando su estructura.
4. Presiona **Commit changes**.
5. Accede a **Settings > Pages > Deploy from a branch**. Selecciona **main**, **/ (root)** y pulsa **Save**.
6. Espera que termine **pages build and deployment** en Actions.
7. Copia la dirección pública que genera GitHub Pages. No utilices los ejemplos como enlaces reales antes de la publicación.

## Enlaces de Odoo

- Android: la URL publicada del repositorio (termina en `/laguanga-app/`).
- iPhone: la misma URL seguida de `iphone.html`.
- La página iPhone contiene solo instrucciones, sin botón para reproducir, para evitar confundir al oyente.
- En iPhone, el botón Instalar de la aplicación principal redirige a la página de instalación. Tras instalar como app web, se abre directamente el reproductor.
- En Android, el botón Instalar intenta abrir el instalador nativo cuando está disponible, y si no, explica cómo instalar desde Chrome.
- La app no instala automáticamente en iOS: el usuario confirma en el menú propio de Safari.

## Verificar

Prueba desde los dos sistemas: audio en vivo, pausa, icono instalado, reapertura desde la pantalla de inicio y retorno al reproductor. La interfaz se guarda para uso sin conexión, pero la emisión en vivo requiere internet. El audio de fondo depende del sistema y del navegador.

## Actualización

Sitio web oficial: https://la-guanga.odoo.com/. El botón Sitio web abre esta dirección; Facebook permanece en la sección Nosotros.
No se incorpora publicidad propia ni seguimiento; el proveedor del streaming puede aplicar sus propias condiciones.

