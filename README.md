# Visor BIM IFC

Visor web de modelos IFC al estilo del BIM Viewer de Dalux. Es una sola página (`index.html`) que funciona directamente en GitHub Pages, sin servidor ni instalación. Los archivos IFC se procesan dentro del navegador con [web-ifc](https://github.com/ThatOpen/engine_web-ifc) y [three.js](https://threejs.org).

## Funciones

- **Cargar IFC**: botón, arrastrar y soltar, o desde URL. Se pueden cargar varios modelos a la vez (arquitectura + estructura + MEP) y quedan federados en la misma posición.
- **Niveles**: encender o apagar cada IfcBuildingStorey, o ver solo uno.
- **Árbol del modelo**: Proyecto › Sitio › Edificio › Nivel › Elementos, con búsqueda por nombre, clase o GlobalId.
- **Categorías**: muros, losas, pilares, puertas, etc. (los espacios IfcSpace parten ocultos).
- **Propiedades**: atributos, Psets, cantidades, propiedades de tipo y materiales del elemento seleccionado.
- **Herramientas**: plano de corte (planta o vertical), medición de distancias, aislar, ocultar, rayos X, vistas predefinidas, captura PNG.
- **Comentarios** anclados a un punto del modelo con la vista de cámara. Se guardan en el navegador de cada persona; se comparten con *Exportar* / *Importar* (JSON).
- **Guardar en la nube**: sube el modelo abierto a este repositorio para que quede disponible para todos.
- **Enlace para compartir**: abre los mismos modelos con la misma vista.

Atajos: `F` ajustar · `H` ocultar · `I` aislar · `A` mostrar todo · `X` rayos X · `M` medir · `C` comentar · `Esc` cancelar.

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
