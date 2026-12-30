# Maxim Broadcast — playout y gráficos para OBS Studio

Maxim Broadcast es un conjunto de herramientas de emisión construido alrededor de **OBS Studio**, pensado para radios online y canales de TV pequeños que operan con una sola persona: playout, gráficos en pantalla y control remoto en un solo lugar, en vez de armar y pagar varias herramientas sueltas.

Sitio del proyecto: **https://maximbroadcast.net**

---

## Qué hay en este repositorio

- **Compilaciones listas para usar**: `MaximBroadcast-Setup.exe` (instalador del plugin para OBS en Windows), `MaximEditor.exe` (editor de overlays de escritorio) y `MaximRemote.apk` (mando y editor para Android).
- **El sitio del proyecto**: `index.html`, `about.html`, `editor.html`, `procrastin.html`.
- **El código fuente de la extensión de Adobe** en [`adobe-extension/`](adobe-extension/): el panel CEP que conecta Premiere Pro, After Effects y Photoshop con OBS.
- **Notas de versión**: `RELEASE_NOTES.md`.

## Estado del código

Este repositorio se publica bajo **GNU General Public License v2** (ver [`LICENSE`](LICENSE)).

Hoy el código fuente disponible aquí es el de la extensión de Adobe y el del sitio. El fuente del programa principal (el plugin de OBS, la estación de playout y la app Android) **todavía no es público**: vivía en una máquina que ya no existe y está en reconstrucción. Cuando esté de vuelta se publicará en este mismo repositorio, bajo la misma licencia.

Si algo de lo que hay aquí te sirve y quieres el fuente de una parte concreta, abre un issue.

## Descargas

1. **[MaximBroadcast-Setup.exe](https://github.com/luisitoys12/maxim-broadcast-release-plugin/raw/main/MaximBroadcast-Setup.exe)**: instalador todo-en-uno que configura el plugin nativo en tu OBS Studio (incluyendo los docks de Playout y Editor) y crea el acceso directo a la estación de Playout.
2. **[MaximRemote.apk (Android)](https://github.com/luisitoys12/maxim-broadcast-release-plugin/raw/main/MaximRemote.apk)**: aplicación móvil para tablets y teléfonos Android que combina la **Mesa de Control Playout** (remota) con el **Diseñador de Overlays** (local y sin conexión).
3. **[MaximEditor.exe (PC)](https://github.com/luisitoys12/maxim-broadcast-release-plugin/raw/main/MaximEditor.exe)**: editor gráfico de escritorio para Windows para diseñar zócalos y overlays sin consumo de red.

## Características principales

* **Paneles nativos C++ en OBS Studio**: zócalos y paneles (docks) de Playout y Editor integrados en la interfaz de OBS mediante widgets Qt nativos, sin navegador de por medio.
* **App móvil unificada (APK)**: conexión remota al playout por IP o escaneo de código QR, y diseño de zócalos y tercios inferiores sin conexión.
* **Integración OBS ↔ Adobe**: la extensión CEP conecta los programas de diseño con la transmisión en vivo por WebSocket.
    * *Marcadores dinámicos*: al cambiar de escena en OBS se inyectan marcadores en la línea de tiempo activa de Premiere o After Effects.
    * *Control de reproducción*: reproduce o pausa el proyecto de Adobe desde los triggers de OBS.
    * *Sincronización de fotogramas*: exporta el lienzo activo y actualiza la fuente de imagen de OBS.
* **Filtros nativos de TV (OBS 32+)**: filtros de vídeo propios para OBS Studio 32 y superiores.
* **Estación Playout & CG**: control de logotipos en pantalla, marquesinas (ticker), widgets de chat y cintillos de redes sociales.
* **Cancelación de ruido**: remoción de eco acústico (AEC) y supresión de ruido ambiental sin consumo excesivo de CPU.
* **Maxim Flashback**: generador de boletines de noticias con voces TTS de Microsoft.

---

## Instalación

### 1. Playout y plugin de OBS (Windows)

1. Cierra OBS Studio por completo.
2. Ejecuta **`MaximBroadcast-Setup.exe`**. El instalador detecta la carpeta de OBS Studio e instala los plugins.
3. Al terminar, abre **Maxim Playout** desde el acceso directo del escritorio.

### 2. Extensión de Adobe (CEP)

1. Copia la carpeta [`adobe-extension/`](adobe-extension/) a la ruta de extensiones comunes:
   * Windows: `C:\Program Files (x86)\Common Files\Adobe\CEP\extensions\com.maxim.to.obs`
   (También funciona el `maxim-to-obs-adobe.zip` que ya estaba en el repositorio.)
2. Abre Premiere Pro, After Effects o Photoshop y ve a **Ventana → Extensiones → Maxim to OBS**.
3. La extensión no está firmada, así que Adobe exige habilitar el modo de depuración de CEP (`PlayerDebugMode`) para cargarla. Los detalles están en [`adobe-extension/README.md`](adobe-extension/README.md).

---

*Desarrollado para Maxim TV. Apoyamos las transmisiones de alta calidad.*
