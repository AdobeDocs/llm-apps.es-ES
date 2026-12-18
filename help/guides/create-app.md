---
title: Cree su aplicación
description: Cree una aplicación LLM de Adobe en el patio de recreo desde su sitio web o con sus propios repositorios añadidos a Cloud Manager.
source-git-commit: 62aaf04d1baea91a6df4cf052a05831007a739e0
workflow-type: tm+mt
source-wordcount: '2546'
ht-degree: 1%
---

# Cree su aplicación {#create-first-app}

>[!IMPORTANT]
>
>LLM Apps está disponible para todos los clientes de AEM Sites Cloud Service para desarrollar y administrar sus propias aplicaciones. Una vez que comience la medición, cada invocación de la aplicación se contará en las solicitudes de contenido de AEM Sites del cliente. Adobe anunciará la tasa de medición y la fecha de inicio antes de que la medición entre en vigor.

Una aplicación LLM necesita dos repositorios, uno para sus controladores de acciones y otro para sus widgets, además de los servicios que los ejecutan. Como se explica en la [descripción general](/help/overview/overview.md#key-concepts), un **controlador de acciones** realiza una tarea, como encontrar productos, mientras que un **widget** presenta el resultado como una experiencia interactiva en la conversación. [!DNL Adobe I/O Runtime] ejecuta los controladores implementados y [!DNL Edge Delivery Services] sirve los widgets.

**En esta guía:** Aprenda a elegir entre Playground y sus propios repositorios, y a crear la aplicación con cada opción. A continuación, pruebe la aplicación Playground o continúe con [Crear acciones](/help/guides/creating-actions.md) para una aplicación con sus propios repositorios.

## Elija cómo crear su aplicación {#choose-option}

Abra [Aplicaciones LLM de Adobe](https://experience.adobe.com/llm-apps). La página de bienvenida ofrece dos formas de crear una aplicación:

![Página de bienvenida — Crear aplicación LLM y Probar en el patio; los contornos rojos marcan ambas opciones](/help/assets/guide-infrastructure/create-options.png)

| | **[!UICONTROL Probar en el patio]** | **[!UICONTROL Crear aplicación LLM]** |
|---|---|---|
| Úselo para lo siguiente | Explore la experiencia en minutos con una aplicación lista para probar creada desde su sitio web. | Cree una aplicación en los repositorios que posee. |
| Usted proporciona | Un nombre de aplicación, la URL de su sitio web, un programa y entorno de AEM y una región de datos. | Se agregaron dos repositorios a [!DNL Cloud Manager], un nombre de aplicación, un entorno de AEM y una región de datos. También necesita [permisos en ese entorno](/help/guides/permissions.md#own-repositories). |
| Repositorios | Adobe los crea y aloja en [!DNL GitHub]. Puede invitar a colaboradores para que trabajen en ellos. | Sus repositorios, en [!DNL GitHub], [!DNL GitHub Enterprise], [!DNL GitLab], [!DNL Bitbucket] o [!DNL Azure DevOps]. |
| Acciones | Adobe analiza el sitio web, genera las acciones, las revisa e implementa la aplicación en Fase automáticamente, normalmente en 30-40 minutos. | Puede iniciar la generación de acciones desde la página de la aplicación o crear acciones usted mismo y, a continuación, revisarlas e implementarlas. |

La IU describe el patio como un entorno de zona protegida: el sitio web de producción, las aplicaciones y las configuraciones existentes no se cambian. Mover una aplicación de Playground a sus propios repositorios aún no está disponible. Ver [Mover a sus propios repositorios](#move-to-your-own-repositories).

## Crear una aplicación de entorno de pruebas {#playground}

1. En la página de bienvenida, seleccione **[!UICONTROL Probar en el patio]**. También puedes seleccionar **[!UICONTROL Crear una aplicación Playground]** en el menú que está junto a **Tu aplicación** en la página de una aplicación con tus propios repositorios.
1. Escriba **[!UICONTROL LLM App Name]**. Use un nombre que identifique la marca o experiencia, como *Frescopa Coffee*.
1. Escriba la **[!UICONTROL dirección URL del sitio web]** de un sitio web público que represente los productos, servicios o tareas del cliente de su marca, por ejemplo `https://frescopa.coffee/`. La plataforma analiza este sitio web para generar las acciones de la aplicación. Utilice un sitio web que esté autorizado a analizar.
1. En **[!UICONTROL ¿Quién puede administrar esta aplicación?]**, seleccione el **[!UICONTROL programa de AEM]** y el **[!UICONTROL entorno de AEM]** al que pertenece la aplicación. El programa y el entorno de AEM no se han modificado.
1. En la **[!UICONTROL región de datos de Application Insights]**, elija **[!UICONTROL Estados Unidos (EE.UU.)]** o **[!UICONTROL Europa (UE)]**.
1. Select **[!UICONTROL Crear aplicación]**.

![Cree su aplicación LLM — Detalles de la aplicación Playground con el nombre de la aplicación, la URL del sitio web, un programa de AEM seleccionado y el entorno de AEM (nombres enmascarados), y la región de datos; las marcas de contorno rojas ¿Quién puede administrar esta aplicación?](/help/assets/guide-infrastructure/playground-app-details.png)

>[!IMPORTANT]
>
>El programa de AEM, el entorno de AEM y la región de datos de Application Insights no se pueden cambiar una vez creada la aplicación. La región determina dónde se almacenan los datos de Application Insights de la aplicación.

Para salir sin crear la aplicación, selecciona **[!UICONTROL Cancelar]** y luego **[!UICONTROL Descartar]**.

### Espere a que el patio esté listo {#playground-setup}

La página de la aplicación muestra **[!UICONTROL Estamos configurando su área de reproducción]** con el escenario actual, desde la configuración del área de trabajo y la creación de las acciones hasta la creación del entorno de prueba. La instalación suele tardar entre 30 y 40 minutos. Puede salir de la página; la configuración continúa en segundo plano.

Durante la configuración, la plataforma:

1. Crea los repositorios de la aplicación y conecta el sitio del widget.
1. Analiza el sitio web e identifica las tareas del cliente para la aplicación.
1. Genera las acciones: metadatos, controladores con pruebas y widgets.
1. Revisa las acciones generadas e implementa la aplicación en Fase.

Si la instalación falla, lea el mensaje en **[!UICONTROL El programa de instalación no finalizó]** y seleccione **[!UICONTROL Reintentar]**. Si la página no puede comprobar el progreso, la instalación continúa en segundo plano; vuelva a seleccionar **[!UICONTROL Comprobar]**. Si la página muestra **[!UICONTROL Su aplicación no se implementó en Stage]**, [revise las acciones](/help/guides/creating-actions.md#review-generated-actions) y [implemente la aplicación](/help/guides/deploy-your-app.md) usted mismo.

>[!IMPORTANT]
>
>Los controladores generados utilizan datos de ejemplo representativos del sitio web. Playground no conecta su aplicación a las API de producción, el inventario en vivo, los servicios de pago o los sistemas de reserva.

### Uso del patio {#use-the-playground}

Una vez finalizada la instalación, la página de la aplicación muestra **Su ruta de acceso al inicio** y **Cómo usar el área de reproducción**:

![Página de la aplicación Playground: su ruta para el inicio, el vínculo del entorno de prueba, las acciones generadas con las vistas previas de los widgets y la implementación; los contornos rojos marcan Copiar URL, Administrar acciones e Implementar](/help/assets/guide-infrastructure/playground-home.png)

1. **Pruebe su aplicación y comparta el vínculo con sus compañeros de equipo.** Select **[!UICONTROL Copie la URL]** para copiar el vínculo **[!UICONTROL Entorno de prueba]**, la URL del servidor MCP de ensayo de la aplicación. Úsalo para probar la aplicación en [ChatGPT](/help/guides/test-in-chatgpt.md) o [Claude](/help/guides/test-in-claude.md), y compártela con tu equipo. Select **[!UICONTROL Consulte las directrices]** para obtener instrucciones sobre las pruebas.
1. **Compruebe las acciones y widgets que hemos creado para usted.** Cada tarjeta muestra una acción y una previsualización de su widget. Select **[!UICONTROL Administrar acciones]** para abrir las acciones, editarlas o agregar nuevas. Ver [Revisar las acciones generadas](/help/guides/creating-actions.md#review-generated-actions).
1. **Personalice su aplicación e implemente sus cambios.** Cambie la lógica empresarial en el repositorio del controlador o la interfaz de usuario en el repositorio de widgets y, a continuación, seleccione **[!UICONTROL Implementar]**. **[!UICONTROL Guía de personalización]** de Select para obtener ayuda. Ver [Personalizar un controlador generado](/help/guides/customize-handler.md) y [Personalizar un widget generado](/help/guides/widgets.md).

### Trabajar en los repositorios de Playground {#playground-repository-access}

Adobe aloja los repositorios de la aplicación Playground en [!DNL GitHub]. Para trabajar con ellos, abre **[!UICONTROL Configuración]** de la aplicación y luego **[!UICONTROL General]**. En **[!UICONTROL acceso al repositorio]**:

1. Escriba un **[!UICONTROL nombre de usuario de GitHub]**. Los colaboradores no tienen por qué pertenecer a su organización.
1. En **[!UICONTROL Acceso]**, seleccione **[!UICONTROL Puede editar]** o **[!UICONTROL Puede ver]**.
1. Select **[!UICONTROL Invitar]**.

![Configuración de la aplicación: sección del repositorio con nombres de repositorio enmascarados y acceso al repositorio con los controles de nombre de usuario, acceso e invitación de GitHub descritos](/help/assets/guide-infrastructure/playground-repository-access.png)

Cada invitación da acceso a ambos repositorios. Una aplicación puede tener hasta 10 colaboradores. En la sección **[!UICONTROL Repositorio]** anterior se enumeran los repositorios; no se pueden cambiar una vez creada la aplicación.

### Mover a sus propios repositorios {#move-to-your-own-repositories}

**Su ruta al inicio** continúa con **Migrar**, **Enviar a las plataformas** y **Activar**. La migración de una aplicación de Playground a sus propios repositorios aún no está disponible. Para pasar a los repositorios que posee ahora, [cree una aplicación con sus propios repositorios](#your-own-repositories); la plataforma sigue generando sus acciones a partir del sitio web. También puede ponerse en contacto con el Soporte técnico de AEM para obtener ayuda sobre cómo mover la aplicación.

## Creación de una aplicación con sus propios repositorios {#your-own-repositories}

En la página de bienvenida, seleccione **[!UICONTROL Crear aplicación LLM]**. También puedes seleccionar **[!UICONTROL Crear una nueva aplicación]** en el menú que hay junto a **Tu aplicación** en la página de una aplicación con tus propios repositorios. El asistente de **[!UICONTROL Crear tu aplicación LLM]** tiene tres pasos:

**Configuración de la infraestructura de acción → Configuración de la infraestructura del widget → Detalles de la aplicación.**

[!DNL LLM Apps] llega a sus repositorios a través de [!DNL Cloud Manager], usando su cuenta de Adobe. No instala una aplicación de [!DNL GitHub].

### Antes de empezar {#own-repositories-prerequisites}

- Los permisos para administrar aplicaciones en el entorno de AEM a los que pertenecerá la aplicación: acceso a su programa [!DNL Cloud Manager], la función **Desarrollador**, un derecho de [!DNL App Builder] y la pertenencia de **Administradores de AEM** al entorno. Ver [Permisos para crear y administrar aplicaciones](/help/guides/permissions.md).
- Dos repositorios en el mismo programa [!DNL Cloud Manager], uno para controladores de acciones y otro para widgets. Los repositorios vacíos están bien, incluido un repositorio que contiene solo el archivo LÉAME que su host de Git creó.
- Ambos repositorios [se agregaron a Cloud Manager](https://experienceleague.adobe.com/es/docs/experience-manager-cloud-manager/content/managing-code/external-repositories) como repositorios privados, con la propiedad validada y el estado **Listo**. [!DNL Cloud Manager] debe poder escribirles; un token de acceso de solo lectura no es suficiente.

Solo aparecen en la lista los repositorios que aloje usted mismo. No se admiten los repositorios hospedados por Adobe en [!DNL Cloud Manager].

#### El repositorio de widgets es un sitio de Edge Delivery Services. {#widget-repository-is-an-eds-site}

Los widgets se proporcionan desde un sitio [!DNL Edge Delivery Services] (EDS), y el repositorio de widgets contiene el código de ese sitio. Asegúrese de que el repositorio de widgets pertenece a un sitio EDS o lo hará. Existen dos formas de configurar una:

- **Cualquier proveedor de Git, con Traer su propio Git.** Cree el sitio EDS en [!DNL Cloud Manager] y vincúlelo a su repositorio con **Traer su propio Git**. [!DNL Cloud Manager] entonces sincroniza el código del repositorio con el sitio. Haga esto antes de iniciar el asistente. Ver [Trae tu propio Git](https://www.aem.live/developer/byo-git).
- **Repositorio de [!DNL GitHub], con sincronización de código de AEM.** Configure usted mismo el sitio EDS, como en el [tutorial de Edge Delivery Services](https://www.aem.live/developer/tutorial). El asistente le guiará a través de la instalación de AEM Code Sync y la comprobación de acceso después de validar el repositorio.

El paso del widget detecta qué caso se aplica. Consulte [Configurar la infraestructura de widgets](#set-up-the-widget-infrastructure).

>[!TIP]
>
>Incluso si su empresa ya tiene un sitio EDS, cree un sitio EDS independiente para los widgets de [!DNL LLM Apps].

>[!NOTE]
>
>Para un repositorio vacío, la validación escribe los archivos de proyecto iniciales. Elija los repositorios destinados a esta aplicación antes de seleccionar **[!UICONTROL Validar repositorio]**.

### Configuración de la infraestructura de acción

El repositorio de acciones contiene los controladores del lado del servidor y las pruebas que se ejecutan cuando una plataforma LLM invoca una acción.

1. En **[!UICONTROL programa de Cloud Manager]**, seleccione el programa que contiene el repositorio de acciones.
2. En **[!UICONTROL repositorio de Cloud Manager]**, seleccione el repositorio de acciones. Si falta, agréguelo en [!DNL Cloud Manager] con **[!UICONTROL Ir a Cloud Manager]** y, a continuación, actualice la lista.
3. Select **[!UICONTROL Validar repositorio]**. La validación inicializa un repositorio vacío con la plantilla de aplicaciones LLM de Adobe. Un repositorio existente debe contener un proyecto de acciones compatible.
4. Cuando aparezca **[!UICONTROL Repositorio validado]**, seleccione **[!UICONTROL Siguiente paso]**.

![Configuración de la infraestructura de acción: programa y repositorio de Cloud Manager seleccionados, con repositorio validado](/help/assets/guide-infrastructure/action-repository.png)

La plataforma inserta el código de acción generado en una rama de este repositorio. Si se selecciona **[!UICONTROL Marcar como revisado]**, se combinará la rama. Ver [Crear acciones](/help/guides/creating-actions.md).

### Configuración de la infraestructura de widgets {#set-up-the-widget-infrastructure}

Los widgets son respuestas visuales opcionales adjuntas a las acciones, como tarjetas de productos o formularios de reserva. Edge Delivery Services (EDS) les sirve desde un sitio que utiliza su repositorio de widgets.

1. En **[!UICONTROL Origen del widget]**, seleccione **[!UICONTROL Repositorio de widgets de Select manualmente]**.

   ![Configuración de la infraestructura de widgets — Origen del widget con el repositorio de widgets de Select manualmente](/help/assets/guide-infrastructure/widget-source.png)

2. El **[!UICONTROL programa Cloud Manager]** es el programa del repositorio de acciones y no se puede cambiar.
3. En **[!UICONTROL repositorio de Edge Delivery Services]**, seleccione el repositorio de widgets. No seleccione el repositorio de acciones.
4. Select **[!UICONTROL Validar repositorio]**. La validación inicializa un repositorio vacío con la plantilla de AEM. Un repositorio existente debe ser un proyecto EDS compatible.

Lo que sucede a continuación depende de dónde se aloje el repositorio de widgets.

#### Repositorio de widgets en otro proveedor (traiga su propio Git) {#widget-repository-byog}

Para un repositorio en [!DNL GitLab], [!DNL Bitbucket], [!DNL Azure DevOps] o [!DNL GitHub Enterprise], la validación encuentra el sitio EDS que [!DNL Cloud Manager] vincula al repositorio. El asistente muestra el sitio en **[!UICONTROL sitio Edge Delivery Services]**.

![Configuración de la infraestructura de widgets: se ha validado el repositorio de widgets y el sitio de Edge Delivery Services al que Cloud Manager lo sincroniza](/help/assets/guide-infrastructure/widget-repository.png)

[!DNL Cloud Manager] sincroniza el código del repositorio con ese sitio, por lo que no necesita Sincronización de código de AEM. Select **[!UICONTROL Siguiente paso]**.

Si la validación informa de que no hay ningún sitio vinculado, vincule el repositorio a un sitio EDS en [!DNL Cloud Manager] con **Traer su propio Git** y vuelva a validar. Ver [Trae tu propio Git](https://www.aem.live/developer/byo-git).

#### Repositorio de widgets en GitHub {#widget-repository-github}

Un repositorio de [!DNL GitHub] utiliza la sincronización de código de AEM para publicar su código. Después de la validación, el asistente muestra **[!UICONTROL Instalar sincronización de código de AEM]**. Utilice la misma cuenta de Adobe para [!DNL LLM Apps], el acceso al sitio de AEM y el acceso de escritura de DA.

##### Configuración del acceso al sitio de AEM {#aem-site-access}

**Nueva instalación:** Select **[!UICONTROL Instale AEM Code Sync]** y asígnele acceso al repositorio de widgets. Complete el asistente de instalación en la página de confirmación de la instalación para agregarse como administrador del sitio.

**Sitio EDS existente:** Mantenga su instalación de sincronización de código de AEM y confirme que cubre el repositorio de widgets seleccionado. Pida al administrador de un sitio existente que abra la Administración de usuarios de AEM en `https://tools.aem.live/tools/user-admin/index.html/?org=<org>&site=<site>` y agregue su cuenta de Adobe con el rol `admin`. No es necesario volver a instalar la sincronización de código.

Reemplace `<org>` y `<site>` con los nombres de su organización y sitio de AEM. El administrador del sitio puede confirmar estos valores.

##### Conceder acceso de escritura a DA {#da-write-access}

Tanto para los sitios nuevos como para los existentes, pida a un administrador de la organización de DA que:

1. Abra la configuración de DA en `https://da.live/config#/<org>/` y reemplace `<org>` por la organización de DA que almacena el contenido del sitio.
2. Abra la hoja **permisos**. Si no existe, seleccione **[!UICONTROL Agregar hoja]**, asígnele el nombre `permissions` y agregue los encabezados de columna **ruta**, **grupos** y **acciones**. También puede agregar una columna **comments** para describir cada regla.
3. Agregue una fila que conceda a su cuenta de Adobe acceso de escritura a todo el contenido del sitio: use la ruta de contenido del sitio en **ruta**, el correo electrónico de su cuenta de Adobe en **grupos** y `write` en **acciones**. Guarde la configuración.

   ![Hoja de permisos de DA que muestra cuentas de ejemplo en la columna de grupos y acceso de escritura en la columna de acciones](/help/assets/guide-infrastructure/da-write-permissions.png)

   La captura de pantalla utiliza cuentas ficticias. Reemplace `widget-author@example.com` por el correo electrónico de su cuenta de Adobe y utilice la ruta de contenido del sitio en lugar del ejemplo `/ + **` para toda la organización. La fila `CONFIG` es para administradores de configuración; no es necesario cambiarla para conceder acceso al contenido.

Los roles del sitio de AEM no conceden acceso de escritura a DA. No necesita acceso de escritura en toda la organización.

Para obtener más información sobre cómo configurar permisos de DA, consulte [Permisos y seguridad](https://www.aem.live/docs/ew/administering/permissions).

##### Validación de la configuración de AEM {#validate-aem-setup}

1. Vuelva a [!DNL LLM Apps] y seleccione **[!UICONTROL Validar configuración de AEM]**.
2. Cuando aparezca **[!UICONTROL Configuración de AEM verificada]**, seleccione **[!UICONTROL Siguiente paso]**.

Si la validación falla, sigue el mensaje para comprobar [acceso al sitio AEM](#aem-site-access) o [acceso de escritura DA](#da-write-access) y, a continuación, valida de nuevo.

>[!NOTE]
>
>El asistente marca **[!UICONTROL Usar Cloud Manager Edge Delivery Services]** como **[!UICONTROL Próximamente]** y no permite la selección. Utilice la opción manual widget-repositorio.

## Introducir detalles de la aplicación {#app-details}

El último paso del asistente es **[!UICONTROL Detalles de la aplicación]**.

1. Escriba **[!UICONTROL LLM App Name]**. Use un nombre que identifique la marca o experiencia, como *Frescopa Coffee*.
2. En **[!UICONTROL ¿Quién puede administrar esta aplicación?]**, el **[!UICONTROL programa de AEM]** es el programa de su repositorio de acciones. No se puede cambiar aquí.
3. En **[!UICONTROL Entorno de AEM]**, seleccione el entorno al que pertenece la aplicación. La aplicación hereda sus permisos de este entorno: las personas pueden administrar la aplicación si se enumeran en **[!UICONTROL Usuarios]** en el perfil de **Administradores de AEM** para Autor o Publicación de este entorno, y también tienen el rol de **Desarrollador** y acceso de [!DNL App Builder] en su organización. Solo se enumeran los entornos en los que cumpla estos requisitos. Ver [Permisos para crear y administrar aplicaciones](/help/guides/permissions.md).
4. En la **[!UICONTROL región de datos de Application Insights]**, elija **[!UICONTROL Estados Unidos (EE.UU.)]** o **[!UICONTROL Europa (UE)]**.
5. Select **[!UICONTROL Crear aplicación]**.

>[!IMPORTANT]
>
>El programa de AEM, el entorno de AEM y la región de datos de Application Insights no se pueden cambiar una vez creada la aplicación. La región determina dónde se almacenan los datos de Application Insights de la aplicación.

La vinculación de la aplicación no cambia nada en el programa o entorno de AEM.

Si no hay ningún programa de AEM disponible, solicite a su administrador acceso. Si la carga de los programas falla, seleccione **[!UICONTROL Reintentar cargar los programas]**. Si ningún entorno es elegible, pídale a sus administradores el acceso que falta descrito en [Permisos para crear y administrar aplicaciones](/help/guides/permissions.md#own-repositories).

El asistente abre la página de la aplicación después de crearla. Al crear la aplicación, **no** inicia la generación de acciones; iníciela desde la página de la aplicación.

Para comprobar los repositorios más adelante, abra **[!UICONTROL Configuración]** de la aplicación. La sección **[!UICONTROL Repositorio]** muestra el programa y el nombre de cada repositorio y, para un repositorio de widgets que usa Traer su propio Git, su sitio EDS y su origen. Los repositorios no se pueden cambiar una vez creada la aplicación.

![Configuración de la aplicación: sección del repositorio con la plantilla y los repositorios de Edge Delivery Services, incluidos el sitio vinculado y el origen](/help/assets/guide-infrastructure/settings-repositories.png)

Las aplicaciones creadas anteriormente con la aplicación de aplicaciones LLM de Adobe [!DNL GitHub] siguen trabajando con sus repositorios existentes.

## Próximos pasos

- **Aplicación de patio de recreo:** [pruébela](#use-the-playground) con el vínculo de prueba, luego [personaliza los controladores](/help/guides/customize-handler.md) y [widgets](/help/guides/widgets.md).
- **Aplicación con sus propios repositorios:** continúe con [Crear acciones](/help/guides/creating-actions.md) para analizar un sitio web o crear acciones usted mismo.

Para ver la relación entre los metadatos de acciones, los controladores, los widgets y el servidor MCP implementado, consulte [Cómo se conecta una aplicación](/help/guides/app-architecture.md).
