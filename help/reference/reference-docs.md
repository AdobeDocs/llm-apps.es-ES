---
title: Campos de acción y widget
description: Definiciones de los campos de metadatos de acción, parámetros, widgets, CSP y permisos en aplicaciones LLM de Adobe.
source-git-commit: 7f5f2947430cd0ae50fe18d827b1fbd7a0efaa84
workflow-type: tm+mt
source-wordcount: '1207'
ht-degree: 2%
---

# Campos de acción y widget {#action-widget-configuration}

>[!IMPORTANT]
>
>LLM Apps está disponible para todos los clientes de AEM Sites Cloud Service para desarrollar y administrar sus propias aplicaciones. Una vez que comience la medición, cada invocación de la aplicación se contará en las solicitudes de contenido de AEM Sites del cliente. Adobe anunciará la tasa de medición y la fecha de inicio antes de que la medición entre en vigor.

Utilice esta página para buscar campos en el editor de acciones. Para ver los pasos de creación, consulte [Crear una acción desde cero](/help/guides/create-action.md).

## Buscar la configuración

El cuadro de diálogo **[!UICONTROL Crear nueva acción]** y el editor de acciones guardadas usan las mismas cuatro pestañas:

| Pestaña | Configuración |
|---|---|
| **[!UICONTROL Detalles de la acción]** | Nombre de acción, identificador de código, descripción, parámetros de entrada y **[!UICONTROL configuración de LLM]**, incluidas anotaciones, texto de estado de invocación y visibilidad |
| **[!UICONTROL Detalles del widget LLM]** | Tipo de widget, dominio de zona protegida, descripción del widget, URL de plantilla y CSP |
| **[!UICONTROL Datos de la aplicación]** | Recopilación de intenciones del usuario e instrucciones |
| **[!UICONTROL Extensiones de ChatGPT]** | Puntos de entrada de apertura directa, iconos de acción, preferencias de visualización y menciones de composición |

Para guardar las ediciones, seleccione **[!UICONTROL Guardar cambios]**. Las acciones generadas que esperan revisión muestran **[!UICONTROL Marcar como revisadas]**, que también combina las ramas o solicitudes de extracción generadas.

## Parámetros de acción

Los parámetros de entrada son los valores que la plataforma LLM envía al controlador de acciones. El modelo extrae los valores del mensaje del usuario y los asigna a los parámetros configurados.

| Propiedad | Descripción |
|----------|-------------|
| **Nombre** | El identificador del parámetro (por ejemplo, `category`, `query`) |
| **Tipo** | `String`, `Number`, `Integer`, `Boolean`, `Object` o `File` para parámetros de archivo cargado |
| **Descripción** | Una explicación legible en lenguaje natural: la plataforma LLM utiliza la explicación para extraer el valor correcto |
| **Requerido** | Si se selecciona, el modelo debe proporcionar este parámetro antes de invocar la acción |

### Parámetros de archivo

Los parámetros de archivo son parámetros de entrada con el tipo `File`. Cuando un usuario carga un archivo, el host proporciona un objeto de archivo para esos argumentos, que suelen incluir `download_url` y `file_id`.

Los parámetros de archivo cargado son diferentes de [puntos de entrada de archivo](/help/guides/chatgpt-extensions.md#file-entrypoint). Un punto de entrada de archivo usa un parámetro de objeto denominado `file`, que contiene los `name` y `resourceUri` del archivo abierto.

## Campos de metadatos

### Información básica

| Campo | Requerido | Descripción |
|-------|----------|-------------|
| **Nombre de la acción** | Sí | Nombre para mostrar de la acción (por ejemplo, *Buscar productos*) |
| **Descripción** | Sí | Explicación de lo que hace la acción: la plataforma LLM utiliza la explicación para decidir cuándo invocar la acción |

El cuadro de diálogo de creación muestra una vista previa de un **identificador de código** inmutable derivado del nombre de la acción. Es único dentro de la aplicación y contiene hasta 63 caracteres, empezando por una letra minúscula y usando letras minúsculas, dígitos, guiones o guiones bajos. Asigna la acción a `actions/<code-identifier>/index.js` en el repositorio del controlador.

### Anotaciones

Sugerencias opcionales que describen el comportamiento de la acción:

| Anotación | Descripción |
|------------|-------------|
| **Sugerencia destructiva** | La acción puede eliminar o sobrescribir datos |
| **Idempotente (los mismos argumentos = sin efecto adicional)** | Repetir la misma solicitud no tiene ningún efecto adicional en el entorno; las solicitudes repetidas no necesariamente devuelven datos idénticos |
| **Sugerencia para abrir el mundo** | La acción interactúa con sistemas externos |
| **Sugerencia de solo lectura** | La acción solo lee datos, nunca escribe |

### Metadatos de OpenAI

| Campo | Longitud máxima | Descripción |
|-------|------------|-------------|
| **Invocando texto de estado** | 64 caracteres | Mensaje mostrado en la plataforma LLM mientras se ejecuta la acción (por ejemplo, *Cargando productos...*) |
| **Texto de estado invocado** | 64 caracteres | Mensaje mostrado tras completarse la acción (por ejemplo, *Productos cargados...*) |

### Visibilidad

Para activar o desactivar una acción, usa su conmutador **[!UICONTROL Visibilidad]** en la página de la aplicación. El conmutador controla si la siguiente implementación incluye la acción. El editor de acciones no tiene un interruptor de activación/desactivación independiente.

El siguiente modelo de control de configuración del editor de acciones y la exposición del widget, no el estado de activación/desactivación en el nivel de aplicación:

| Conmutar | Descripción |
|--------|-------------|
| **Exponer a modelo de IA** | El modelo de IA puede invocar la acción durante las conversaciones |
| **Mostrar como widget en la superficie de la aplicación** | La acción procesa un widget visual en la aplicación |

La configuración de exposición del modelo y el widget no reemplaza la selección de un tipo de widget.

### Análisis

| Campo | Descripción |
|-------|-------------|
| **Recopilar intención del usuario** | Habilitado de forma predeterminada. Solicita un resumen anónimo del objetivo que provocó la acción de Analytics |
| **Descripción de intención de usuario** | Instrucciones utilizadas para solicitar el resumen, hasta 2000 caracteres. La opción predeterminada excluye la información personal y confidencial. Revise cualquier personalización que infrinja su política de privacidad |

## Campos de widget

### Información del widget

| Campo | Descripción |
|-------|-------------|
| **Tipo de widget** | **[!UICONTROL Bloque de Edge Delivery Services]** para un widget interactivo o **[!UICONTROL Sin interfaz de usuario interactiva]** para una acción de solo texto |
| **Dominio de widget** | Origen de zona protegida utilizado por el host. La interfaz de usuario la identifica como necesaria para el envío de aplicaciones y única por aplicación. Esto es independiente de la **URL del widget** de la página EDS |
| **Descripción del widget** | Hasta 512 caracteres. Se asigna a `_meta["openai/widgetDescription"]`; resume el componente procesado para el modelo y reduce la narración repetida. La descripción de la acción controla cuándo el modelo selecciona la acción; la descripción del widget explica qué muestra el componente después de que se procesa |

### URL de plantilla

| Campo | Descripción |
|-------|-------------|
| **[!UICONTROL URL de script]** | URL HTTPS para el punto de entrada EDS `scripts/aem-embed.js`. Compartido entre acciones en el mismo proyecto EDS |
| **URL del widget** | URL HTTPS para la página EDS representada por la acción. Las acciones generadas configuran la URL automáticamente |

## Configuración de CSP

La política de seguridad de contenido controla los dominios externos con los que puede contactar el widget iframe. Todos los dominios externos deben estar explícitamente incluidos en la lista de permitidos.

| Directiva | Descripción |
|-----------|-------------|
| **Dominios de recursos** | Dominios para recursos estáticos: imágenes, fuentes, scripts y estilos |
| **Conectar dominios** | Dominios con los que el widget puede contactar a través de `fetch`, `XHR` o `WebSocket` |
| **Dominios de trama** | Los orígenes se permiten para los iframes anidados; los déclencheur exigen una revisión más estricta de la aplicación |
| **Dominios de redireccionamiento** | Destinos de confianza para vínculos de redireccionamiento de `openExternal` ([!DNL ChatGPT] específicos) |
| **Dominios URI base** | La directiva CSP `base-uri` (solo aplicaciones MCP para SDK, no [!DNL ChatGPT]) |

## Campos de extensión de ChatGPT {#chatgpt-extension-fields}

Esta configuración opcional utiliza metadatos de la extensión OpenAI. Los puntos de entrada globales también funcionan en [!DNL Claude] con los mismos metadatos y configuración de `openai/`, y **Initial display** también establece la preferencia de visualización de [!DNL Claude]. Las otras opciones de esta sección se aplican únicamente a [!DNL ChatGPT]. La disponibilidad varía según el host y el cliente. Para ver los requisitos y pasos, consulte [Configurar extensiones de ChatGPT](/help/guides/chatgpt-extensions.md).

### Puntos de entrada e iconos de acción

Los puntos de entrada requieren un widget. Select cualquier combinación de Global, Thread y File para el mismo widget o deje todo sin marcar. Global y Thread invocan la acción sin entradas; File proporciona solo el objeto `file`. Otras entradas necesarias impiden que funcione el punto de entrada correspondiente. Si el archivo se combina con global o subproceso, `file` debe ser opcional.

| Campo | Descripción |
|---|---|
| **Donde los usuarios pueden abrir esta aplicación** | Casillas de verificación para Global (apertura directa desde la navegación de ChatGPT o Artefactos de Claude), Hilo (una pestaña de contenido del lado de la conversación de ChatGPT) y Archivo (un visor personalizado para extensiones de archivo coincidentes en ChatGPT). Se pueden seleccionar varios tipos |
| **URL de icono** | Icono de acción opcional compartido por sus puntos de entrada. Acepta una URL HTTP(S) o un URI de datos; prefiera una URL de imagen HTTPS pública. Al cambiar o borrar la URL, se reemplazan las variantes de icono guardadas |
| **Extensiones de archivo** | Al menos una extensión, como `.csv`, para un punto de entrada de archivo. El editor añade un punto inicial cuando se omite |

Al seleccionar Archivo, se agrega una entrada de objeto opcional denominada `file` si falta. Las definiciones existentes se conservan y deben aceptar `name` y `resourceUri` del archivo abierto.

### Mostrar preferencias

Esta configuración de widget es independiente de los puntos de entrada. El host elige la presentación final.

| Campo | Opciones y comportamiento predeterminado |
|---|---|
| **Modos de visualización de recursos admitidos** | **En línea**, **Pantalla completa** o ambos. Ninguno de los dos seleccionados mantiene vigentes las opciones predeterminadas de host |
| **Visualización inicial** | **Host predeterminado**, **En línea** o **Pantalla completa**. Se aplica a [!DNL ChatGPT], incluidos los lanzamientos del modelo, y a [!DNL Claude], donde **Pantalla completa** solicita el panel lateral. Cuando se seleccionan los modos admitidos, se debe incluir el modo inicial |

### Menciones del compositor

**Habilitar menciones del compositor** designa la acción de búsqueda de recursos de la aplicación. Solo una acción por aplicación puede proporcionar búsqueda de mención. La acción debe ser de solo lectura y visible para la aplicación, con un parámetro de cadena denominado `query` que acepte texto vacío y ninguna otra entrada requerida. Un proveedor puede ser de solo texto; para habilitar la visibilidad de la aplicación no es necesario configurar un widget para el proveedor de búsqueda.
