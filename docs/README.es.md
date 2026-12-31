# RSSrd Parser Studio

[English](../README.md) · [العربية](README.ar.md) · [Deutsch](README.de.md) · **Español** · [فارسی](README.fa.md) · [Français](README.fr.md) · [עברית](README.he.md) · [हिन्दी](README.hi.md) · [Bahasa Indonesia](README.id.md) · [Italiano](README.it.md) · [日本語](README.ja.md)  
[한국어](README.ko.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [ไทย](README.th.md) · [Türkçe](README.tr.md) · [Українська](README.uk.md) · [Tiếng Việt](README.vi.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

![Icono de RSSrd Parser Studio](../icons/icon-128.png)

**Editor visual de plantillas de extracción de artículos para [RSSrd](https://github.com/ipbatman/RSSrd).**

Parser Studio ayuda a configurar el procesamiento de páginas web de recursos concretos sin examinar manualmente el HTML. El usuario selecciona el contenedor del artículo, marca los bloques innecesarios, comprueba el resultado y exporta las reglas a JSON. RSSrd utiliza esta plantilla al cargar el texto completo de los artículos del sitio correspondiente.

La extensión funciona en Google Chrome y Microsoft Edge sobre la base de Manifest V3. No requiere un servidor independiente.

## Funciones

- Selección visual del cuerpo del artículo y de los elementos que se deben excluir.
- Navegación entre elementos HTML padre e hijo.
- Generación automática de selectores CSS teniendo en cuenta el contexto de los elementos padre.
- Edición manual de selectores.
- Diagnóstico del número de coincidencias y vista previa del contenido de los contenedores encontrados.
- Ajuste de selectores demasiado amplios.
- Detección de conflictos entre los contenedores seleccionados y los elementos antecesores excluidos.
- Vista previa del texto según el DOM actual y, por separado, según el HTML de origen.
- Guardado local de borradores para cada dominio.
- Importación y exportación de plantillas en formato JSON v1.

## Instalación

**Versión actual: 0.2.0.**

1. Descomprima el archivo `RSSrd-Parser-Studio-v0.2.0.zip` en una carpeta aparte. El archivo contiene solo la extensión del navegador, sin la aplicación RSSrd para Android.
2. Abra la página de gestión de extensiones:
   - Chrome: `chrome://extensions`;
   - Edge: `edge://extensions`.
3. Active el **Modo de desarrollador**.
4. Haga clic en **Cargar descomprimida**.
5. Seleccione la carpeta `parser-studio` que contiene el archivo `manifest.json`.
6. Si es necesario, fije el icono de RSSrd Parser Studio en la barra del navegador.

Para actualizar, sustituya los archivos de la extensión instalada por la nueva versión, pulse el botón de recarga de la extensión y actualice la página web abierta.

Todavía no hay una publicación en la tienda oficial de extensiones.

## Creación de una plantilla

### 1. Abra un artículo

Vaya a la página de publicación del recurso deseado y pulse el icono de Parser Studio. El editor aparecerá sobre la página abierta. Al pulsar de nuevo el icono o el botón de cierre se desactiva el editor.

### 2. Configure el ámbito de aplicación

Indique el nombre de la plantilla, los dominios y el patrón de ruta URL.

| Campo | Ejemplo | Finalidad |
| --- | --- | --- |
| Nombre | Smart-Lab | Nombre de la plantilla |
| Dominios | `smart-lab.ru` | Nombres de host exactos |
| Patrón de dirección | `/blog/news/*` | Sección del sitio a la que se aplica la regla |

El patrón `/*` abarca todas las rutas del sitio. Si el recurso utiliza diseños diferentes para noticias y reseñas, cree archivos de plantilla separados para esas secciones.

### 3. Seleccione el cuerpo del artículo

1. Pulse **+ Cuerpo del artículo**.
2. Sitúe el cursor sobre el texto principal y haga clic en el elemento deseado.
3. Si es necesario, utilice los botones **↑ Padre** y **↓ Hijo** para precisar los límites del bloque.
4. Pulse **Añadir**.

La extensión generará un selector CSS y lo introducirá en el campo «Cuerpo del artículo». Puede seleccionar varios contenedores; las coincidencias anidadas no deben duplicar el texto.

### 4. Excluya los bloques innecesarios

Pulse **− Exclusión**, seleccione un bloque publicitario, recomendaciones, un formulario de inicio de sesión u otro elemento innecesario y pulse **Añadir**.

Repita la acción para los demás bloques. También puede introducir selectores CSS manualmente, uno por línea.

| Selector | Qué selecciona |
| --- | --- |
| `.advertisement` | Elementos con la clase advertisement |
| `#login-form` | Elemento con el identificador login-form |
| `form[action="/login/"]` | Formularios con el atributo action especificado |
| `div.topic > div.content` | Contenedor content directamente dentro de topic |

Las exclusiones se aplican dentro del contenido seleccionado. Si el elemento excluido es antecesor del contenedor seleccionado, el editor sugerirá precisar la selección para garantizar la compatibilidad con RSSrd.

### 5. Compruebe los selectores

En la sección **Comprobación de selectores**, el editor muestra:

- el número de coincidencias de cada selector;
- los contenedores encontrados y fragmentos de su texto;
- los contenedores incluidos y excluidos;
- las exclusiones que se superponen con el cuerpo del artículo;
- los conflictos de compatibilidad.

Si un selector encuentra varios bloques, utilice el botón **Conservar solo este bloque** junto al contenedor deseado. El editor intentará encontrar un selector más preciso.

Si hay un conflicto por exclusión de un antecesor, precise el selector del cuerpo del artículo o pulse **Excluir el contenedor directamente**. La exportación se bloquea mientras haya un conflicto sin resolver.

### 6. Compruebe el resultado

Pulse **Vista previa** para ver el texto extraído del DOM actual de la página.

Después pulse **HTML de origen**. La extensión intentará volver a cargar la página sin transmitir credenciales y comprobar los selectores con el HTML obtenido sin ejecutar JavaScript.

Esto es especialmente importante para los sitios con diseño dinámico: algunos elementos existen en el navegador, pero están ausentes del HTML que recibe RSSrd.

Compruebe la plantilla en varias publicaciones del recurso. El borrador se guarda localmente para el dominio actual.

### 7. Exporte JSON

Pulse **Exportar JSON**. El navegador descargará un archivo como `smart-lab.ru.rssrd.json`.

El editor bloquea la exportación si detecta un conflicto por exclusión de un antecesor, un resultado vacío en la página actual o ausencia de texto en el HTML de origen ya comprobado. Si hay varios contenedores resultantes, la extensión solicitará confirmación de la exportación.

Para modificar una plantilla creada anteriormente, pulse **Importar JSON** y seleccione un archivo con una regla en formato v1.

## Aplicación de la plantilla en RSSrd

En una versión de RSSrd compatible con plantillas personalizadas:

1. Transfiera el archivo JSON al dispositivo Android.
2. Abra **Ajustes → Plantillas de análisis**.
3. Seleccione **Importar JSON**.
4. Indique el archivo y vuelva a cargar el texto completo del artículo si esta función está disponible en su versión de la aplicación.

RSSrd compara el dominio y la ruta del artículo con las reglas de las plantillas, extrae los contenedores seleccionados y elimina los elementos excluidos. Si no hay una regla adecuada o un resultado utilizable, la aplicación puede recurrir al analizador automático integrado.

> Parser Studio no sustituye a RSSrd ni modifica los propios canales RSS. Para utilizar JSON se necesita una versión de RSSrd compatible con el formato de plantillas v1. La disponibilidad de las funciones de nuevo análisis, copia de seguridad y gestión de plantillas depende de la versión de la aplicación para Android.

## Formato JSON v1

Ejemplo de plantilla para Smart-Lab:

```json
{
  "version": 1,
  "name": "smart-lab.ru",
  "hosts": ["smart-lab.ru"],
  "rules": [
    {
      "path": "/*",
      "body": ["div.topic > div.content"],
      "exclude": [
        "div.lock-card",
        "div.login-popup",
        "#login-form"
      ]
    }
  ]
}
```

| Campo | Tipo | Finalidad |
| --- | --- | --- |
| `version` | Número | Versión del formato, actualmente 1 |
| `name` | Cadena | Nombre de la plantilla |
| `hosts` | Matriz de cadenas | Nombres de host permitidos |
| `rules` | Matriz de objetos | Reglas para las secciones del sitio |
| `rules[].path` | Cadena | Patrón de ruta URL |
| `rules[].body` | Matriz de cadenas | Selectores CSS de contenido |
| `rules[].exclude` | Matriz de cadenas | Selectores CSS de exclusión, puede estar vacía |

Los dominios deben coincidir exactamente. El carácter `*` del patrón de ruta corresponde a cualquier secuencia de caracteres. Los parámetros de consulta y el fragmento de la URL no forman parte del patrón.

En el editor actual se puede importar y exportar una regla cada vez. JSON v1 permite varias reglas, pero el editor no sobrescribe un archivo con varias reglas: rechaza dicha importación sin pérdida de datos.

Ejemplos:

- [Ejemplo general](example.rssrd.json)
- [Plantilla de Smart-Lab](smart-lab.example.rssrd.json)

## Solución de problemas habituales

### En el artículo aparece un formulario de inicio de sesión

En Smart-Lab, el selector general `div.content` coincide tanto con el cuerpo del artículo como con el bloque de inicio de sesión.

Utilice un selector más preciso:

```css
div.topic > div.content
```

En la sección de diagnóstico puede ver ambas coincidencias y conservar el contenedor deseado. La exclusión adicional `#login-form` solo resulta útil cuando el bloque correspondiente realmente se superpone con el cuerpo del artículo seleccionado.

### El texto está en el navegador, pero RSSrd no lo recibe

Compruebe el HTML de origen. Si la publicación se carga mediante JavaScript o requiere autenticación, la estructura del HTML disponible para RSSrd puede diferir del DOM del navegador. La plantilla no ejecuta JavaScript ni proporciona acceso a contenido restringido.

## Verificación en VirusTotal

A fecha de 31 de diciembre de 2026, ninguno de los 65 motores de análisis clasificó el archivo como malicioso (0/65).

- [VirusTotal – 0/65](https://www.virustotal.com/gui/file/066629a9921b7fe8aa4a0765e6bfcee80e0b8d4db6eca94a51f50489ca7a915a?nocache=1)
- ZIP: `RSSrd-Parser-v0.3.0.zip` · 60.407 bytes
- SHA-256: `066629a9921b7fe8aa4a0765e6bfcee80e0b8d4db6eca94a51f50489ca7a915a`