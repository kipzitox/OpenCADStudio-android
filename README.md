<p align=\"center\">
  <img src=\"assets/logo.svg\" width=\"96\" alt=\"Open CAD Studio logo\">
</p>

<h1 align=\"center\">OpenCADStudio Android</h1>

<p align=\"center\">
  Build comunitaria de <strong>OpenCADStudio</strong> enfocada en Android (arm64-v8a).
  <br>
  Basada en el proyecto original de <a href=\"https://github.com/HakanSeven12/OpenCADStudio\">HakanSeven12/OpenCADStudio</a>.
</p>

<p align=\"center\">
  <a href=\"https://github.com/kipzitox/OpenCADStudio-android/releases/tag/android-fix-mouse-keyboard-v2026.49\"><img alt=\"Android APK release\" src=\"https://img.shields.io/badge/Android-APK%20arm64--v8a-3DDC84?logo=android&logoColor=white\"></a>
  <a href=\"LICENSE\"><img alt=\"GPL-3.0 license\" src=\"https://img.shields.io/badge/license-GPL--3.0-blue\"></a>
  <a href=\"https://ko-fi.com/kipzitox\"><img alt=\"Ko-fi\" src=\"https://img.shields.io/badge/Ko--fi-donar-FF5E5B?logo=ko-fi&logoColor=white\"></a>
</p>

---

## Sobre este repositorio

Este repositorio se centra en la **versión Android** de OpenCADStudio.

La base es el código fuente oficial de **OpenCADStudio v2026.49** (upstream), con correcciones específicas para mejorar la experiencia en Android, especialmente al usar **teclado y mouse físicos**.

> Este es un proyecto comunitario/no oficial. No está afiliado ni respaldado por Autodesk.

## Créditos

- **Proyecto original:** [OpenCADStudio](https://github.com/HakanSeven12/OpenCADStudio) por [HakanSeven12](https://github.com/HakanSeven12) y contribuidores.
- **Motor/UI base:** Rust + ecosistema upstream usado por OpenCADStudio (incluyendo iced/winit/wgpu y dependencias del proyecto original).
- **Build/fixes Android de esta versión:** comunidad (este repositorio).

Por favor conserva los créditos y la licencia original al redistribuir o modificar.

## Qué incluye esta versión

- Base: **OpenCADStudio v2026.49**.
- APK Android **arm64-v8a**.
- Corrección de entrada para Android (winit):
  - Mouse/trackpad físico: movimiento/hover, scroll, clic izquierdo/derecho/medio.
  - Teclado físico: envío de texto Unicode en pulsación (KeyEvent.text) manteniendo eventos de tecla.
- Workflow de CI para compilar y publicar APK Android.

## Descargar APK

- **Release:** [android-fix-mouse-keyboard-v2026.49](https://github.com/kipzitox/OpenCADStudio-android/releases/tag/android-fix-mouse-keyboard-v2026.49)
- **Archivo:** OpenCADStudio-android-fix-mouse-keyboard-android-arm64.apk

Instalación manual en Android (arm64-v8a).

## Notas de uso

- Este APK está enfocado en Android arm64.
- Si editas un archivo en OpenCADStudio y luego quieres continuar en AutoCAD:
  - guarda el archivo,
  - cierra el archivo/sesión en OpenCADStudio,
  - y luego ábrelo en AutoCAD.
  
  Esto evita conflictos de bloqueo/edición entre aplicaciones.
- Si encuentras un problema, incluye pasos claros para reproducirlo y el modelo de dispositivo/Android.

## Compilación (Android)

El proyecto usa el flujo Android del proyecto upstream (ndroid/ + cargo-apk).

Requisitos generales:
- Rust stable + target arch64-linux-android
- Android NDK
- cargo-apk

El workflow incluido en .github/workflows/android-fix.yml muestra el flujo de compilación usado para generar el APK de release.

## Donaciones

Si este build te ayuda y quieres apoyar el trabajo:

- Ko-fi: **https://ko-fi.com/kipzitox**

## Licencia

Este repositorio mantiene la licencia del proyecto original: **GPL-3.0** (ver [LICENSE](LICENSE)).

OpenCADStudio y este build comunitario no son productos de Autodesk. DWG/DXF son formatos usados para interoperabilidad.
