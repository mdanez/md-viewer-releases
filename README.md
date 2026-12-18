# MD Viewer

Visor y editor de Markdown para macOS y Windows que muestra los documentos **igual que GitHub**,
sin configurar nada.

- **Front matter** (el bloque `---` del inicio) como tabla, no como un título gigante.
- **Alerts** de GitHub (`[!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]`, `[!CAUTION]`) con sus
  colores e íconos.
- **Diagramas Mermaid**, con un visor a pantalla completa con zoom.
- Tablas, listas de tareas, notas al pie, fórmulas (KaTeX), código resaltado y emoji.
- Editor con vista previa al lado, índice del documento y tema claro u oscuro según el sistema.

Este repositorio solo publica los instaladores y recibe los reportes. MD Viewer es gratuito; el
código fuente no es público.

## Descargar

Descarga la última versión desde **[Releases](https://github.com/mdanez/md-viewer-releases/releases/latest)**,
en la sección *Assets*:

| Sistema | Archivo |
|---|---|
| macOS 13 o superior (Apple Silicon e Intel) | `MD.Viewer_x.y.z_universal.dmg` |
| Windows 10 u 11 | `MD.Viewer_x.y.z_x64-setup.exe` (o el `.msi` para instalaciones gestionadas) |

> [!IMPORTANT]
> MD Viewer todavía **no está firmado** por Apple ni por Microsoft (la firma cuesta dinero cada
> año). Por eso, la primera vez que lo abras el sistema mostrará un aviso de seguridad. Es normal:
> solo hay que autorizarlo una vez.

## Instalar en macOS

1. Descarga `MD.Viewer_x.y.z_universal.dmg`.
2. Abre el DMG y **arrastra MD Viewer a la carpeta Aplicaciones**.
3. Expulsa el DMG y abre MD Viewer desde Aplicaciones o Spotlight.
4. Aparecerá el aviso *"Apple no pudo verificar que MD Viewer no contenga software malicioso"*.
   Pulsa **Listo**. No pulses *Trasladar a la papelera*.
5. Abre **Ajustes del Sistema → Privacidad y seguridad** y baja hasta la sección *Seguridad*.
   Verás *"Se bloqueó el uso de MD Viewer…"*: pulsa **Abrir igualmente** y confirma con tu
   contraseña o Touch ID.
6. Vuelve a abrir MD Viewer y pulsa **Abrir**. A partir de aquí abre sin avisos.

> [!TIP]
> Si usas la Terminal, puedes cambiar los pasos 4 a 6 por este comando, que quita la marca de
> «descargado de internet»:
>
> ```bash
> xattr -dr com.apple.quarantine "/Applications/MD Viewer.app"
> ```

Para abrir siempre los `.md` con MD Viewer: clic derecho sobre un archivo `.md` → **Obtener
información** → en **Abrir con** elige **MD Viewer** → **Cambiar todo…**

## Instalar en Windows

1. Descarga `MD.Viewer_x.y.z_x64-setup.exe`.
2. Si el navegador avisa de que el archivo *no se descarga habitualmente*, abre el menú de la
   descarga (**…**) y elige **Conservar**.
3. Ábrelo. Si aparece **"Windows protegió su PC"** (SmartScreen), pulsa **Más información →
   Ejecutar de todas formas**.
4. Sigue el instalador: **Siguiente → Instalar → Finalizar**. Se instala para tu usuario y no pide
   permisos de administrador. WebView2 ya viene incluido en Windows 10 y 11.

Para abrir siempre los `.md` con MD Viewer: clic derecho sobre un archivo → **Abrir con** →
**Elegir otra aplicación** → **MD Viewer** → **Siempre**.

## Atajos

| Atajo (macOS · Windows) | Acción |
|---|---|
| ⌘O · Ctrl+O | Abrir |
| ⌘S · Ctrl+S | Guardar |
| ⌘⇧S · Ctrl+Shift+S | Guardar como |
| ⌘1 · ⌘2 · ⌘3 (Ctrl en Windows) | Editor · Dividido · Solo vista |
| ⌘⇧O · Ctrl+Shift+O | Mostrar u ocultar el índice |

## Actualizar y desinstalar

- **Actualizar:** MD Viewer busca versiones nuevas al abrirse y te avisa con un recuadro abajo a
  la derecha. Pulsa **Actualizar y reiniciar** y listo; si tienes cambios sin guardar, te pregunta
  antes. También puedes buscar a mano pulsando el número de versión en la barra inferior. La app
  solo consulta esta página de releases, sin enviar datos.
  Si tienes la versión 0.2.1 o una anterior, descarga e instala la nueva una última vez a mano: en
  macOS, arrastra la app a Aplicaciones y elige **Reemplazar**.
- **Desinstalar en macOS:** arrastra MD Viewer de Aplicaciones a la Papelera.
- **Desinstalar en Windows:** Configuración → Aplicaciones → MD Viewer → Desinstalar.

## ¿Algo no funciona?

Abre un [issue](https://github.com/mdanez/md-viewer-releases/issues/new/choose). Si un documento se
ve distinto que en GitHub, adjunta el `.md` que falla (o un fragmento mínimo).

Para problemas de seguridad, no abras un issue público: sigue [SECURITY.md](SECURITY.md).

## Licencia

MD Viewer es gratuito para uso personal y profesional. Consulta los términos en
[LICENSE.md](LICENSE.md).
