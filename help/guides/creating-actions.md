---
title: Creación de acciones
description: Genere acciones de aplicación LLM de Adobe desde un sitio web público, siga el progreso de generación, revise el trabajo generado o elija la creación manual de acciones.
source-git-commit: 7f5f2947430cd0ae50fe18d827b1fbd7a0efaa84
workflow-type: tm+mt
source-wordcount: '1104'
ht-degree: 0%
---

# Creación de acciones {#creating-actions}

>[!IMPORTANT]
>
>LLM Apps está disponible para todos los clientes de AEM Sites Cloud Service para desarrollar y administrar sus propias aplicaciones. Una vez que comience la medición, cada invocación de la aplicación se contará en las solicitudes de contenido de AEM Sites del cliente. Adobe anunciará la tasa de medición y la fecha de inicio antes de que la medición entre en vigor.

Las acciones son las capacidades que ofrece la aplicación dentro de una conversación LLM, como encontrar productos, comprobar la disponibilidad o reservar un servicio. El controlador de cada acción realiza la tarea y un widget opcional presenta el resultado.

La forma en que obtengas las acciones depende de cómo [hayas creado la aplicación](/help/guides/create-app.md):

- **Aplicación Playground:** la plataforma genera las acciones del sitio web que ingresaste, las revisa e implementa la aplicación en Stage automáticamente. Pasar a [Revisar las acciones generadas](#review-generated-actions) para comprobarlas o cambiarlas.
- **Aplicación con sus propios repositorios:** elija cómo crear acciones desde la página de la aplicación, como se describe a continuación.

**En esta guía:** Aprenda a generar acciones a partir del sitio web o a crearlas usted mismo, y a revisar las acciones generadas antes de implementar y probar la aplicación.

## Elija cómo generar acciones

Esta opción se aplica a las aplicaciones con sus propios repositorios. Abra la página de la aplicación.

Para crear o revisar acciones, necesita permiso para cambiar la aplicación. Si la página de la aplicación muestra **[!UICONTROL Solo lectura]**, estos controles no están disponibles; consulte [Permisos para crear y administrar aplicaciones](/help/guides/permissions.md#own-repositories).

En la sección **[!UICONTROL Acciones]**, **[!UICONTROL ¿Cómo desea que se generen las acciones?]** ofrece dos opciones:

| Opción | Úselo cuando |
|---|---|
| **[!UICONTROL Generar acciones automáticamente]** | Desea que la plataforma analice el sitio web y genere acciones sugeridas, código de controlador, pruebas y widgets. Este es el punto de partida recomendado. |
| **[!UICONTROL Yo mismo crearé acciones]** | Desea definir cada acción y proporcionar su implementación usted mismo. |

Al crear la aplicación no se selecciona ninguna de estas opciones.

## Generación de acciones desde un sitio web {#generate-from-website}

1. Select **[!UICONTROL Generar acciones automáticamente]**.
2. En **[!UICONTROL Su sitio web]**, escriba un sitio web HTTPS público que represente los productos, servicios o tareas de los clientes de su marca. Este ejemplo utiliza `https://frescopa.coffee/`.
3. Select **[!UICONTROL Generar mis acciones]**.

![Acciones: generación automática seleccionada con el sitio web público introducido antes de iniciar](/help/assets/guide-creating-actions/build-choice.png)

Utilice un sitio web que esté autorizado a analizar. No proporcione un sitio que exponga información confidencial o de acceso controlado.

Al seleccionar **[!UICONTROL Generar mis acciones]** se inicia la generación; al introducir la dirección URL por sí sola, no se inicia. No es necesario volver a crear la aplicación ni abrir de nuevo el asistente de infraestructura.

### Seguir progreso de generación

La página de la aplicación muestra **[!UICONTROL Se están generando acciones]**. Select **[!UICONTROL Vaya a las acciones]** o abra **[!UICONTROL acciones]** desde la navegación para seguir el progreso.

La interfaz de usuario calcula hasta 30 minutos para la generación. Salga de la página y vuelva más tarde si es necesario.

![Acciones: se está ejecutando la generación, con un vínculo para seguir el progreso en la página Acciones](/help/assets/guide-creating-actions/generating.png)

Durante la generación, la plataforma:

1. Analiza el sitio web e identifica las tareas del cliente para la aplicación.
2. Crea metadatos de acción sugeridos, incluidas descripciones y parámetros de entrada.
3. Genera controladores y pruebas del lado del servidor en el repositorio de acciones.
4. Genera widgets en el repositorio EDS.
5. Prepara las acciones generadas para su revisión.

Mientras la plataforma analiza el sitio web, la página Acciones muestra **[!UICONTROL Descubriendo acciones para tu experiencia conversacional]**. Las acciones sugeridas aparecen a medida que la plataforma las descubre; es posible que sus vistas previas de código y widget aún se estén generando. Espere a que finalice la generación antes de revisar cada acción.

>[!IMPORTANT]
>
>Los controladores generados inicialmente utilizan datos de ejemplo representativos. El análisis del sitio web no conecta automáticamente la aplicación a las API de producción, el inventario activo, los servicios de pago o los sistemas de reserva.

Si la generación informa de un error, lee el error visible y comprueba las [instrucciones para la solución de problemas](/help/reference/troubleshooting.md). No apruebe una acción simplemente para evitar un error de generación.

## Revisar las acciones generadas {#review-generated-actions}

Revise cada acción sugerida antes de la implementación. Confirme que representa una tarea útil y que el comportamiento generado coincide con lo que desea que haga la aplicación.

![Acciones: las acciones de Frescopa generadas están listas para su revisión y no se han implementado](/help/assets/guide-creating-actions/actions-ready-for-review.png)

1. En la página **[!UICONTROL Acciones]**, seleccione **[!UICONTROL Revisar]** para una acción que esté lista.
2. Revise la descripción de la acción, los parámetros de entrada, las anotaciones, la visibilidad y el controlador generado.
3. Revise la configuración y previsualización del widget, si la acción tiene un widget.
4. Inspeccione el código generado y las pruebas. En una aplicación de Playground, la plataforma abre solicitudes de extracción; con sus propios repositorios, inserta una rama en cada repositorio. Compruebe qué es el comportamiento de muestra y qué debe reemplazarse con integraciones reales.
5. Cuando la acción esté lista, seleccione **[!UICONTROL Marcar como revisado]**.
6. Vuelva a la lista de acciones y repita para las acciones restantes.

El editor de acciones guardadas separa **[!UICONTROL Detalles de la acción]**, **[!UICONTROL Detalles del widget LLM]**, **[!UICONTROL Información de la aplicación]** y **[!UICONTROL Extensiones ChatGPT]**. Revise los cambios de widget y controlador generados en sus respectivas pestañas.

![Revisión de la acción generada: la rama insertada explica cómo se combina la rama, con las pestañas del editor y Marcar como revisado](/help/assets/guide-creating-actions/generated-action-review.png)

Al seleccionar **[!UICONTROL Marcar como revisado]**, se combinan los cambios generados si no quedan bloqueadores de combinación: solicitudes de extracción en una aplicación de Playground, ramas con sus propios repositorios. Si una solicitud de extracción abierta bloquea la revisión, resuelva el bloqueador y vuelva a intentarlo. No apruebe una implementación con errores no resueltos de combinación o generación de código.

Con sus propios repositorios, su equipo también puede combinar la rama con su propio proceso, como una solicitud de extracción o combinación, antes de seleccionar **[!UICONTROL Marcar como revisado]**. Si la plataforma no puede combinar la rama en sí, por ejemplo porque la rama de destino está protegida o porque la rama tiene conflictos, la revisión muestra qué rama combinar en qué base. Combínelo y luego selecciona **[!UICONTROL Marcar como revisado]** nuevamente.

Después de revisar todas las acciones generadas, la página Acciones muestra **[!UICONTROL Todas las acciones son revisadas!]**. Para volver a la aplicación, seleccione **[!UICONTROL Ir a la página de la aplicación]**.

La revisión no es una implementación. Las acciones no estarán disponibles a través del servidor MCP de la aplicación hasta que implemente la aplicación.

## Cree acciones usted mismo {#manual-actions}

Si prefiere no generar acciones desde un sitio web:

1. En la opción de creación de acciones de la página de la aplicación, selecciona **[!UICONTROL Yo mismo crearé acciones]**.
2. Select **[!UICONTROL Crearé mis acciones]**.
3. En la página Acciones, seleccione **[!UICONTROL Crear acción]**.
4. Siga [Crear una acción desde cero](/help/guides/create-action.md) para definir los metadatos, implementar un controlador y conectar un widget si es necesario.

La infraestructura sigue siendo la misma. La elección de la creación manual no crea código de controlador ni conecta automáticamente los sistemas empresariales.

Añada acciones manuales después de revisar las acciones generadas automáticamente según sea necesario.

## Implementación y prueba

Después de revisar el trabajo generado:

1. [Implementar la aplicación](/help/guides/deploy-your-app.md) en **[!UICONTROL Fase]**.
2. Pruébelo en [ChatGPT](/help/guides/test-in-chatgpt.md) o [Claude](/help/guides/test-in-claude.md), utilizando la URL del servidor MCP de ensayo.
3. Mensajes de prueba que coinciden con cada acción y mensajes no relacionados que no llaman a esa acción. Compruebe la respuesta del texto y las interacciones del widget.

Antes de poner la aplicación a disposición de los clientes, [personalice los controladores](/help/guides/customize-handler.md) para conectar las API y [personalizar los widgets](/help/guides/widgets.md). Pruebe la aplicación en Fase para confirmar que funciona según lo esperado. Implementar en producción solo después de que la prueba se haya realizado correctamente.
