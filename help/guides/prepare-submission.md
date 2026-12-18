---
title: Prepare su aplicación para el envío de ChatGPT
description: Use las aplicaciones LLM de Adobe para preparar el paquete de envío, el informe de preparación y las grabaciones de prueba para la aplicación y, a continuación, envíe la aplicación en el portal OpenAI.
source-git-commit: 7f5f2947430cd0ae50fe18d827b1fbd7a0efaa84
workflow-type: tm+mt
source-wordcount: '1488'
ht-degree: 0%
---

# Prepare su aplicación para el envío de ChatGPT {#prepare-submission}

>[!IMPORTANT]
>
>LLM Apps está disponible para todos los clientes de AEM Sites Cloud Service para desarrollar y administrar sus propias aplicaciones. Una vez que comience la medición, cada invocación de la aplicación se contará en las solicitudes de contenido de AEM Sites del cliente. Adobe anunciará la tasa de medición y la fecha de inicio antes de que la medición entre en vigor.

Para enumerar su aplicación en el directorio de complementos [!DNL ChatGPT], cargue un paquete de envío en OpenAI. [!DNL LLM Apps] le ayuda a prepararlo. Crea el ZIP del paquete desde la aplicación, envía solicitudes de prueba a la aplicación implementada y registra los resultados para que pueda comprobarlos. A continuación, cargue el paquete y finalice el envío en el portal OpenAI.

**En esta guía:** Aprenda a preparar un paquete de envío para su aplicación en [!DNL LLM Apps] y qué hacer a continuación en el portal OpenAI.

>[!NOTE]
>
>[!DNL LLM Apps] no envía su aplicación a OpenAI. La verificación del desarrollador y el dominio, las pruebas de conexión, la revisión y la publicación se realizan en el portal OpenAI. Ver [Cargar y enviar el complemento](https://developers.openai.com/plugins/deploy/submission).

## Antes de empezar

- Asegúrese de poder realizar cambios en la aplicación. Guardar los detalles de envío y preparar un paquete cambian la aplicación, por lo que no se puede preparar una aplicación de solo lectura. Ver [Permisos para crear y administrar aplicaciones](/help/guides/permissions.md#own-repositories).
- [Implemente su aplicación](/help/guides/deploy-your-app.md) en **Producción**. [!DNL LLM Apps] envía sus solicitudes de prueba a la versión de producción de la aplicación.
- Asegúrese de que las acciones que desea publicar se revisan y habilitan.
- Tenga preparado el nombre del editor y las direcciones URL de la página de asistencia, la política de privacidad y los términos de servicio.
- Tener dos iconos listos: un logotipo y un icono de compositor. Cada uno debe ser un PNG cuadrado, no animado, de 64-4096 píxeles por lado y no mayor que 1 MiB. Utilice únicamente imágenes para las que tenga permiso de publicación.
- Si la aplicación [autentica a los usuarios finales](/help/guides/authentication.md), registre un cliente de OAuth para [!DNL ChatGPT] en su proveedor de identidad, a menos que el proveedor de identidad admita el registro dinámico de clientes (DCR) o los documentos de metadatos de ID de cliente (CIMD).

## Abrir Preparar para envío

Después de implementar la aplicación en producción por primera vez, la página de la aplicación muestra la tarjeta **[!UICONTROL Preparar para envío]** debajo de **[!UICONTROL Probar la aplicación]**.

![Preparar para envío: el estado de preparación de producción y la configuración](/help/assets/guide-submission/submission-card.png)

Select **[!UICONTROL Configurado]**. Posteriormente, el botón de la tarjeta cambia para mostrar el siguiente paso, como **[!UICONTROL Ver progreso]** o **[!UICONTROL Ver resultados]**.

Se abre el cuadro de diálogo **[!UICONTROL Preparar para el envío]**. Tiene tres secciones: **[!UICONTROL Configurar y preparar]**, **[!UICONTROL Resultados]** y **[!UICONTROL Ejecutar historial]**.

## Añada los detalles del envío

En **[!UICONTROL Configurar y preparar]**:

1. En **[!UICONTROL Publicador y legal]**, escriba **[!UICONTROL Nombre del publicador]**, **[!UICONTROL URL de soporte técnico]**, **[!UICONTROL URL de política de privacidad]** y **[!UICONTROL URL de condiciones de servicio]**.
   - Para **[!UICONTROL Nombre del editor]**, escriba el nombre público que verificará como editor en el portal OpenAI.
   - Para **[!UICONTROL URL de soporte]**, ingrese la URL de una página de soporte o de contacto. No se acepta una dirección de correo electrónico.
   - La política de privacidad debe describir los datos que recopilan y utilizan su aplicación, autenticación, widget y análisis.
2. En **[!UICONTROL Iconos aprobados]**, seleccione **[!UICONTROL Elegir logotipo]** y, a continuación, **[!UICONTROL Elegir icono de composición]**, y elija un archivo PNG para cada uno.
3. Si su aplicación utiliza autenticación, abra **[!UICONTROL Registro de cliente de OAuth]** y elija cómo [!DNL ChatGPT] obtiene un cliente de OAuth. Elija solo una opción que admita su proveedor de identidad:
   - **[!UICONTROL Proporcionado]** - ha registrado un cliente para [!DNL ChatGPT]. Escriba su **[!UICONTROL ID de cliente registrado]**. No introduzca su ID de cliente IMS de Adobe.
   - **[!UICONTROL DCR]** - [!DNL ChatGPT] registra un cliente mediante el registro de cliente dinámico.
   - **[!UICONTROL CIMD]** - [!DNL ChatGPT] se identifica a sí mismo con un documento de metadatos de ID de cliente.

   [!DNL LLM Apps] nunca pide un secreto de cliente.
4. Si lo desea, abra **[!UICONTROL Detalles de envío adicionales]** e introduzca el texto del anuncio, el nombre y la versión del paquete, los detalles de compra, la URL de demostración alojada, los países compatibles y las notas de la versión. Si deja un campo en blanco, [!DNL LLM Apps] redacta el texto donde pueda. Todo lo que no pueda redactar aparecerá más adelante en **[!UICONTROL Antes de enviar]**.
5. Select **[!UICONTROL Guardar cambios]**.

![Configurar y preparar: editor y detalles legales, iconos aprobados y guardar cambios](/help/assets/guide-submission/submission-setup.png)

La preparación solo utiliza los detalles y los iconos que ha guardado.

>[!TIP]
>
>Los revisores de OpenAI necesitan un vídeo de demostración de su aplicación, idealmente grabado en [!DNL ChatGPT], en una dirección URL que puedan abrir. La grabación de prueba de [!DNL LLM Apps] es para sus propias comprobaciones y no reemplaza esta demostración. Registre la demostración, cárguela en una ubicación a la que los revisores puedan acceder e introduzca su URL en **[!UICONTROL URL de demostración alojada]** antes de preparar el paquete.

## Prepare el paquete

En **[!UICONTROL Preparar el paquete]**, compruebe **[!UICONTROL Preparación]**. **[!UICONTROL Listo para prepararse]** significa que los detalles guardados cumplen con los requisitos. De lo contrario, la sección enumera lo que falta, como un detalle requerido o una implementación de producción correcta.

1. Leer **[!UICONTROL Qué sucede cuando se prepara]**. [!DNL LLM Apps] crea el paquete y envía solicitudes de prueba a la aplicación implementada. Esto puede tardar varios minutos, y las solicitudes de prueba pueden aparecer en los análisis de la aplicación.
2. Select **[!UICONTROL Tengo entendido que esto llamará a mi aplicación implementada para preparar la evidencia de revisión.]** casilla de verificación
3. Select **[!UICONTROL Preparar paquete]**.

![Preparar el paquete: listo para prepararse, la casilla de verificación de confirmación y Preparar paquete](/help/assets/guide-submission/submission-prepare.png)

Mientras se ejecuta la preparación, el cuadro de diálogo muestra **[!UICONTROL Preparación en curso]**. [!DNL LLM Apps] usa su aplicación y sus detalles tal como estaban cuando seleccionó **[!UICONTROL Preparar paquete]**.

![Preparación en curso: barra de progreso y hora de inicio](/help/assets/guide-submission/submission-progress.png)

Puede cerrar el cuadro de diálogo y volver más tarde. La preparación continúa en segundo plano y la tarjeta de la página de la aplicación muestra **[!UICONTROL Preparando el paquete]** hasta que finalice. Si la preparación falla, se conservan los detalles guardados.

## Revisar los resultados

Cuando finalice la preparación, abra **[!UICONTROL Results]**. La parte superior de la sección resume el resultado. **[!UICONTROL La preparación necesita atención]** significa que [!DNL LLM Apps] creó un paquete de borrador pero encontró problemas que debe corregir primero, como vínculos legales de marcador de posición.

![Resultados: el resumen de la preparación, Descargar informe, Descargar paquete y Descargar grabación](/help/assets/guide-submission/submission-results.png)

- **[!UICONTROL Paquete e informe]** - seleccione **[!UICONTROL Descargar paquete]** para obtener el ZIP de envío y **[!UICONTROL Descargar informe]** para obtener el informe de preparación. **[!UICONTROL Descargar paquete]** solo está disponible cuando la preparación genera un paquete completo.
- **[!UICONTROL Revisar grabaciones]** - seleccionar **[!UICONTROL Descargar grabación]** y ver el vídeo para confirmar que la aplicación se comporta según lo previsto. Un vídeo puede incluir varios casos de prueba.
- **[!UICONTROL Casos de prueba]**: para cada caso de prueba, compruebe la solicitud que se envió y su estado. Abra **[!UICONTROL Comportamiento esperado]** para ver qué debe hacer la aplicación. En algunos casos de prueba, se solicitan cosas que la aplicación no admite. Para ello, la aplicación debe rechazar la solicitud sin llamar a ninguna acción.

![Casos de prueba: un caso de revisión con su solicitud, comportamiento esperado y estado registrado](/help/assets/guide-submission/submission-test-cases.png)

Las grabaciones provienen del entorno de prueba [!DNL LLM Apps]. No significan que [!DNL ChatGPT] haya verificado su aplicación o que OpenAI la haya aprobado.

**[!UICONTROL Antes de enviar]** enumera los detalles que aún debe confirmar o introducir, como la versión del paquete, si la aplicación incluye compras, la URL de demostración alojada, los países admitidos y las notas de la versión. Debajo de la lista, cada comprobación muestra **PASS**, **WARN** o **FAIL**. Expanda una comprobación para ver los detalles. Para corregir un detalle, selecciona **[!UICONTROL Actualizar detalles]**, guarda los cambios y vuelve a preparar el paquete.

![Antes de enviar: detalles restantes, detalles de actualización y comprobaciones del paquete](/help/assets/guide-submission/submission-before-submit.png)

Si cambia la aplicación o los detalles después de la preparación, **[!UICONTROL Results]** muestra **[!UICONTROL Aplicación o entradas cambiadas desde esta ejecución]**. Select **[!UICONTROL Prepárese]** de nuevo para crear un nuevo paquete a partir de la aplicación actual y los detalles. **[!UICONTROL Ejecutar historial]** enumera preparaciones anteriores. Abrir uno no cambia los detalles guardados.

## Enviar en el portal de OpenAI

Una vez completado el paquete, descárguelo y siga [Cargar y enviar el complemento](https://developers.openai.com/plugins/deploy/submission) en la documentación de OpenAI a:

1. Cargue el ZIP y corrija los problemas que encuentren las comprobaciones automáticas.
2. Conecte el servidor MCP y complete la verificación del dominio.
3. Introduzca la información de revisión, incluidos los detalles de inicio de sesión de los revisores si la aplicación requiere el inicio de sesión, y envíe la aplicación para su revisión.
4. Publique el complemento aprobado.

Para verificar su dominio:

1. Después de cargar el paquete, copie el token de desafío que muestra el portal OpenAI.
2. En [!DNL LLM Apps], abra **[!UICONTROL Configuración]** > **[!UICONTROL Envío]** de la aplicación.
3. En **[!UICONTROL Verificación del dominio]**, pegue el token en **[!UICONTROL token de desafío OpenAI]** y seleccione **[!UICONTROL Guardar]**.
4. [Implemente su aplicación](/help/guides/deploy-your-app.md) en Producción de nuevo. El token solo se publica después de la siguiente implementación.
5. Vuelva al portal de OpenAI y complete la verificación.

[!DNL LLM Apps] proporciona el token en `/.well-known/openai-apps-challenge` en el dominio de la aplicación, por lo que no es necesario que lo aloje usted mismo.

### Sugerencias para una revisión sin problemas

- **Compruebe la autenticación de cada acción.** Cuando el portal OpenAI analiza el servidor MCP, llama a cada acción. Si una acción está marcada como que requiere autenticación pero la llamada no se puede autenticar, el análisis falla. A continuación, debe corregir la aplicación, preparar un nuevo paquete y cargarlo de nuevo.
- **Dejar tiempo para la revisión.** Después de enviar, OpenAI revisa su aplicación antes de que pueda publicarla y envía comentarios por correo electrónico. Tenga en cuenta este tiempo cuando planifique la fecha de lanzamiento.
- **Cargar un nuevo paquete cuando cambien los detalles del anuncio.** Después de la publicación, [!DNL ChatGPT] recoge automáticamente los cambios realizados en el servidor MCP al volver a implementarlo. Los cambios en los detalles del listado u otros metadatos del paquete necesitan un nuevo paquete. Prepárelo de nuevo en [!DNL LLM Apps] y cárguelo en el portal OpenAI.

## Relacionado

- [Implemente la aplicación](/help/guides/deploy-your-app.md)
- [Pruebe su aplicación LLM como complemento de ChatGPT](/help/guides/test-in-chatgpt.md)
- [Configuración de extensiones de ChatGPT](/help/guides/chatgpt-extensions.md)
