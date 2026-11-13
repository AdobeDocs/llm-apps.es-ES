---
title: Configuración de extensiones de ChatGPT
description: Configure los puntos de entrada, los iconos de acción, las preferencias de visualización y las menciones del compositor solo de ChatGPT, con los requisitos y la resolución de problemas.
source-git-commit: 9b2ec369baba5d533088d2dd4adefcb80f5c9727
workflow-type: tm+mt
source-wordcount: '1724'
ht-degree: 0%
---

# Configuración de extensiones de ChatGPT {#chatgpt-extensions}

>[!IMPORTANT]
>
>LLM Apps está disponible para todos los clientes de AEM Sites Cloud Service para desarrollar y administrar sus propias aplicaciones. Una vez que comience la medición, cada invocación de la aplicación se contará en las solicitudes de contenido de AEM Sites del cliente. Adobe anunciará la tasa de medición y la fecha de inicio antes de que la medición entre en vigor.

**Estas son extensiones solo de ChatGPT.** No configuran características en [!DNL Claude] u otras plataformas LLM. La aplicación aún puede funcionar en esas plataformas a través de sus acciones y widgets estándar.

Use **[!UICONTROL Extensiones de ChatGPT]** para permitir que las personas abran su aplicación directamente, la mantengan al lado de una conversación, vean los archivos compatibles o busquen elementos mientras redactan un mensaje.

**En esta guía:** Aprenda a configurar estas características opcionales y lo que las personas pueden hacer con ellas. Un catálogo de productos es el ejemplo; habilite solo las funciones que necesita su aplicación.

Los contornos rojos de las capturas de pantalla resaltan los controles utilizados en los pasos. Son anotaciones de documentación, no indicadores de error de la interfaz de usuario.

## Antes de empezar {#before-you-begin}

Necesita:

- Una aplicación LLM existente, permiso para editar sus acciones y una acción de trabajo para la tarea.
- Un widget publicado para la apertura directa o la visualización de archivos. Las acciones de solo texto pueden proporcionar una búsqueda de mención, pero no puntos de entrada.
- `@adobe/llm-apps-runtime` 1.3.0 y, para las características del widget, `@adobe/llmapps-sdk` 0.2.1 o versiones compatibles posteriores. Solicite al mantenedor de la aplicación que confirme ambas versiones y actualice los scripts de los widgets servidos si es necesario.
- Una aplicación conectada y un cliente que admita la extensión seleccionada.

>[!IMPORTANT]
>
>La disponibilidad varía según el cliente. Los puntos de entrada de archivos son **solo escritorio**; las menciones del compositor requieren **escritorio o el explorador de trabajo**. La columna de soporte web de OpenAI excluye [!DNL ChatGPT] clásico. Compruebe [compatibilidad con la plataforma](https://github.com/openai/mcp-extensions/blob/main/docs/spec.md#platform-support) antes de realizar la prueba.

>[!IMPORTANT]
>
>La configuración **no** crea un visor de archivos o implementa la búsqueda. Pida al mantenedor que prepare primero la [acción](/help/guides/customize-handler.md) y el [widget](/help/guides/widgets.md) necesarios.

## Abrir extensiones de ChatGPT {#open-extensions}

1. Abra la aplicación y seleccione **[!UICONTROL Acciones]**.
1. Abra la acción que desee configurar.
1. Seleccione la ficha **[!UICONTROL Extensiones ChatGPT]**.

La pestaña también está disponible durante la creación de la acción. Esta guía utiliza una acción existente y revisada.

Seleccione **[!UICONTROL Guardar cambios]** después de editar. Para publicar la configuración, sigue [Implementa tu aplicación](/help/guides/deploy-your-app.md) y [actualiza la conexión de ChatGPT](/help/guides/test-in-chatgpt.md#refresh-after-app-changes).

## Elija dónde abrirán la aplicación los usuarios {#configure-entrypoints}

Un **punto de entrada** es un lugar donde las personas abren la aplicación sin pedir al modelo que la invoque.

>[!NOTE]
>
>Puede seleccionar varios puntos de entrada para el mismo widget. Los puntos de entrada proporcionan formas adicionales de abrirlo; no reemplazan la invocación de chat normal. Cuando la acción está disponible para el modelo, las personas aún pueden pedirla en el chat y recibir su widget.

1. En **[!UICONTROL Puntos de entrada]**, si lo desea, escriba una dirección URL de imagen HTTPS pública en **[!UICONTROL Icono URL]**. Los puntos de entrada de esta acción comparten el icono; use una imagen que pueda publicar.
1. En **[!UICONTROL Dónde los usuarios pueden abrir esta aplicación]**, seleccione cualquier combinación de las siguientes casillas de verificación para el mismo widget. Deje todas sin marcar si la acción no necesita apertura directa.

   | Tipo | Resultado |
   |---|---|
   | **[!UICONTROL Global]** | Abra la pantalla completa del catálogo desde la navegación |
   | **[!UICONTROL Hilo]** | Abra el catálogo como una pestaña junto a una conversación |
   | **[!UICONTROL Archivo]** | Abrir los archivos coincidentes en el visor personalizado |

1. Para Global o Thread, confirme que la acción funciona sin las entradas requeridas.
1. Para Archivo, complete la configuración a continuación.

Por ejemplo, seleccione Global y Subproceso para abrir el mismo widget de catálogo desde la navegación o junto a una conversación. También puede seleccionar Archivo si el widget admite la visualización de archivos. Cuando File se combina con Global o Thread, deje **[!UICONTROL Required]** sin marcar para la entrada `file`: Los inicios de archivo siguen suministrando el objeto de archivo, pero el inicio Global y Thread no tiene entradas. El controlador y el widget deben admitir ambos casos. Una acción de solo archivo puede requerir `file`.

![Extensiones ChatGPT - Global y Subproceso seleccionado para la acción Inicio, con Archivo desmarcado y un icono opcional compartido URL](/help/assets/guide-chatgpt-extensions/global-thread-entrypoints.png)

**Resultado esperado:** Abra el catálogo desde la navegación para Global o como una pestaña del lado de la conversación para Hilo.

### Abrir desde la navegación o una conversación {#test-global-thread}

Las siguientes capturas de pantalla proporcionadas por el usuario ilustran el tablero **Home**, en lugar del ejemplo del catálogo. La navegación y la ubicación de los menús pueden variar según el cliente.

Para **Global**, abra el menú de navegación y seleccione el punto de entrada de su aplicación. En este ejemplo, el punto de entrada es **Home**.

![Ventana ChatGPT completa con el menú de navegación abierto y la página de inicio resaltada como punto de entrada global](/help/assets/guide-chatgpt-extensions/global-entrypoint-menu.png)

Confirme que el tablero se abre a pantalla completa y que el carril de navegación sigue disponible.

![Ventana ChatGPT completa que muestra el panel Inicio abierto desde el punto de entrada global](/help/assets/guide-chatgpt-extensions/global-entrypoint-open.png)

Para **Thread**, abre el menú de conversación, selecciona **[!UICONTROL Plugins]** y elige el punto de entrada. Confirme que el widget se abre junto a la conversación sin necesidad de un nuevo mensaje.

![Ventana de ChatGPT completa con la barra lateral, conversación borrosa y el panel de Inicio abierto al lado](/help/assets/guide-chatgpt-extensions/thread-entrypoint-open.png)

### Abra un archivo compatible en la aplicación. {#file-entrypoint}

Para un visor de catálogos CSV preparado:

1. Seleccione la casilla de verificación **[!UICONTROL Archivo]**, seleccione **[!UICONTROL Agregar extensión]** e introduzca `.csv`. Añada cada extensión admitida en su propio campo.
1. En **[!UICONTROL Detalles de la acción]** > **[!UICONTROL Parámetros de entrada]**, confirme un parámetro de **Objeto** denominado `file` que acepte `name` y `resourceUri`. Al seleccionar Archivo, se agrega una entrada Object opcional si no existe ningún parámetro `file`; compruebe cualquier definición existente. No se pueden requerir otras entradas. Mantenga `file` como opcional si también se selecciona Global o Hilo.
1. En un cliente de escritorio admitido, abra un archivo `.csv` no confidencial con la aplicación.

**Resultado esperado:** Su widget muestra el archivo. Guardar ediciones también requiere compatibilidad de edición implementada y un archivo editable.

>[!IMPORTANT]
>
>Los puntos de entrada de archivo son diferentes de los parámetros de archivo cargados. Reciben una referencia de recurso de archivo abierto, no una URL de descarga de carga ni un ID de archivo.

## Elija cómo se muestra la aplicación {#display-settings}

En **[!UICONTROL modo de visualización]**:

1. Definir **[!UICONTROL pantalla cuando el modelo]** la inicia en `inline`, `fullscreen` o **[!UICONTROL Sin preferencia]**.
1. Seleccione los **[!UICONTROL modos de visualización de recursos compatibles]** del widget: en línea, a pantalla completa o ambos. Deje ambas casillas sin seleccionar para utilizar los valores predeterminados de host.
1. Elija **[!UICONTROL Visualización inicial del recurso]**. Si ha seleccionado modos compatibles, se debe incluir el modo inicial.

Son preferencias; [!DNL ChatGPT] elige la presentación final. La pantalla completa no crea una pestaña del panel lateral: para ello, utilice un punto de entrada de subproceso.

![Modo de visualización: en línea y a pantalla completa desmarcada, la visualización del recurso inicial establecida en Host predeterminado y el lanzamiento del modelo establecido en Sin preferencia](/help/assets/guide-chatgpt-extensions/display-settings.png)

Compruebe que el widget se puede utilizar en cada modo que anuncie.

## Permitir que las personas encuentren recursos en el compositor {#composer-mentions}

Las menciones del Compositor permiten a las personas buscar y seleccionar elementos del catálogo mientras escriben un mensaje. Utilice una acción que ya devuelva resultados de búsqueda seleccionables.

1. Abra la acción de búsqueda y seleccione **[!UICONTROL Detalles de la acción]**.
1. Confirme una entrada **String** denominada `query` que acepte texto vacío sin ninguna otra entrada requerida.
1. En **[!UICONTROL Configuración de LLM]**, habilite **[!UICONTROL Sugerencia de solo lectura]** y **[!UICONTROL Mostrar como widget en la superficie de la aplicación]**. La acción de búsqueda debe ser de solo lectura.
1. En **[!UICONTROL Extensiones ChatGPT]**, active **[!UICONTROL Habilitar menciones del compositor]**.
1. Solo se permite un proveedor por aplicación. Si reemplaza uno, deshabilite las menciones del proveedor anterior y guárdelo antes de habilitar el nuevo proveedor.

**Resultado esperado:** Busque un producto conocido en la búsqueda de menciones del compositor de la aplicación, selecciónelo y confirme que se hace referencia al recurso deseado en el mensaje.

La configuración de visibilidad hace que la acción de búsqueda esté disponible para la aplicación. El proveedor no necesita su propio widget visual.

El ejemplo siguiente utiliza **Menciones de búsqueda**, una acción de sólo texto que busca documentos sintéticos en lugar del catálogo. Su entrada `query` es una **cadena** con **Requerido** desmarcado.

![Detalles de la acción de menciones de búsqueda: entrada de cadena opcional denominada query](/help/assets/guide-chatgpt-extensions/composer-mentions-query.png)

En la ficha **[!UICONTROL Extensiones ChatGPT]** de la misma acción, **[!UICONTROL Habilitar menciones del compositor]** está activado.

![Menciones de búsqueda - menciones de composición habilitadas para una acción de solo texto](/help/assets/guide-chatgpt-extensions/composer-mentions.png)

Si otra acción ya proporciona una búsqueda de mención, la opción no está disponible y una advertencia identifica esa acción. Deshabilite las menciones en el proveedor existente y guarde antes de habilitar un reemplazo.

![Las menciones de composición no están disponibles porque las menciones de búsqueda ya proporcionan búsquedas de menciones para la aplicación](/help/assets/guide-chatgpt-extensions/composer-mentions-conflict.png)

## Funciones adicionales del widget ChatGPT {#additional-widget-features}

SDK también admite vínculos profundos específicos de ChatGPT, contexto de selección extendido, borradores editables y direccionamiento de conversaciones. Estos necesitan la implementación de widgets, no otro conmutador en esta pestaña.

| Si el widget proporciona | Probar |
|---|---|
| Un vínculo a un elemento | Abra el vínculo y confirme que aparece el producto deseado |
| Contexto de selección | Seleccione un producto no confidencial y haga una pregunta al respecto |
| Un control de borrador o de nueva conversación | Confirme que el mensaje se abre donde se espera y que no se envía automáticamente un borrador |

La mensajería básica de widgets y otras API estándar de SDK no son solo de ChatGPT. Pregunte al mantenedor qué extensiones implementa el widget; consulte la [documentación de SDK](https://www.npmjs.com/package/@adobe/llmapps-sdk).

## Cambiar o quitar una extensión {#change-or-remove}

En la misma ficha, borre la casilla de verificación del punto de entrada o desactive **[!UICONTROL Habilitar menciones de composición]**. Borrar archivo si no quedan extensiones. Para quitar el icono compartido, seleccione **[!UICONTROL Borrar icono]**. Para restaurar los valores predeterminados de pantalla, seleccione **[!UICONTROL Sin preferencia]**, borre los modos admitidos y seleccione **[!UICONTROL Host predeterminado]**.

Al eliminar un punto de entrada no se eliminan los archivos de acción o de usuario. Ver [definiciones y reglas de campo](/help/reference/reference-docs.md#chatgpt-extension-fields).

## Resolución de problemas {#troubleshooting}

| Lo que ve | Qué hacer |
|---|---|
| Faltan la función o los controles | Comprobar [compatibilidad con clientes](#before-you-begin). Para los puntos de entrada, confirme que hay un widget configurado. Estas extensiones no se aplican a Claude ni a otros hosts |
| Guardar informes como una entrada requerida incompatible | Global/Thread no proporciona ninguna entrada, File suministra `file` y menciona el suministro `query`. Pida al mantenedor que resuelva la discrepancia; no elimine ninguna entrada que necesite la acción |
| Error al configurar o ver el archivo | Agregue una extensión compatible, confirme la entrada del objeto `file` y utilice un cliente de escritorio compatible. El widget debe implementar ese formato de archivo |
| Error al guardar el archivo | Confirme la compatibilidad de edición y el permiso de escritura. Reconciliar conflictos en lugar de sobrescribir contenido más reciente; reducir el contenido sobredimensionado |
| La URL del icono no se puede guardar | Introduzca una URL de imagen o un URI de datos válidos, o borre el icono opcional. Prefiera una URL de imagen HTTPS pública |
| La configuración de visualización se rechaza o ignora | Incluya el modo inicial entre los modos compatibles. ChatGPT controla la presentación final |
| Las menciones no pueden activarse | Compruebe el comportamiento de solo lectura, la visibilidad de la aplicación y la entrada `query`. Guarde la eliminación del proveedor antiguo antes de habilitar su reemplazo. |
| La búsqueda no devuelve ningún elemento o un error | Pruebe con un elemento conocido. Los resultados vacíos pueden ser válidos; informe de los elementos conocidos que faltan o de los errores al mantenedor de la búsqueda |
| No se pueden cargar las acciones | Use **[!UICONTROL Reintentar cargar acciones de aplicación]** o **[!UICONTROL Actualizar acciones de aplicación]** cuando se le ofrezcan |
| Error al crear el borrador | Compruebe la compatibilidad del cliente. No enviar automáticamente un mensaje destinado a ser un borrador |
| Faltan los cambios guardados | Implemente en el entorno probado, actualice la conexión y confirme que se han publicado los cambios del widget |
| Bloqueos de punto de entrada de configuración no admitidos guardar | Seleccione las casillas de verificación Global, Hilo o Archivo admitidas, o deje todas sin marcar |

Para obtener asistencia, registre la aplicación, el entorno, el cliente, el paso con errores y el error visible. No incluya tokens, direcciones URL privadas ni datos confidenciales.

## Siguientes pasos {#whats-next}

- [Implemente la aplicación](/help/guides/deploy-your-app.md)
- [Pruebe su aplicación LLM como complemento de ChatGPT](/help/guides/test-in-chatgpt.md)
- [Personalización de un widget generado](/help/guides/widgets.md)
