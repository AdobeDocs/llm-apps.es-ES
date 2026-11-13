---
source-git-commit: 9b2ec369baba5d533088d2dd4adefcb80f5c9727
workflow-type: tm+mt
source-wordcount: '2090'
ht-degree: 1%
---
# Manifiesto de captura de pantalla

Capture estos estados con la automatización del explorador mediante
[screenshots.md](screenshots.md). Seleccionar los puntos de comprobación relevantes para el artículo;
este manifiesto no autoriza la creación, generación, aprobación o
implementación.

Las capturas sin procesar permanecen en `docs-captures/<run-id>/`. Publicar solo revisado visualmente,
PNG saneados bajo `help/assets/`. Mantenga los nombres de archivo por debajo de estables cuando
actualizando imágenes.

## Configuración de infraestructura

Artículo: `/help/guides/create-app.md`

Directorio de salida: `help/assets/guide-infrastructure/`

| Nombre del archivo | Estado y contexto útil | Texto alternativo sugerido |
|---|---|---|
| `setup-choice.png` | Empiece con **Permítanos manejarlo** y **Use mi configuración de Cloud Manager**, llamada en la opción de repositorio propio | Cree su aplicación LLM: Introducción a Permítanos gestionarla y utilizar mi configuración de Cloud Manager |
| `action-repository.png` | Programa Cloud Manager y repositorio seleccionados, **Repositorio validado** | Configuración de la infraestructura de acciones: programa y repositorio de Cloud Manager seleccionados |
| `widget-source.png` | Origen del widget con **Seleccionar el repositorio de widgets manualmente** (Cloud Manager EDS marcado Próximamente) | Configuración de la infraestructura de widgets: fuente de widgets |
| `widget-repository.png` | Se ha validado el repositorio de widgets que no son de GitHub, **sitio Edge Delivery Services** nota | Configuración de la infraestructura de widgets: repositorio de widgets validado y sitio EDS vinculado |
| `app-details.png` | Nombre de la aplicación, conjunto de programas de AEM del repositorio, región de datos de Application Insights | Detalles de la aplicación: nombre, programa de AEM y región de datos de Application Insights |
| `settings-repositories.png` | Configuración > Repositorio con las tarjetas del repositorio de Cloud Manager y el sitio vinculado | Configuración de aplicación: sección Repositorio |
| `provisioning.png` | Configuración administrada de aplicaciones LLM aprobadas en curso | Configuración de la aplicación: Adobe está preparando la infraestructura |

Última captura (todas menos `provisioning.png` y `da-write-permissions.png`): 13-11-2026, fase
(`experience-stage.adobe.com/llm-apps`), repositorios de acciones y widgets de GitLab con Traer tu
Propio Git. Los valores de programa, repositorio, sitio y origen están enmascarados; los contornos rojos son llamadas.
No capturado: la ruta del widget de GitHub (instalar sincronización de código de AEM, validar la configuración de AEM). Todavía no
verificado en Producción.

Excluir detalles de cuenta, ID de organización, nombres de programas reales, repositorio
identificadores e ID de aplicaciones. Utilice campos vacíos o un nombre de sujeción neutro donde
posible. La validación del repositorio puede inicializar el código, por lo que debe obtener la aprobación antes de
captura de un resultado de validación.

## Crear acciones y revisar el trabajo generado

Artículo: `/help/guides/creating-actions.md`

Directorio de salida: `help/assets/guide-creating-actions/`

| Nombre del archivo | Estado y contexto útil | Texto alternativo sugerido |
|---|---|---|
| `build-choice.png` | Acciones de compilación seleccionadas automáticamente, se ha introducido un sitio web público y un control de inicio estable si se incluyen | Acciones: elija la generación automática e introduzca un sitio web público |
| `generating.png` | Generación en ejecución, tiempo estimado y Ir a acciones | Acciones: se está ejecutando la generación |
| `actions-ready-for-review.png` | Fijar nombres de acciones, revisar distintivos y revisar controles | Acciones: las acciones generadas están listas para su revisión y no se implementan |
| `generated-action-review.png` | Detalles del widget LLM, detalles de la acción, Analytics, un aviso de solicitud de extracción generado y Marcar como revisado | Acción generada: inspeccionar el widget y el controlador antes de la aprobación |

Enmascarar vínculos de solicitud de extracción y repositorio privado. Recortar o eliminar contenido personal generado
datos de contacto cuando el artículo solo necesite el estado de revisión. No seleccionar
**Marcar como revisado** sin aprobación.

Capture el estado revisado de todas las acciones solo cuando la aprobación esté en ámbito y la variable
el estado realmente existe. No aprobar el trabajo generado para satisfacer una captura de pantalla
lista de comprobación.

## Crear una acción desde cero

Artículo: `/help/guides/create-action.md`

Directorio de salida: `help/assets/guide-create-action/`

| Nombre del archivo | Estado y contexto útil | Texto alternativo sugerido |
|---|---|---|
| `action-basic-info.png` | Buscar productos, su identificador derivado, una descripción útil y anotaciones de solo lectura | Crear nueva acción: información básica y anotaciones |
| `action-analytics-user-intent.png` | Recopilar la intención del usuario y las instrucciones predeterminadas de resumen anónimo | Crear nueva acción: revisar la colección de intenciones del usuario |
| `widget-metadata.png` | Tipo de bloque de Edge Delivery Services y un ejemplo de origen de zona protegida seguro | Crear nueva acción: tipo de widget y dominio de zona protegida |
| `widget-template-urls.png` | Ejemplo de script y URL de widget | Crear nueva acción: URL de scripts y widgets |
| `widget-permissions.png` | Permisos opcionales del explorador, con los permisos no utilizados desactivados | Crear nueva acción: permisos de explorador |
| `widget-csp.png` | Controles de dominio de recurso, conexión, trama, redirección y URI base | Crear nueva acción: dominios de política de seguridad de contenido |

Las capturas existentes muestran **Acción** y **Metadatos de widget** en la creación
y **detalles del widget LLM**, **detalles de acción** y **Analytics** en el
editor guardado. La implementación actual también tiene **Extensiones ChatGPT** en ambos
flujos; compruebe esa pestaña en la interfaz de usuario en ejecución al actualizar las imágenes. Capturar el
diseño que utiliza realmente el procedimiento. Rellene campos de ejemplo sin guardar y, a continuación,
descarte las ediciones.

## Autenticación

Artículo: `/help/guides/authentication.md`

Directorio de salida: `help/assets/guide-authentication/`

| Nombre del archivo | Estado y contexto útil | Texto alternativo sugerido |
|---|---|---|
| `auth-core-settings.png` | Fase, autenticación habilitada, `https://auth.example.com`, `catalog:read`, `profile:read` y configuración avanzada | Autenticación: habilitar la autenticación y completar la configuración principal |
| `auth-per-action.png` | Acciones de sujeción que muestran Ninguno, Obligatorio, Opcional y un ámbito asignado | Autenticación: elija un modo de autenticación y ámbitos para cada acción |

Utilice la configuración sin guardar y deséchela después. Verificar que la autenticación guardada
permanece sin cambios. El paso de identificador de recursos reutiliza
`help/assets/guide-onboarding-agent/app-mcp-url.png`.

Si la interfaz de usuario muestra una advertencia que entra en conflicto con el tiempo de ejecución implementado o el actual
comportamiento de la plataforma, documente la discrepancia. Es adecuado un recorte solo de tabla
al enseñar modos, pero no oculte una advertencia relevante sin explicarlo.

## Variables de aplicación

Artículo: `/help/guides/app-variables.md`

Directorio de salida: `help/assets/guide-app-variables/`

Use `GREETING_PREFIX` con `Good day` como valor de ejemplo y `Howdy` como
valor de sustitución. Nunca capture un valor de configuración real.

| Nombre del archivo | Estado y contexto útil | Texto alternativo sugerido |
|---|---|---|
| `variables-empty.png` | Espacio de trabajo de fase vacío, selector de Workspace y Agregar | Variables y secretos: espacio de trabajo de fase vacío |
| `add-variable-dialog.png` | Variable GREETING_PREFIX no guardada y aviso secreto de soporte actual | Añadir variable o secreto: introduzca GREETING_PREFIX y Good day |
| `variable-added.png` | Variable de sujeción aprobada con controles de nombre, tipo, valor, marca de tiempo y fila | Variables y secretos: GREETING_PREFIX en el espacio de trabajo de Stage |
| `update-variable-dialog.png` | Valor actual Buen día y valor nuevo sin guardar | Actualizar GREETING_PREFIX - cambiar Buenos días a Howdy |
| `delete-variable-dialog.png` | Cuadro de diálogo de confirmación sin confirmar la eliminación | Eliminar GREETING_PREFIX: inspeccionar la confirmación de eliminación |

Abrir un cuadro de diálogo no autoriza a guardar o eliminar. Reutilizar una existente segura
variable de sujeción o tarea antes de crear una. Conservar una imagen anterior solo después de
comprobar que sus campos y controles siguen coincidiendo con la interfaz de usuario actual.

## Extensiones de ChatGPT

Artículo: `/help/guides/chatgpt-extensions.md`

Directorio de salida: `help/assets/guide-chatgpt-extensions/`

Capturas de pantalla de puntos de entrada globales y de subprocesos, configuración de visualización y mención de compositor
las capturas de pantalla de configuración se proporcionaron el 10 de noviembre de 2026 y se publican como
grabado a continuación. Otros puntos de comprobación siguen estando planificados, no los activos existentes. No hacer
agregue vínculos de imagen de artículo hasta que las capturas reales se hayan saneado y visualizado
revisado.

| Nombre del archivo | Estado y contexto útil | Texto alternativo sugerido |
|---|---|---|
| `extensions-tab.png` | Acción guardada y respaldada por widgets con extensiones de ChatGPT seleccionadas | Extensiones de ChatGPT: puntos de entrada, modo de visualización y menciones del compositor |
| `global-thread-entrypoints.png` | Global y Subproceso seleccionados juntos para el widget de inicio, con Archivo sin marcar | Extensiones de ChatGPT: global y subproceso seleccionados para la acción Inicio |
| `global-entrypoint-menu.png` | Punto de entrada de Inicio en el menú de navegación del cliente | Menú de navegación de ChatGPT que muestra el punto de entrada global de Inicio |
| `global-entrypoint-open.png` | Ventana de cliente completa con pantalla completa de inicio abierta y carril de navegación visible | Panel de inicio abierto desde el punto de entrada global |
| `thread-entrypoint-menu.png` | Menú de conversación con complementos expandidos | Menú de conversación: elija el punto de entrada del subproceso Inicio |
| `thread-entrypoint-open.png` | Panel de inicio junto a una conversación | Panel de inicio abierto junto a una conversación ChatGPT |
| `file-entrypoint.png` | Punto de entrada de archivo no guardado con .csv | Punto de entrada de archivos: ofrecer un visor personalizado para los archivos CSV |
| `entrypoint-icon.png` | URL de icono opcional no guardada compartida por los puntos de entrada seleccionados de la acción | Icono de punto de entrada: establezca un icono de acción compartida opcional |
| `display-settings.png` | Preferencia de inicio del modelo, modos de recursos compatibles y visualización inicial en los valores predeterminados del host | Modo de visualización: preferencias de recurso y lanzamiento de modelo por defecto |
| `composer-mentions.png` | Acción de solo texto de menciones de búsqueda con la opción de mención activada | Menciones de búsqueda: menciones de compositor habilitadas |
| `composer-mentions-query.png` | Detalles de la acción Menciones de búsqueda con una entrada de consulta String opcional | Menciones de búsqueda: entrada de cadena opcional denominada query |
| `composer-mentions-conflict.png` | Se desactivó la opción de mención y advertencia al nombrar el proveedor existente | Las menciones de composición no están disponibles porque las menciones de búsqueda ya son el proveedor |

Utilice un accesorio de catálogo aprobado y no confidencial. Confirmar que los formularios no se guardan automáticamente
antes de introducir valores de ejemplo; descarte los cambios no guardados posteriormente. No guardar,
apruebe las acciones generadas o impleméntelas únicamente para completar esta lista de comprobación.
Los resultados de terceros necesitan acceso autenticado a un cliente compatible. Archivo
Los puntos de entrada requieren un escritorio; el explorador de trabajo no es un ChatGPT clásico.

### Actualización de la documentación de Entrypoint, 11-2026-05

- Source: componentes `llm-apps-ui` locales actuales y validación de entrada, no un
Tutorial de la IU de producción.
- Se han eliminado los controles de acción rápida. Uso global, de subprocesos y de archivos
casillas de verificación que admiten varias selecciones para un widget. La URL del icono es un
configuración opcional de nivel de acción compartida por los puntos de entrada.
- Al seleccionar Archivo, se agrega una entrada de objeto opcional denominada `file` cuando está ausente.
La combinación de Archivo con Global o Subproceso requiere que la entrada siga siendo opcional.
- La inspección del explorador se bloqueó porque ambos perfiles de explorador de automatización estaban
ya en uso. No se han capturado nuevas capturas de pantalla.

### Borrador de texto de procedencia, 2026-11-03

- Entorno de Source: implementación local de IU/API/tiempo de ejecución/SDK, no finalizada
Tutorial del editor de acciones de producción.
- La verificación del paquete publicado confirmó las API de extensión en tiempo de ejecución 1.3.0 y
SDK 0.2.1. Estas son las versiones de línea de base documentadas, no una afirmación de que cada
Esta función se introdujo en esas versiones exactas.
- Se comprobó la especificación de extensión pública de OpenAI para ver si había restricciones de plataforma.
- Inicio de sesión en producción correcto en un explorador independiente controlado por agente. Sin aplicación
se guardó la configuración, no se seleccionó ninguna sujeción ni se inició ninguna implementación.
- El usuario aplazó las capturas de pantalla. No se han capturado ni sustituido nuevas imágenes.
Las etiquetas de control de producción exactas y el comportamiento del host de extremo a extremo siguen requiriendo un
tutorial en directo antes de la publicación.

## Implementación y pruebas

Artículo: `/help/guides/deploy-your-app.md`

| Directorio de salida | Nombre del archivo | Estado y contexto útil |
|---|---|---|
| `help/assets/guide-onboarding-agent/` | `deploy-stage.png` | Ensayo del entorno de destino y control Deploy antes de iniciar |
| `help/assets/guide-onboarding-agent/` | `app-mcp-url.png` | Actual: Probar la tarjeta de la aplicación, las etiquetas de entorno y Copiar URL; enmascarar cada URL de tiempo de ejecución |
| `help/assets/guide-deploy/` | `deployment-history.png` | Columnas de entorno, estado y fecha de implementación sin identificadores de aplicación |

Utilice una implementación existente de solo lectura para la tarjeta de prueba y el historial cuando se le permita.
No inicie una implementación para obtener esos estados a menos que el usuario lo apruebe.
Capturar los cuadros de diálogo de ejecución o de implementación correcta solo cuando ese estado sea
pertinente y autorizado.

Para `/help/guides/test-in-chatgpt.md`, se conservó
`help/assets/guide-onboarding-agent/chatgpt-generated-app.png` ilustra un producto
respuesta. No verifica la interfaz de usuario de configuración actual. Nueva configuración de ChatGPT o Claude
las capturas de pantalla requieren acceso autenticado actual; de lo contrario, utilice el proveedor oficial
y omita las imágenes no verificadas.

## Configuración de Analytics

Artículo: `/help/guides/analytics-setup.md`

Directorio de salida: `help/assets/guide-analytics/`

| Nombre del archivo | Estado y contexto útil | Texto alternativo sugerido |
|---|---|---|
| `analytics-settings.png` | Configuración de la aplicación, pestaña Analytics, Activar Analytics, ID de flujo de datos vacío, Requisitos ampliados, Guardar cambios deshabilitado | Configuración de la aplicación, pestaña Analytics: Activar Analytics, campo ID de flujo de datos vacío y lista de requisitos expandida |
| `datastream-analytics-service.png` | Recopilación de datos, Añadir servicio, Adobe Analytics habilitado con un ID de grupo de informes ficticio | Añadir servicio: Adobe Analytics habilitado con un ID de grupo de informes de ejemplo |
| `datastream-platform-service.png` | Recopilación de datos, servicio Adobe Experience Platform con solo el conjunto de datos de evento seleccionado | Servicio de Adobe Experience Platform: el conjunto de datos de evento seleccionado y las demás opciones borradas |
| `datastream-services.png` | Detalles de la secuencia de datos con ambos servicios habilitados, un ID de secuencia de datos ficticio y el esquema de asignación | Detalles del flujo de datos: ambos servicios habilitados, con el ID de flujo de datos de ejemplo y el esquema de asignación |

Nunca capture un ID de flujo de datos real. No seleccione **Guardar cambios**: después de guardar,
solo un administrador puede cambiar la secuencia de datos. Mostrar Experience Platform, Adobe Analytics,
y pantallas de Customer Journey Analytics solo cuando muestran una configuración específica de
Aplicaciones LLM; vínculo a Experience League para todo lo demás. Reemplazar organización
nombres, ID de grupos de informes, ID de flujos de datos, ID de conjuntos de datos, correos electrónicos y nombres personales
con estos valores ficticios: `example-org`, `demo.<suffix>` grupos de informes,
`00000000-0000-0000-0000-000000000000`, `0000…0001`, `user@example.com` y
`Example User`.

## Procedencia de captura existente

La ejecución de captura del 19/10/2026 utilizó la interfaz de usuario local solicitada por el usuario, con la IU/API coincidente
comprobaciones de origen. No establece la paridad de producción.

- Capturas sin procesar: `docs-captures/2026-10-19/` y su subdirectorio `full-review/`.
- Las imágenes públicas anteriores o reemplazadas permanecen en los subdirectorios `retired/` locales.
- La sujeción de la documentación alcanzó la fase de revisión de la acción generada. Sin acción
aprobaciones, combinaciones de solicitudes de extracción, implementaciones o autenticación/variable guardada
los cambios formaban parte de esa ejecución de captura.
- Las imágenes de fila, actualización y eliminación de variables de una ejecución anterior se conservaron después de
comprobar sus controles con la implementación actual.
- No se han vuelto a capturar las pantallas de configuración de terceros. Las capturas de pantalla de configuración obsoletas eran
eliminado en lugar de presentado como actual.

Para cada nueva actualización, actualice la fecha, el entorno de origen, los estados verificados,
desinfección y los límites de verificación restantes. No copiar la procedencia antigua
adelante como prueba de una nueva captura.

### Eliminación del interruptor del editor de acciones, 2026-10-19

Se actualizó `guide-creating-actions/generated-action-review.png` de la ejecución
IU local después de quitar el conmutador Habilitado del editor. Visibilidad de la página de la aplicación
el interruptor sigue siendo el control de activación/desactivación de la acción; configuración de exposición del modelo y el widget
permanecer en el editor. El vínculo del repositorio está enmascarado y la navegación de la cuenta es
excluido. No se guardó, aprobó, alternó ni implementó ninguna acción durante esta actualización.
Captura sin procesar: `docs-captures/2026-10-19/remove-enabled/`.

### Configuración de Analytics, 21-10-2026

Se actualizó `guide-analytics/analytics-settings.png` desde el archivo proporcionado por el usuario
`Screenshot 2026-10-21 at 11.48.36.png`, no es una ejecución controlada por agente. Origen
entorno: no grabado y no visible en la imagen; la paridad de producción no
verificado. Revisión visual confirmada: Habilitar Analytics está activado y el campo ID de secuencia de datos
está vacío, Requisitos se expande y Guardar cambios está deshabilitado. La imagen era
se copia sin ediciones; no hay identificadores ni detalles de cuenta visibles.

### Capturas de pantalla de flujo de datos, 19-10-2026

Se agregó `guide-analytics/datastream-analytics-service.png`,
`datastream-platform-service.png` y `datastream-services.png` de los existentes
capturas de recopilación de datos internas (29-07-2026 y 10-19-2026). ID del grupo de informes
y el ID de flujo de datos se reemplazaron con superposiciones de texto ficticio (`demo.aem.llm` y
`00000000-0000-0000-0000-000000000000`); la fuente de superposición es San Francisco, por lo que
difiere ligeramente de la fuente del producto. La imagen del servicio de plataforma no era necesaria para
cambios. La imagen del servicio de Analytics sigue mostrando el puntero del ratón desde el
captura original. Un paso de OCR sobre las imágenes finales no encontró identificadores originales.
Sustitúyalas por capturas nuevas que utilicen valores ficticios escritos en la interfaz de usuario al
el artículo se actualizará a continuación.
