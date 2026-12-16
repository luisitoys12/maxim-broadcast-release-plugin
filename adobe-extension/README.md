# Maxim to OBS — extensión de Adobe (CEP)

Panel de Adobe Creative Cloud que conecta **Premiere Pro, After Effects y Photoshop** con **OBS Studio** por WebSocket: marcadores en la línea de tiempo, control de reproducción y envío del fotograma activo a una fuente de imagen de OBS.

- ID del bundle: `com.maxim.to.obs`
- Hosts soportados: Premiere Pro 14+, After Effects 17+, Photoshop 21+
- Licencia: GNU GPL v2 (ver el `LICENSE` del repositorio)

## Estado

Es un prototipo. La conexión con OBS usa el protocolo WebSocket v5 (puerto `4455` por defecto) y varias funciones de sincronización no están verificadas de punta a punta. No lo tomes como un producto terminado.

## Archivos

| Archivo | Qué es |
| --- | --- |
| `CSXS/manifest.xml` | Manifiesto CEP: hosts, versión y punto de entrada del panel. |
| `index.html` | Interfaz del panel y lógica de conexión con OBS. |
| `host.jsx` | ExtendScript que corre dentro de la aplicación de Adobe. |
| `CSInterface.js` | Puente estándar de Adobe entre el panel y ExtendScript. |

Los archivos temporales que se comparten con OBS (overlays, fotogramas) se escriben en la carpeta temporal del usuario actual, que se resuelve al arrancar el panel; no hay rutas fijas de ninguna máquina dentro del código.

## Instalación

1. Copia esta carpeta a:
   `C:\Program Files (x86)\Common Files\Adobe\CEP\extensions\com.maxim.to.obs`
2. La extensión no está firmada. Para que Adobe la cargue hay que habilitar el modo de depuración de CEP, creando la clave:
   `HKEY_CURRENT_USER\Software\Adobe\CSXS.11` → valor de cadena `PlayerDebugMode` = `1`
   (usa la versión de CSXS que corresponda a tu versión de Creative Cloud).
3. Abre Premiere Pro, After Effects o Photoshop y entra a **Ventana → Extensiones → Maxim to OBS**.

## Uso

1. En OBS, activa el servidor WebSocket (Herramientas → WebSocket Server Settings) y anota puerto y contraseña.
2. En el panel, escribe host, puerto y contraseña, y conecta.
3. Desde ahí puedes crear la fuente de overlay, enviar el fotograma activo y controlar la reproducción de Adobe desde los triggers de OBS.
