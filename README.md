# Observatorio Educativo · Los Lagos

[Abrir el Observatorio publicado](https://pcardenash5-creator.github.io/observatorio-educativo-los-lagos/)

Observatorio publicado en GitHub Pages, a partir de la versión 10 migrada el 24 de noviembre de 2026. El 28 de diciembre de 2026 se incorpora el noveno dashboard: categorías de desempeño ACE 2026. Los ocho dashboards anteriores se conservan idénticos; el portal se actualiza para incorporar la nueva categoría. Se preservan ambos logotipos y el aviso institucional.

**Estado de la migración:** Observatorio publicado en GitHub Pages y repositorio público, con publicación autorizada. Los cambios de site/ en main se despliegan automáticamente; también se puede ejecutar el flujo manualmente.

## Contenido

1. Titulación EMTP.
2. Autorizaciones docentes.
3. Programa de Integración Escolar.
4. Establecimientos y matrícula.
5. Evaluación y desarrollo profesional docente.
6. Asistencia escolar 2022–2025.
7. Convivencia y bienestar educativo.
8. Trayectorias educativas 2026: Educación General y EPJA como universos separados.
9. Categorías de desempeño ACE 2026: Básica y Media, territorio y dependencia, listado de establecimientos, ficha directa por RBD y fuentes.

Los archivos del portal y los dashboards están en `site/`. Sus rutas relativas permiten publicarlos en la dirección de un proyecto de GitHub Pages, manteniendo navegación, apertura individual, descarga HTML y exportaciones de cada panel.

## Publicación inicial

1. Crear o seleccionar un repositorio en la cuenta u organización autorizada. El nombre propuesto es `observatorio-educativo-los-lagos`.
2. Incorporar **todo el contenido de este paquete** en la raíz del repositorio, incluyendo `.github/workflows/pages.yml` y la carpeta `site/`, en la rama `main`. No subir solamente el archivo ZIP ni agregar una carpeta contenedora adicional.
3. En el repositorio, abrir **Settings → Pages → Build and deployment → Source** y seleccionar **GitHub Actions**.
4. Abrir **Actions → Publicar Observatorio en GitHub Pages → Run workflow**. Las siguientes actualizaciones de site/ en main se publican automáticamente. También se puede ejecutar el flujo manualmente desde Actions con Run workflow.
5. Esperar el despliegue correcto y abrir el enlace que GitHub indique en el entorno `github-pages` o en Settings → Pages. El enlace de esta publicación figura al inicio de este documento.

El sitio no requiere instalación de paquetes, compilación ni claves de acceso dentro de los archivos. El flujo usa exclusivamente las acciones oficiales de GitHub y publica la carpeta `site/`.

## Actualizaciones

Modificar los archivos necesarios dentro de `site/` y enviar los cambios a `main`; el flujo los publica automáticamente. Los cambios que solo afectan documentación no generan otro despliegue. Si solo cambia una base o dashboard, comprobar que las cifras de portada y `site/summary.json` sigan correspondiendo al mismo universo y corte. Conservar Educación General y EPJA por separado y las notas metodológicas de cada fuente.

Este repositorio mantiene la publicación de GitHub Pages. Las ediciones de la publicación anterior en Sites no se sincronizan automáticamente con GitHub.

## Uso institucional y acceso

El Observatorio Educativo de Los Lagos es una herramienta de trabajo de uso interno, destinada a las y los funcionarios del Ministerio de Educación de la Región de Los Lagos. Ha sido diseñado por el Departamento de Educación Regional para apoyar la elaboración del Diagnóstico Regional 2027. No se autoriza su uso con fines comerciales.

El aviso de uso interno declara la finalidad del instrumento; no es un control de acceso. La modalidad ordinaria de GitHub Pages publica el sitio en Internet. Publicarlo desde un repositorio privado no lo hace automáticamente privado. La publicación privada de Pages requiere una organización con GitHub Enterprise Cloud y la configuración de acceso correspondiente. Este repositorio y su sitio de GitHub Pages son públicos. El aviso institucional de uso interno no restringe técnicamente su acceso.

## Integridad y procedencia

- Copia de la versión 10 del Observatorio.
- Commit de origen: `488fd4344f7dc9c5630d5cbbde070a64bf2a1098`.
- `INTEGRIDAD_SHA256.json` conserva las huellas de los veinte archivos de la migración original y registra las huellas actuales, incluyendo la incorporación ACE. Se modifican únicamente cuatro archivos de portal y se añade el panel ACE; los ocho paneles previos conservan sus huellas.
- `VERIFICACION.json` registra los controles realizados sobre el paquete.
- `ASSETS.md` documenta los logos y la tipografía GobCL.
- No se incluyen credenciales, el historial Git ni la configuración de alojamiento de Sites.


## Categorías de desempeño ACE 2026

La fuente es `Categorizacion_ACE_con_nombres(1).xlsx`, aportada por el usuario, hojas `CD Bás` y `CD Med`. El archivo de origen permanece sin modificaciones; su SHA-256 es `0c6220d812d2a0b184b3b42c4c3087635f5c59a6f995e9a138e51bd920fc70d7`.

La base contiene 755 RBD únicos y 928 registros RBD–nivel: 755 de Básica y 173 de Media. Los 173 RBD de Media también figuran en Básica. Las categorías originales se conservan: 1 = Alto, 2 = Medio, 3 = Medio Bajo, 4 = Insuficiente; el valor vacío se etiqueta «Sin categoría», con código original vacío al exportar. Hay 438 registros con categoría y 490 sin ella. Los conteos y porcentajes iniciales concuerdan con el resumen almacenado en el Excel.

Filtros: DEPROV, comuna, dependencia, nivel y categoría; búsqueda por RBD o nombre. La ficha por RBD consulta la base completa de forma independiente. Los porcentajes incluyen registros sin categoría y diferencian los denominadores de cada nivel. AGNO_INICIAL 2025 no se utiliza como serie histórica. No se añaden cursos ni entidades sostenedoras individuales porque no existen en la fuente. La DEPROV almacenada en la columna K se contrastó con la tabla de comunas de la misma planilla; Hualaihué corresponde a Llanquihue.

El nuevo HTML incluye datos, tipografía GobCL y ambos logos; funciona individualmente y permite descargar CSV de la selección, tabla territorial, ficha o base completa. El libro XLSX original no se publica como archivo adicional.

## Documentación oficial

- [Publicación automática de sitios web](https://docs.github.com/es/get-started/start-your-journey/deploying-your-website-automatically).
- [Flujos de trabajo de GitHub Pages](https://docs.github.com/es/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages).
- [Publicación privada en GitHub Pages](https://docs.github.com/en/enterprise-cloud@latest/pages/getting-started-with-github-pages/about-privately-published-github-pages-sites).
