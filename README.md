<p align="center">
  <img src="assets/logo.svg" width="96" alt="Open CAD Studio logo">
</p>

<h1 align="center">OpenCADStudio Android</h1>

<p align="center">
  Build comunitaria de <strong>OpenCADStudio</strong> enfocada en Android (arm64-v8a).
  <br>
  Basada en el proyecto original de <a href="https://github.com/HakanSeven12/OpenCADStudio">HakanSeven12/OpenCADStudio</a>.
</p>

<p align="center">
  <a href="https://github.com/kipzitox/OpenCADStudio-android/releases/tag/android-fix-v2026.49.1"><img alt="Android APK release" src="https://img.shields.io/badge/Android-APK%20arm64--v8a-3DDC84?logo=android&logoColor=white"></a>
  <a href="LICENSE"><img alt="GPL-3.0 license" src="https://img.shields.io/badge/license-GPL--3.0-blue"></a>
  <a href="https://ko-fi.com/kipzitox"><img alt="Ko-fi" src="https://img.shields.io/badge/Ko--fi-donar-FF5E5B?logo=ko-fi&logoColor=white"></a>
</p>

---

## Sobre este repositorio

Este repositorio se centra en la **versi?n Android** de OpenCADStudio.

La base es el c?digo fuente oficial de **OpenCADStudio v2026.49** (upstream), con correcciones espec?ficas para mejorar la experiencia en Android, especialmente al usar **teclado y mouse f?sicos**.

> Este es un proyecto comunitario/no oficial. No est? afiliado ni respaldado por Autodesk.

## Cr?ditos

- **Proyecto original:** [OpenCADStudio](https://github.com/HakanSeven12/OpenCADStudio) por [HakanSeven12](https://github.com/HakanSeven12) y contribuidores.
- **Motor/UI base:** Rust + ecosistema upstream usado por OpenCADStudio (incluyendo iced/winit/wgpu y dependencias del proyecto original).
- **Build/fixes Android de esta versi?n:** comunidad (este repositorio).

Por favor conserva los cr?ditos y la licencia original al redistribuir o modificar.

## Qu? incluye esta versi?n

- Base: **OpenCADStudio v2026.49**.
- APK Android **arm64-v8a**.
- Correcci?n de entrada para Android (winit):
  - Mouse/trackpad f?sico: movimiento/hover, scroll, clic izquierdo/derecho/medio.
  - Teclado f?sico: env?o de texto Unicode en pulsaci?n (`KeyEvent.text`) manteniendo eventos de tecla.
- Ajuste Android de guardado: libera el bloqueo de edici?n despu?s de guardar para facilitar abrir el archivo en AutoCAD.
- Workflow de CI para compilar y publicar APK Android.

## Descargar APK

- **Release:** [android-fix-v2026.49.1](https://github.com/kipzitox/OpenCADStudio-android/releases/tag/android-fix-v2026.49.1)
- **Archivo:** `OpenCADStudio-android-fix-v2026.49.1-arm64.apk`

Instalaci?n manual en Android (arm64-v8a).

## Notas de uso

- Este APK est? enfocado en Android arm64.
- Flujo recomendado para continuar un archivo en AutoCAD:
  - guarda el archivo en OpenCADStudio,
  - cierra el archivo/sesi?n en OpenCADStudio,
  - y luego ?brelo en AutoCAD.
- La versi?n Android incluye un ajuste para liberar el bloqueo de edici?n tras guardar (handoff a AutoCAD).
- Si encuentras un problema, incluye pasos claros para reproducirlo y el modelo de dispositivo/Android.

## Compilaci?n (Android)

El proyecto usa el flujo Android del proyecto upstream (`android/` + `cargo-apk`).

Requisitos generales:
- Rust stable + target `aarch64-linux-android`
- Android NDK
- `cargo-apk`

El workflow incluido en `.github/workflows/android-fix.yml` muestra el flujo de compilaci?n usado para generar el APK de release.

## Donaciones

Si este build te ayuda y quieres apoyar el trabajo:

- Ko-fi: **https://ko-fi.com/kipzitox**

## Licencia

Este repositorio mantiene la licencia del proyecto original: **GPL-3.0** (ver [LICENSE](LICENSE)).

OpenCADStudio y este build comunitario no son productos de Autodesk. DWG/DXF son formatos usados para interoperabilidad.
