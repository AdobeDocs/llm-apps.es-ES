---
title: Crear una acción desde cero
description: Defina una acción en aplicaciones LLM de Adobe y, a continuación, cree su controlador y el widget EDS con un asistente de codificación de IA o a mano, pruébelo e impleméntelo.
source-git-commit: 7f5f2947430cd0ae50fe18d827b1fbd7a0efaa84
workflow-type: tm+mt
source-wordcount: '2453'
ht-degree: 0%
---

# Crear una acción desde cero {#create-action-from-scratch}

>[!IMPORTANT]
>
>LLM Apps está disponible para todos los clientes de AEM Sites Cloud Service para desarrollar y administrar sus propias aplicaciones. Una vez que comience la medición, cada invocación de la aplicación se contará en las solicitudes de contenido de AEM Sites del cliente. Adobe anunciará la tasa de medición y la fecha de inicio antes de que la medición entre en vigor.

>[!NOTE]
>
>Esta guía supone una familiaridad básica con Adobe Edge Delivery Services (EDS). Si es nuevo en EDS, lea primero el [tutorial para desarrolladores de EDS](https://www.aem.live/developer/tutorial) y [Exploración de bloques](https://www.aem.live/docs/exploring-blocks) para conocer los aspectos básicos — bloques, la función `decorate` y la estructura del proyecto EDS — antes de conectar un widget.

Añada una capacidad que la plataforma no haya creado. Defina la acción en [!DNL LLM Apps], luego genere su controlador y, si la acción muestra un resultado visual, su widget.

**En esta guía:** Aprenda a crear una nueva acción con un asistente de codificación de IA, que escribe y comprueba el controlador y el widget por usted. Las secciones posteriores explican cada parte en detalle, para revisarla o para crear la acción a mano.

Para tu primera aplicación, comienza con [Crear tu aplicación](/help/guides/create-app.md) y luego [Crear acciones](/help/guides/creating-actions.md). La guía Crear acciones explica la generación automática a partir de un sitio web y la creación manual.

## Antes de empezar

Necesita:

- Una aplicación LLM.
- Acceso al controlador de la aplicación y a los repositorios EDS. Para una aplicación de Playground, [invítate como colaborador](/help/guides/create-app.md#playground-repository-access).
- Para una aplicación con sus propios repositorios, [permiso para cambiar la aplicación](/help/guides/permissions.md#own-repositories). Si la aplicación muestra **[!UICONTROL Solo lectura]**, consulte [Aplicaciones de solo lectura](/help/guides/permissions.md#read-only).

## Cómo encaja una acción

Una acción consta de hasta cuatro partes, cada una en un lugar diferente:

| Parte | Donde vive | Qué hace |
|---|---|---|
| Metadatos de acción | IU [!DNL LLM Apps] | Nombre, identificador de código, descripción, parámetros de entrada y configuración del widget. La plataforma LLM utiliza la descripción para decidir cuándo llamar a la acción. |
| Controlador | Repositorio del controlador, `actions/<code-identifier>/index.js` | Se ejecuta cuando la plataforma LLM llama a la acción. Devuelve el texto de `content` y los datos del widget de `structuredContent`. |
| Bloque de widget | Repositorio EDS, `blocks/<code-identifier>/` | Procesa `structuredContent` del controlador dentro de la plataforma LLM. |
| Página de widget | Su contenido de EDS, publicado | Una página que contiene el bloque. Su URL es la **[!UICONTROL URL del widget]** de la acción. |

Cuando el mensaje de un usuario coincide con la acción, la plataforma LLM llama al controlador. A continuación, carga la página del widget y pasa el resultado del controlador al bloque. Una acción de solo texto solo necesita los metadatos y el controlador.

## Cree la acción con un asistente de codificación de IA {#build-with-ai}

Cada repositorio de controladores incluye una aptitud de agente, `llm-apps-action-author`, en `.claude/skills/`. Una aptitud de agente es un conjunto de instrucciones y scripts que un asistente de codificación de IA carga para una tarea coincidente. Dados el identificador de código de la acción y los parámetros de entrada, la aptitud dirige al asistente a:

- Escriba el controlador, sus pruebas y una entrada de ejemplo.
- Escriba el bloque de widgets de EDS para que lea exactamente los datos que devuelve el controlador.
- Ejecute las comprobaciones: pruebas, pelusa y una comprobación de contrato entre el controlador y el bloque.
- Indique los pasos restantes de [!DNL LLM Apps] y el contenido de EDS, con las direcciones URL rellenadas.

Para generar una acción con un asistente:

1. Cree la acción en [!DNL LLM Apps] como se describe en [Crear los metadatos de la acción](#create-the-action-metadata). Observe su **[!UICONTROL identificador de código]** y parámetros de entrada. Si no está seguro de cómo describir la acción, pida ayuda al asistente con la descripción antes de guardar.
1. Clone el repositorio controlador y el repositorio EDS en la misma carpeta principal:

   ```text
   my-app/        ← handler repository
   my-app-eds/    ← EDS repository
   ```

   La aptitud encuentra un repositorio EDS denominado como el repositorio controlador con un sufijo `-eds`. De lo contrario, incluya la ruta del repositorio EDS en la solicitud.

1. Abra el repositorio del controlador en el asistente de codificación de IA. Si el asistente no carga habilidades de `.claude/skills/` automáticamente, inicie el mensaje con &quot;Leer `.claude/skills/llm-apps-action-author/SKILL.md` y sígalo&quot;.
1. Introduzca una solicitud que indique el nombre del identificador de código, los parámetros de entrada, si la acción tiene un widget y qué debe hacer. Consulte los ejemplos siguientes.
1. Revise los cambios y el resumen. A continuación, complete los pasos que enumera el asistente: insertar ambos repositorios, [publicar la página del widget](#publish-the-widget-page), establecer las direcciones URL del widget e [implementar y probar](#deploy-and-test).

### Ejemplos de peticiones

Acción con un widget que llama a una API:

```text
I created the action search-products in LLM Apps. Its parameters are category
(string, optional) and query (string, optional). Implement the handler: call the
product API whose origin is in the PRODUCT_API_ORIGIN app variable and return the
matching products. Create its EDS widget block in ../my-app-eds that shows the
products as cards.
```

Acción de marcador de posición, para probar primero el flujo de extremo a extremo:

```text
I created the action savings-calculator with no parameters. Write a placeholder
handler and a static EDS widget block for it.
```

Acción de solo texto:

```text
Implement the text-only action order-status. It takes order_id (string, required)
and returns the order status as text. It has no widget.
```

Acción que aún no existe:

```text
I want an action that compares two products side by side. Walk me through creating
it in LLM Apps, help me write its description, then implement it.
```

Cambiar a una acción existente:

```text
I added the parameter max_results (integer, optional) to search-products in
LLM Apps. Update the handler, tests, and widget block.
```

>[!IMPORTANT]
>
>Revise el código generado antes de combinarlo, como haría para revisar cualquier contribución. El asistente crea un punto de partida funcional y probado; el comportamiento de producción, como la gestión de errores para la API y el diseño final del widget, es su responsabilidad.

El resto de esta guía explica cada paso en detalle. Utilícelo para revisar el trabajo del ayudante o para crear la acción a mano.

## Planificar la acción

Diseñe cada acción en torno a una tarea de usuario clara. Antes de abrir la interfaz de usuario de, defina:

- **Intención**: lo que el usuario intenta lograr.
- **Descripción** — cuándo seleccionar la acción.
- **Entradas**: la información mínima requerida del usuario.
- **Resultado**: el texto y los datos estructurados devueltos por el controlador.
- **Comportamiento**: si la acción lee datos, cambia datos o llama a sistemas externos.
- **Widget**: indica si el resultado necesita una interfaz visual.

Por ejemplo, use este plan para una acción de **Buscar productos**:

```text
Intent: Find products matching a category or search phrase
Inputs:
  category: optional string
  query: optional string
Result:
  content: text summary
  structuredContent: products and total count
Behavior: read-only, idempotent, open-world
Widget: product cards
```

Mantenga las tareas relacionadas pero diferentes separadas. Utilice acciones independientes para la búsqueda de productos y la compra de productos porque las tareas tienen diferentes entradas, riesgos y requisitos de confirmación.

## Creación de metadatos de acción {#create-the-action-metadata}

Abra la aplicación, seleccione **[!UICONTROL Acciones]** y luego seleccione **[!UICONTROL Crear acción]**.

El cuadro de diálogo **[!UICONTROL Crear nueva acción]** tiene cuatro fichas: **[!UICONTROL Detalles de la acción]**, **[!UICONTROL Detalles del widget LLM]**, **[!UICONTROL Información de la aplicación]** y **[!UICONTROL Extensiones ChatGPT]**. El cuadro de diálogo se abre en **[!UICONTROL Detalles de la acción]**. El editor de acciones guardadas utiliza las mismas pestañas.

La configuración opcional de **[!UICONTROL Extensiones ChatGPT]** permite a las personas abrir la aplicación directamente, usar un visor de archivos personalizado o buscar recursos en el compositor en clientes compatibles. Configure estos después de que la acción correspondiente y el comportamiento del widget estén listos. Consulte [Configurar extensiones de ChatGPT](/help/guides/chatgpt-extensions.md).

### Introduzca la información de acción y los parámetros de entrada

![Crear nueva acción — Detalles de la acción con el nombre de la acción, identificador de código, descripción y dos parámetros de entrada](/help/assets/guide-create-action/action-basic-info.png)

En **[!UICONTROL Información de la acción]**, escriba:

- **[!UICONTROL Nombre de acción]**: un nombre corto de tarea, como *Buscar productos*.
- **[!UICONTROL Descripción]** — explica cuándo usar la acción y qué devuelve.

El cuadro de diálogo deriva un **[!UICONTROL identificador de código]** del nombre, como `search-products`. El identificador se fija después de la creación y debe ser único dentro de la aplicación. Utilice el identificador exacto de la carpeta de controladores.

Una descripción útil es específica:

```text
Search the product catalog by category or keyword. Returns matching
products with their names, prices, categories, and image URLs.
```

Evite descripciones vagas como *Obtiene información del producto*. La plataforma LLM utiliza la descripción para elegir entre acciones.

En **[!UICONTROL Parámetros de entrada]**, seleccione **[!UICONTROL Agregar parámetro]** una vez por cada valor que acepte el controlador. Para cada parámetro, introduzca:

- **[!UICONTROL Nombre del parámetro]**: la clave que recibe el controlador.
- **[!UICONTROL Tipo]** — Cadena, Número, Entero, Booleano, Objeto o Archivo.
- **[!UICONTROL Requerido]**: si la acción requiere el valor.
- **[!UICONTROL Descripción]**: cómo extraer el valor.

Para **Buscar productos**:

```text
category
  Type: String
  Required: No
  Description: Product category used to narrow the catalog.

query
  Type: String
  Required: No
  Description: Product name or search phrase.
```

Utilice nombres de parámetros estables. Para cambiar un nombre también es necesario cambiar el controlador y sus pruebas.

### Configuración de LLM

Expandir **[!UICONTROL configuración de LLM]**. La sección está contraída de forma predeterminada.

![Crear nueva acción: configuración de LLM con anotaciones, textos de estado de metadatos OpenAI y visibilidad](/help/assets/guide-create-action/action-llm-settings.png)

En **[!UICONTROL Anotaciones]**, seleccione solo las sugerencias que sean verdaderas para la acción:

- **[!UICONTROL Sugerencia destructiva]**: la acción puede eliminar o cambiar datos de forma permanente.
- **[!UICONTROL Idempotente (los mismos argumentos = sin efecto adicional)]** — repetir la misma solicitud tiene el mismo efecto.
- **[!UICONTROL Open world hint]**: la acción se comunica con sistemas externos.
- **[!UICONTROL Sugerencia de solo lectura]**: la acción no cambia los datos.

Por ejemplo, la búsqueda de productos suele ser de solo lectura, idempotente y de mundo abierto.

En **[!UICONTROL Metadatos de OpenAI]**, escriba los mensajes cortos que se mostrarán mientras se ejecuta la acción y, una vez completada, con un máximo de 64 caracteres cada uno:

```text
Invoking status text: Searching products...
Invoked status text: Products found
```

En **[!UICONTROL Visibilidad]**:

- **[!UICONTROL Exponer al modelo de IA]** permite que el modelo seleccione la acción.
- **[!UICONTROL Mostrar como widget en la superficie de la aplicación]** muestra el widget configurado.

La visibilidad no elige el tipo de widget. Para una acción de solo texto, selecciona **[!UICONTROL Sin IU interactiva]** en **[!UICONTROL Detalles del widget LLM]** > **[!UICONTROL Tipo de widget]**.

### Configurar perspectivas de aplicación {#configure-analytics}

Abra **[!UICONTROL Información de la aplicación]**. **[!UICONTROL Recopilar intención del usuario]** está seleccionado de forma predeterminada: la plataforma LLM crea un breve resumen anónimo de lo que el usuario intentaba lograr cuando se ejecutó la acción.

Si configura su propio [!DNL Adobe Analytics] o [!DNL Customer Journey Analytics], la intención del usuario también se enviará allí. Ver [Configurar Adobe Analytics y Customer Journey Analytics](/help/guides/analytics-setup.md).

Revise las instrucciones que aparecen debajo de la casilla de verificación y que guían el resumen. Limitarlos a intenciones no confidenciales y anónimas y describir la recopilación de datos en la política de privacidad. Las instrucciones aceptan hasta 2000 caracteres. Borrar **[!UICONTROL Recopilar la intención del usuario]** para no recopilar ningún resumen.

![Crear nueva acción — Información de la aplicación con Recopilar la intención del usuario y las instrucciones predeterminadas](/help/assets/guide-create-action/action-analytics-user-intent.png)

Para ver las definiciones de campo completas, consulte [Campos de acción y widget](/help/reference/reference-docs.md).

## Configuración del widget

Abrir **[!UICONTROL detalles del widget LLM]**. Para una acción de solo texto, selecciona **[!UICONTROL Sin interfaz de usuario interactiva]** en **[!UICONTROL Tipo de widget]** y omite la configuración del widget restante.

![Crear nueva acción: detalles del widget LLM con el bloque de Edge Delivery Services seleccionado y las URL de plantillas de ejemplo](/help/assets/guide-create-action/widget-metadata.png)

En **[!UICONTROL Información de widget]**, configure:

- **[!UICONTROL Tipo de widget]**: seleccione **[!UICONTROL Bloque de Edge Delivery Services]** para un widget interactivo.
- **[!UICONTROL Dominio de widget]**: el origen de la zona protegida del widget. La interfaz de usuario la identifica como necesaria para el envío de aplicaciones y única por aplicación; no es lo mismo que la URL de la página EDS.
- **[!UICONTROL Descripción del widget]**: lo que dice el modelo después de que se procese el widget, hasta 512 caracteres.

La descripción del widget difiere de la descripción de la acción:

- **Descripción de la acción** ayuda al modelo a decidir cuándo invocar la acción.
- **La descripción del widget** se asigna a `_meta["openai/widgetDescription"]` y resume lo que muestra el componente procesado, lo que reduce la narración repetida.

[!DNL LLM Apps] aplica la descripción del widget como metadatos de componente. No devuelva la descripción desde el controlador.

Expanda **[!UICONTROL URL de plantilla]** e introduzca:

- **[!UICONTROL URL de script]**: el punto de entrada del widget EDS.
- **[!UICONTROL URL del widget]**: la página EDS publicada para esta acción.

Las direcciones URL habituales son:

```text
Script URL:
https://main--<repo>--<owner>.aem.live/scripts/aem-embed.js

Widget URL:
https://main--<repo>--<owner>.aem.live/<widget-page>
```

En **[!UICONTROL Configuración de CSP]**, agregue solo los orígenes que necesita el widget para los recursos y las solicitudes de red. Es posible que un widget que carga recursos externos no se represente si su CSP está incompleto.

![Crear nueva acción: configuración de CSP con listas de recursos, conexiones, tramas, redirecciones y dominios URI base](/help/assets/guide-create-action/widget-csp.png)

Si la página del widget aún no existe, deje vacías las direcciones URL de la plantilla por ahora. Complételas después de [publicar la página del widget](#publish-the-widget-page).

## Guardar la acción

Select **[!UICONTROL Crear nueva acción]**. La acción aparece en la página Acciones con el distintivo **No implementado**.

Al guardar, se crean los metadatos, pero la acción sigue necesitando un controlador.

Cuando vuelve a abrir la acción guardada, el editor muestra las mismas pestañas. Para guardar las ediciones posteriores, seleccione **[!UICONTROL Guardar cambios]**.

## Implementar el controlador

Clone el repositorio de controladores vinculado e instale sus dependencias:

```bash
npm install
```

Crear:

```text
actions/
└── search-products/
    └── index.js
```

El nombre de la carpeta debe coincidir con el identificador de código de la acción que se muestra en el editor de acciones.

Para obtener el contrato de resultados completo y la relación controlador-widget, consulte [Personalizar un controlador generado](/help/guides/customize-handler.md).

### Contrato de controlador

Exporte una función asíncrona:

```javascript
module.exports = async (args) => {
  return {
    content: [
      { type: 'text', text: 'Response for the LLM platform.' }
    ],
    structuredContent: {
      // Data for the widget.
    }
  };
};
```

El controlador recibe los parámetros definidos en la interfaz de usuario.

### Devolver `content`

La plataforma LLM lee `content` como texto de reserva:

```javascript
content: [
  { type: 'text', text: 'Found 3 matching products.' }
]
```

Siempre devuelve `content` útil, incluso cuando la acción tiene un widget.

### Devolver `structuredContent`

El widget consume `structuredContent` como objeto sin formato:

```javascript
structuredContent: {
  products: [
    { id: 'P-100', name: 'Product A', price: '$20' }
  ],
  total: 1
}
```

La forma debe coincidir con lo que lee el bloque EDS de `bridge.toolResult`.

### Conexión de una API

Mantenga las llamadas de API en el controlador del lado del servidor. Este ejemplo llama a una API de producto pública. Configure el origen HTTPS de la API en una [variable de aplicación](/help/guides/app-variables.md) llamada `PRODUCT_API_ORIGIN`. El ejemplo acepta los parámetros `query` y `category` definidos anteriormente, requiere al menos un parámetro y no requiere credenciales.

```javascript
const { getVariable } = require('@adobe/llm-apps-runtime');

module.exports = async ({ query = '', category = '' } = {}, extra) => {
  const normalizedQuery = typeof query === 'string' ? query.trim() : '';
  const normalizedCategory = typeof category === 'string' ? category.trim() : '';
  if (typeof query !== 'string' || typeof category !== 'string'
      || (!normalizedQuery && !normalizedCategory)
      || normalizedQuery.length > 200 || normalizedCategory.length > 100) {
    return {
      isError: true,
      content: [{ type: 'text', text: 'Enter a valid product search.' }],
      structuredContent: { products: [], total: 0 }
    };
  }

  const apiOrigin = getVariable(extra, 'PRODUCT_API_ORIGIN');
  if (!apiOrigin) {
    throw new Error('Product API configuration is unavailable.');
  }

  const origin = new URL(apiOrigin);
  if (origin.protocol !== 'https:') {
    throw new Error('Product API configuration must use HTTPS.');
  }

  const url = new URL('/v1/products', origin);
  if (normalizedQuery) {
    url.searchParams.set('query', normalizedQuery);
  }
  if (normalizedCategory) {
    url.searchParams.set('category', normalizedCategory);
  }

  const response = await fetch(url, {
    signal: AbortSignal.timeout(8000)
  });

  if (!response.ok) {
    throw new Error('Product service request failed.');
  }

  const payload = await response.json();
  if (!payload || !Array.isArray(payload.products)
      || !payload.products.every((product) =>
        product
        && typeof product.id === 'string'
        && typeof product.name === 'string'
        && typeof product.price === 'string')) {
    throw new Error('Product service returned an unexpected response.');
  }

  const products = payload.products.map((product) => ({
    id: product.id,
    name: product.name,
    price: product.price
  }));

  return {
    content: [
      { type: 'text', text: `Found ${products.length} matching products.` }
    ],
    structuredContent: {
      products,
      total: products.length
    }
  };
};
```

No coloque credenciales de API en el código fuente, metadatos de acción, JavaScript de widget, registros o errores de cara al usuario. Actualmente, la interfaz de usuario **[!UICONTROL Variables y secretos]** solo admite variables no confidenciales, no secretos. No almacene un token de API en una variable. Si la API ascendente requiere credenciales, organice un mecanismo de credenciales del lado del servidor aprobado antes de conectarlo.

Para el código de producción, valide la respuesta ascendente completa antes de asignar los campos aprobados a `structuredContent`.

## Agregar pruebas de controlador

Cree la prueba coincidente:

```text
test/
└── actions/
    └── search-products.test.js
```

Probar al menos:

- Entrada válida.
- Falta entrada o no es válida.
- Resultados vacíos.
- Tiempo de espera o error de API.
- Datos de API mal formados.
- La forma `structuredContent` que esperaba el widget.

Ejecutar:

```bash
npm test
```

Para obtener información sobre el diseño del proyecto y las pruebas de MCP local, vea [Desarrollo y prueba de controladores locales](/help/reference/development.md).

## Prueba de la acción localmente

Ejecutar:

```bash
npm run dev:local
```

Sin un `actions.json` local, el servidor detecta el controlador con metadatos mínimos y sin validación de esquema de entrada.

Use el Inspector MCP o `curl` para:

1. Enumerar las acciones registradas.
2. Llame a la nueva acción con argumentos representativos.
3. Verificar `content` y `structuredContent`.
4. Prueba de solicitudes no válidas y vacías.

## Crear el bloque de widgets {#build-the-widget-block}

Omita esta sección para una acción de solo texto.

El widget es un bloque de Edge Delivery Services en el repositorio EDS. Asigne un nombre a la carpeta de bloques después del identificador de código de la acción:

```text
blocks/
└── search-products/
    ├── search-products.js
    └── search-products.css
```

La página del widget carga el bloque con este nombre, por lo que los nombres deben coincidir exactamente.

El bloque exporta la función EDS `decorate` estándar. En la plataforma LLM, el script de widget `aem-embed.js` pasa un puente como segundo argumento y el bloque lee el resultado del controlador de `bridge.toolResult`:

```javascript
// Sample data with the same shape as the handler's structuredContent.
const PREVIEW_RESULT = {
  products: [{ id: 'P-100', name: 'Product A', price: '$20' }],
  total: 1
};

function render(block, data, isError) {
  const products = Array.isArray(data?.products) ? data.products : [];
  if (isError || products.length === 0) {
    const message = document.createElement('p');
    message.textContent = isError ? 'Product search is unavailable.' : 'No matching products were found.';
    block.replaceChildren(message);
    return;
  }
  const list = document.createElement('ul');
  products.forEach((product) => {
    const item = document.createElement('li');
    item.textContent = `${product.name} – ${product.price}`;
    list.append(item);
  });
  block.replaceChildren(list);
}

export default async function decorate(block, bridge) {
  const live = bridge?.isConnected && bridge.hostContext?.preview !== true;
  if (!live) {
    render(block, PREVIEW_RESULT, false);
    return;
  }
  const result = await bridge.toolResult;
  render(block, result?.structuredContent, result?.isError);
  bridge.autoResize(block);
}
```

Siga estas reglas:

- Lea los mismos nombres de propiedad que devuelve el controlador en `structuredContent`. Aquí el controlador devuelve `products` y `total`.
- Mantenga `PREVIEW_RESULT` en la misma forma que el resultado real del controlador. La vista previa lo muestra cuando no hay ninguna plataforma LLM conectada.
- Compruebe `bridge?.isConnected` antes de usar el puente. Una vista de página EDS directa no tiene ningún puente conectado y `toolResult` nunca se resuelve sin uno.
- Mostrar estados vacíos y de error, no un widget en blanco.
- Procese valores externos con API DOM seguras como `textContent`. No concatene datos externos en HTML.
- Asigne el ámbito CSS del bloque a la clase de bloque, por ejemplo `.search-products`.

Para obtener una vista previa del bloque con sus datos de ejemplo, inicie el servidor EDS local en el repositorio EDS:

```bash
npx -y @adobe/aem-cli up
```

Luego abra `http://localhost:3000/tools/widget-preview.html?block=search-products`. Los proyectos EDS generados incluyen esta página de vista previa, que no necesita una página de contenido.

Para obtener la API de puente completa, como estilos de host, mensajes de seguimiento y llamar a otra acción, consulte [Personalizar un widget generado](/help/guides/widgets.md).

## Publicar la página del widget {#publish-the-widget-page}

Omita esta sección para una acción de solo texto.

1. Confirme y envíe el bloque al repositorio EDS. Al combinar con la rama `main`, se publica el código de bloque.
1. En la fuente de contenido EDS, cree una página para el widget. Las acciones generadas utilizan la ruta de acceso `/eds-widgets/<code-identifier>-demo`, por ejemplo `/eds-widgets/search-products-demo`.
1. Añada una tabla a la página. Su celda de encabezado única es el nombre del bloque, que es el identificador de código:

   | search-products |
   |---|
   |   |

1. Previsualizar y publicar la página.
1. Compruebe que anexar `.plain.html` a la dirección URL de la página devuelve la página y que contiene el bloque `search-products`.

A continuación, abra la acción en [!DNL LLM Apps] y seleccione **[!UICONTROL Detalles del widget LLM]**. En **[!UICONTROL URL de plantilla]**, escriba:

```text
Script URL:
https://main--<repo>--<owner>.aem.page/scripts/aem-embed.js

Widget URL:
https://main--<repo>--<owner>.aem.page/eds-widgets/search-products-demo
```

Utilice el origen donde su sitio EDS sirve a la página. El nombre del sitio de EDS puede diferir del repositorio de GitHub y de los nombres de los propietarios. Agregue ese origen a los dominios de conexión y de recursos de **[!UICONTROL CSP Configuration]**, además de cualquier otro origen desde el que se cargue el widget. Select **[!UICONTROL Guardar cambios]**.

La configuración del widget guardado se aplicará en la siguiente implementación.

## Implementación y prueba {#deploy-and-test}

1. Confirme e inserte los cambios del controlador. Para una acción de widget, confirme que el bloque se combina y que la página del widget se publica.
2. [Implementar la aplicación](/help/guides/deploy-your-app.md) en Fase.
3. Pruebe la aplicación en [ChatGPT](/help/guides/test-in-chatgpt.md) o [Claude](/help/guides/test-in-claude.md).
4. Compruebe la selección de acciones con indicadores que coincidan con la acción y con indicadores no relacionados que no la llamen.
5. Una vez que Fase se haya realizado correctamente, implemente en Producción.

Si los metadatos existen sin un controlador coincidente, la implementación registra la acción con un código auxiliar predeterminado. Agregue el controlador antes de poner la acción a disposición de los usuarios.
