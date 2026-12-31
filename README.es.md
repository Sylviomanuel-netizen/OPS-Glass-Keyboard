![OPS GLASS — BLACKARCH OPS Keyboard](art/ops-glass-hero.png)

<h1 align="center">OPS GLASS</h1>
<p align="center"><strong>BLACKARCH OPS KEYBOARD · Compañero de OPS Terminal</strong></p>
<p align="center"><img src="art/ops-glass-icon.png" width="112" alt="Icono de OPS GLASS"></p>

[English](README.md) · [Hoja de ruta](ROADMAP.md) · [Seguridad](SECURITY.md) · [OPS Terminal](https://github.com/Sylviomanuel-netizen/OPS-Terminal) · [OPS Keyboard](https://github.com/Sylviomanuel-netizen/OPS-Keyboard)

OPS GLASS es un prototipo independiente de teclado para Android con una identidad de cristal cian y negro. Es un proyecto separado de [OPS Keyboard](https://github.com/Sylviomanuel-netizen/OPS-Keyboard).

> **ALPHA · EN DESARROLLO** — El usuario informó que se compiló un APK de prueba `0.1.1-alpha` basado en HeliBoard. La fuente publicada se reconstruyó desde el commit fijado y las transformaciones registradas. El icono añadido para esta publicación **todavía no se ha compilado ni probado**. No hay APK publicado en este repositorio.

La fuente completa está en [ops-glass-0.1.1-alpha-source.zip](source/ops-glass-0.1.1-alpha-source.zip). Requiere JDK 17, Android SDK API 37, Gradle 9.7.1 y NDK `28.0.13004108`. Después de revisar las licencias del SDK, descomprime el archivo y ejecuta `./gradlew assembleDebug` en la carpeta resultante.

También se conserva por separado el [experimento basado en Hacker's Keyboard](source/ops-glass-hacker-0.2.0-alpha-source.zip). El usuario informó que la barra espaciadora quedaba tapada; no es una versión estable.

El prototipo solicita transparencia en la ventana del teclado, pero la visibilidad del fondo depende de Android, el dispositivo y la aplicación de abajo. Faltan pruebas de compatibilidad, espacio, accesibilidad y privacidad. El APK informado declaraba permisos de diccionario, arranque y vibración; no declaraba internet, micrófono ni contactos. Consulta [seguridad](SECURITY.md) y [validación](docs/VALIDATION.md).

Basado en HeliBoard, OpenBoard y AOSP; se conservan sus avisos y licencias en el archivo fuente. Créditos: Juan Favela y SOL (asistencia de IA); mantenimiento por BLACKARCH OPS. El banner es una ilustración conceptual.
