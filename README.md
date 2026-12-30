# Visor BIM IFC

Visor web de modelos IFC al estilo del BIM Viewer de Dalux. Es una sola página (`index.html`) que funciona directamente en GitHub Pages, sin servidor ni instalación. Los archivos IFC se procesan dentro del navegador con [web-ifc](https://github.com/ThatOpen/engine_web-ifc) y [three.js](https://threejs.org).

## Funciones

Barra izquierda (mismas herramientas que el visor de BIM 360):

- **Marcas de revisión**: dibuja sobre la vista (flecha, rectángulo, nube, círculo, mano alzada y texto, en 5 colores) y la guarda con su punto de vista. Al abrirla, vuelve a esa cámara y muestra el dibujo.
- **Incidencias**: se anclan a un punto del modelo con título, tipo, estado (Abierta, En curso, Respondida, Cerrada), responsable y fecha límite. Se pueden filtrar y ordenar, y exportar a Excel (CSV).
- **Planos y vistas**: en 2D, una planta por nivel (corte a 1,20 m, vista superior sin rotación); en 3D, la vista predeterminada y las vistas que guardes.
- **Láminas (contenido 2D del IFC)**, en *Planos y vistas → 2D*: ejes (IfcGrid) con sus burbujas, anotaciones (IfcAnnotation: líneas, arcos y textos) y documentos vinculados (IfcDocumentReference). Se dibujan sobre el modelo y aparecen en las plantas a la altura del corte. Revit y ArchiCAD no exportan las láminas dentro del IFC, así que se ve lo 2D que el archivo traiga.
- **Historial**: versiones de cada modelo guardado en la nube (cada vez que guardas un archivo con el mismo nombre se crea una versión nueva). Puedes abrir una versión anterior.
- **Fases**: filtra por la fase de Revit (propiedad *Fase de creación* / *Phase Created*) si viene en el IFC.
- **Niveles**: clic en un nivel para ver solo ese nivel; botón *Planta* para abrir su planta 2D.

Barra inferior derecha:

- **Explorador del modelo** (árbol y categorías), **Propiedades**, **Configuración** (fondo, cuadrícula, color de selección, decimales, borrar medidas) y **Pantalla completa**.
- **‹ ▦ ›**: menú para cambiar entre los modelos guardados en la nube (o agregarlos con **+** para verlos federados), y flechas para pasar al anterior o al siguiente.

Barra superior: cargar IFC, seleccionar, medir, crear incidencia, corte, vistas, ajustar, aislar, ocultar, mostrar todo, rayos X, captura, propiedades y **Guardar** en la nube.

Las marcas de revisión, incidencias y vistas guardadas quedan en el navegador de cada persona; se comparten con *Exportar* / *Importar*.

Atajos: `F` ajustar · `H` ocultar · `I` aislar · `A` mostrar todo · `X` rayos X · `M` medir · `C` incidencia · `Esc` cancelar · `Ctrl+Z` deshacer en marcas.

## Publicar en GitHub Pages

1. Crea un repositorio nuevo en GitHub (por ejemplo `visor-ifc`).
2. Sube el contenido de esta carpeta (`index.html`, `.nojekyll`, `README.md` y las carpetas `models/` y `vendor/`).
3. En el repositorio: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, rama `main`, carpeta `/ (root)` → **Save**.
4. En uno o dos minutos el visor queda en `https://TU-USUARIO.github.io/visor-ifc/`.

## Guardar modelos en la nube

1. Abre el IFC con **Cargar IFC** (o arrastrándolo al visor).
2. Pulsa **Guardar** (al lado de *Propiedades*). El archivo se sube a la carpeta `models/` de este repositorio y queda en la lista **Modelos en la nube** para cualquiera que abra el visor (tarda 1 o 2 minutos en aparecer para los demás).
3. La primera vez el visor pide un **token de GitHub**. Créalo en <https://github.com/settings/personal-access-tokens/new> como *Fine-grained token*:
   - *Repository access*: **Only select repositories** → `visor-ifc`.
   - *Permissions → Contents*: **Read and write**.
   - Copia el token (`github_pat_…`) y pégalo en el visor. Queda guardado solo en ese navegador; no se sube a ningún lado.

Si guardas un modelo con el mismo nombre que uno existente, se reemplaza. Cada modelo guardado también se puede abrir con un enlace directo:

`https://TU-USUARIO.github.io/visor-ifc/?model=models/Nombre%20del%20modelo.ifc`

Para varios modelos a la vez se separan con coma: `?model=models/ARQ.ifc,models/EST.ifc`

**Límites de GitHub:** cada archivo puede pesar como máximo 100 MB (GitHub avisa desde 50 MB). GitHub Pages **no** sirve archivos guardados con Git LFS, así que para modelos más grandes conviene alojarlos en otro servicio que permita CORS y abrirlos con `?model=https://...`.

**Privacidad:** si el repositorio es público, cualquiera con el enlace puede descargar los IFC de `models/`. Los archivos que se abren con *Cargar IFC* desde el equipo nunca salen del navegador.
