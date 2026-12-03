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
- **Enlace para compartir**: abre los mismos modelos con la misma vista.

Atajos: `F` ajustar · `H` ocultar · `I` aislar · `A` mostrar todo · `X` rayos X · `M` medir · `C` comentar · `Esc` cancelar.

## Publicar en GitHub Pages

1. Crea un repositorio nuevo en GitHub (por ejemplo `visor-ifc`).
2. Sube el contenido de esta carpeta (`index.html`, `.nojekyll`, `README.md` y la carpeta `models/`).
3. En el repositorio: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, rama `main`, carpeta `/ (root)` → **Save**.
4. En uno o dos minutos el visor queda en `https://TU-USUARIO.github.io/visor-ifc/`.

## Publicar modelos para que se abran desde internet

1. Copia el archivo `.ifc` en la carpeta `models/`.
2. Agrégalo a `models/models.json`:

   ```json
   [
     { "file": "ejemplo.ifc", "name": "Modelo de ejemplo", "description": "Edificio de 2 pisos" },
     { "file": "Locales Comerciales.ifc", "name": "Locales comerciales + trastienda" }
   ]
   ```

3. El modelo aparece en **Modelos → Modelos publicados**, y también se puede abrir directo con un enlace:

   `https://TU-USUARIO.github.io/visor-ifc/?model=models/Locales%20Comerciales.ifc`

   Para varios modelos a la vez se separan con coma: `?model=models/ARQ.ifc,models/EST.ifc`

**Límites de GitHub:** cada archivo puede pesar como máximo 100 MB (GitHub avisa desde 50 MB). GitHub Pages **no** sirve archivos guardados con Git LFS, así que para modelos más grandes conviene alojarlos en otro servicio que permita CORS y abrirlos con `?model=https://...`.

**Privacidad:** si el repositorio es público, cualquiera con el enlace puede descargar los IFC de `models/`. Los archivos que se abren con *Cargar IFC* desde el equipo nunca salen del navegador.
