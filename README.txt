MI CAJA – PESCADERÍA (proyecto Android)

Este proyecto contiene una app Android sencilla que abre la caja registradora sin necesitar internet. Los productos y el historial se guardan localmente en el almacenamiento del navegador integrado (WebView).

IMPORTANTE: aquí se entrega el PROYECTO FUENTE de Android Studio, no un APK ya compilado. Para generar el APK se necesita Android Studio y el SDK de Android en una computadora.

Cómo generar el APK:
1. Instala Android Studio en una computadora.
2. Descomprime la carpeta MiCajaPescaderia.
3. En Android Studio selecciona Open y abre esa carpeta.
4. Espera a que Gradle termine de sincronizar y descargar los componentes necesarios.
5. Ve a Build > Build Bundle(s) / APK(s) > Build APK(s).
6. Android Studio mostrará la ubicación del APK generado. Normalmente será app/build/outputs/apk/debug/app-debug.apk.
7. Pasa ese APK a tu Android e instálalo. Puede que Android te pida autorizar la instalación desde esa fuente.

La app no imprime ni genera tickets. Al cobrar, guarda la venta en el historial y limpia la cuenta para el siguiente cliente.
