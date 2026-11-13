---
title: Configuración de infraestructura
description: Cree una aplicación LLM de Adobe con una infraestructura administrada de aplicaciones LLM o sus propios repositorios añadidos a Cloud Manager.
source-git-commit: 9b2ec369baba5d533088d2dd4adefcb80f5c9727
workflow-type: tm+mt
source-wordcount: '1947'
ht-degree: 1%
---

# Configuración de infraestructura {#create-first-app}

>[!IMPORTANT]
>
>LLM Apps está disponible para todos los clientes de AEM Sites Cloud Service para desarrollar y administrar sus propias aplicaciones. Una vez que comience la medición, cada invocación de la aplicación se contará en las solicitudes de contenido de AEM Sites del cliente. Adobe anunciará la tasa de medición y la fecha de inicio antes de que la medición entre en vigor.

La infraestructura es la base técnica de su aplicación: los repositorios que almacenan su código y los servicios que ejecutan sus controladores de acciones y entregan sus widgets a los usuarios.

Como se explica en la [descripción general](/help/overview/overview.md#key-concepts), un **controlador de acciones** realiza una tarea, como encontrar productos, mientras que un **widget** presenta el resultado como una experiencia interactiva en la conversación.

[!DNL LLM Apps] almacena el código fuente del controlador y el widget en dos repositorios independientes:

- **Repositorio de acciones**: contiene los controladores del lado del servidor y sus pruebas.
- **Repositorio de widgets**: contiene el código y los estilos para los widgets interactivos.

Por ejemplo, un controlador de búsqueda de productos recupera los productos coincidentes y su widget los muestra como tarjetas de producto. Los repositorios almacenan ese código; Adobe I/O Runtime ejecuta los controladores implementados y Edge Delivery Services sirve los widgets.

El asistente de configuración prepara estos repositorios y conecta los servicios que necesita su aplicación. Elija una de estas dos opciones:

- **[!DNL LLM Apps]infraestructura administrada** es la forma más rápida de empezar. Adobe crea y aloja los repositorios para los controladores de acciones y widgets, por lo que no es necesario que configure los repositorios usted mismo.
- **Sus propios repositorios** guardan el código de su aplicación en los repositorios que posee, agregados a [!DNL Cloud Manager]. Pueden alojarse en [!DNL GitHub], [!DNL GitHub Enterprise], [!DNL GitLab], [!DNL Bitbucket] o [!DNL Azure DevOps]. La plataforma inicializa los repositorios vacíos con los archivos de proyecto necesarios, por lo que no es necesario preparar previamente la acción o el código del widget.

**En esta guía:** Aprenda a elegir una opción de infraestructura y a crear su aplicación con el asistente de configuración. Después de la configuración, continúa [Creando acciones](/help/guides/creating-actions.md).

Al crear la aplicación, **no** inicia la generación de acciones. Inicie la generación de acciones por separado desde la página de la aplicación.

## Abra el asistente Crear aplicación

Abra [Aplicaciones LLM de Adobe](https://experience.adobe.com/llm-apps). En la página de bienvenida, seleccione **[!UICONTROL Comenzar]**. Si ya tiene una aplicación abierta, use el selector de aplicaciones y seleccione **[!UICONTROL Crear nueva aplicación]**.

El asistente de **[!UICONTROL Crear tu aplicación LLM]** comienza con **[!UICONTROL Introducción]**. Elija cómo configurar el entorno técnico.

![Cree su aplicación LLM — Empiece con Permítanos manejarla y use mi configuración de Cloud Manager; el contorno rojo marca la opción de repositorio propio](/help/assets/guide-infrastructure/setup-choice.png)

| Opción de infraestructura | Seleccione en el asistente | Lo que significa |
|---|---|---|
| **[!DNL LLM Apps]infraestructura administrada** | **[!UICONTROL Permítanos manejarlo]** | Adobe crea y administra los repositorios y los servicios conectados para la aplicación. El acceso al código está disponible bajo petición. |
| **Sus propios repositorios** | **[!UICONTROL Usar mi configuración de Cloud Manager]** | Selecciona dos repositorios agregados a [!DNL Cloud Manager]: uno para controladores de acciones y otro para widgets. La plataforma los inicializa si están vacíos. |

Ambas opciones admiten la generación automática de acciones más adelante. Ninguna de las opciones requiere que escriba las acciones manualmente.

## Usar la infraestructura administrada de [!DNL LLM Apps] {#adobe-managed-infrastructure}

Utilice esta opción para permitir que Adobe configure y administre los repositorios y los servicios conectados de su aplicación. No necesita crear repositorios ni instalar aplicaciones de [!DNL GitHub] usted mismo.

1. Seleccione **[!UICONTROL Permítanos manejarlo]**.
2. Seleccione **[!UICONTROL Siguiente paso]**.
3. [Detalles de la aplicación](#app-details) completos.
4. Seleccione **[!UICONTROL Crear aplicación]**.

La página de la aplicación muestra **[!UICONTROL Configurando la aplicación]** mientras Adobe prepara los repositorios y conecta el sitio del widget. La interfaz de usuario indica que la instalación suele tardar entre 1 y 2 minutos; las acciones, las pruebas y la implementación siguen sin estar disponibles hasta que la instalación esté lista.

![Configuración de la aplicación — Adobe está preparando la infraestructura de la aplicación](/help/assets/guide-infrastructure/provisioning.png)

Si la instalación falla, lea el error y seleccione **[!UICONTROL Reintentar]**. Si la página no puede comprobar el progreso, la instalación continúa en segundo plano; seleccione **[!UICONTROL Verificar de nuevo]** para volver a conectarse.

Cuando finalice la instalación, continúa con [Crear acciones](/help/guides/creating-actions.md).

## Uso de sus propios repositorios {#your-own-repositories}

Seleccione **[!UICONTROL Usar mi configuración de Cloud Manager]** y luego **[!UICONTROL Siguiente paso]**. Esta ruta tiene cuatro pasos de asistente:

**Introducción a → configuración de la infraestructura de acción → a la configuración de la infraestructura de widget → detalles de la aplicación.**

[!DNL LLM Apps] llega a sus repositorios a través de [!DNL Cloud Manager], usando su cuenta de Adobe. No instala una aplicación de [!DNL GitHub].

### Antes de empezar {#own-repositories-prerequisites}

- Acceso al programa [!DNL Cloud Manager] al que pertenecerá la aplicación.
- Dos repositorios, uno para controladores de acciones y otro para widgets. Los repositorios vacíos están bien, incluido un repositorio que contiene solo el archivo LÉAME que su host de Git creó.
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
3. Seleccione **[!UICONTROL Validar repositorio]**. La validación inicializa un repositorio vacío con la plantilla de aplicaciones LLM de Adobe. Un repositorio existente debe contener un proyecto de acciones compatible.
4. Cuando aparezca **[!UICONTROL Repositorio validado]**, seleccione **[!UICONTROL Siguiente paso]**.

![Configuración de la infraestructura de acción: programa y repositorio de Cloud Manager seleccionados, con repositorio validado](/help/assets/guide-infrastructure/action-repository.png)

La plataforma inserta el código de acción generado en una rama de este repositorio. Si se selecciona **[!UICONTROL Marcar como revisado]**, se combinará la rama. Ver [Crear acciones](/help/guides/creating-actions.md).

### Configuración de la infraestructura de widgets {#set-up-the-widget-infrastructure}

Los widgets son respuestas visuales opcionales adjuntas a las acciones, como tarjetas de productos o formularios de reserva. Edge Delivery Services (EDS) les sirve desde un sitio que utiliza su repositorio de widgets.

1. En **[!UICONTROL Origen del widget]**, seleccione **[!UICONTROL Seleccionar el repositorio del widget manualmente]**.

   ![Configuración de la infraestructura de widgets — Origen del widget con Seleccionar repositorio de widgets manualmente](/help/assets/guide-infrastructure/widget-source.png)

2. En **[!UICONTROL programa de Cloud Manager]**, seleccione el programa que contiene el repositorio de widgets. Puede diferir del programa del repositorio de acciones.
3. En **[!UICONTROL repositorio de Edge Delivery Services]**, seleccione el repositorio de widgets. No seleccione el repositorio de acciones.
4. Seleccione **[!UICONTROL Validar repositorio]**. La validación inicializa un repositorio vacío con la plantilla de AEM. Un repositorio existente debe ser un proyecto EDS compatible.

Lo que sucede a continuación depende de dónde se aloje el repositorio de widgets.

#### Repositorio de widgets en otro proveedor (traiga su propio Git) {#widget-repository-byog}

Para un repositorio en [!DNL GitLab], [!DNL Bitbucket], [!DNL Azure DevOps] o [!DNL GitHub Enterprise], la validación encuentra el sitio EDS que [!DNL Cloud Manager] vincula al repositorio. El asistente muestra el sitio en **[!UICONTROL sitio Edge Delivery Services]**.

![Configuración de la infraestructura de widgets: se ha validado el repositorio de widgets y el sitio de Edge Delivery Services al que Cloud Manager lo sincroniza](/help/assets/guide-infrastructure/widget-repository.png)

[!DNL Cloud Manager] sincroniza el código del repositorio con ese sitio, por lo que no necesita Sincronización de código de AEM. Seleccione **[!UICONTROL Siguiente paso]**.

Si la validación informa de que no hay ningún sitio vinculado, vincule el repositorio a un sitio EDS en [!DNL Cloud Manager] con **Traer su propio Git** y vuelva a validar. Ver [Trae tu propio Git](https://www.aem.live/developer/byo-git).

#### Repositorio de widgets en GitHub {#widget-repository-github}

Un repositorio de [!DNL GitHub] utiliza la sincronización de código de AEM para publicar su código. Después de la validación, el asistente muestra **[!UICONTROL Instalar sincronización de código de AEM]**. Utilice la misma cuenta de Adobe para [!DNL LLM Apps], el acceso al sitio de AEM y el acceso de escritura de DA.

##### Configuración del acceso al sitio de AEM {#aem-site-access}

**Nueva instalación:** Seleccione **[!UICONTROL Instalar sincronización de código de AEM]** y conceda acceso al repositorio de widgets. Complete el asistente de instalación en la página de confirmación de la instalación para agregarse como administrador del sitio.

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

Ambas opciones de infraestructura finalizan con **[!UICONTROL detalles de la aplicación]**.

![Detalles de la aplicación: se ha introducido el nombre de la aplicación LLM, el conjunto de programas de AEM del repositorio de Cloud Manager y la región de datos de Application Insights](/help/assets/guide-infrastructure/app-details.png)

1. Escriba **[!UICONTROL LLM App Name]**. Use un nombre que identifique la marca o experiencia, como *Frescopa Coffee*.
2. Seleccione el **[!UICONTROL programa de AEM]** al que pertenece la aplicación. Si sólo tiene acceso a un programa, el asistente lo selecciona automáticamente. Con sus propios repositorios, el programa es el programa del repositorio de acciones y no se puede cambiar aquí.
3. En la **[!UICONTROL región de datos de Application Insights]**, elija **[!UICONTROL Estados Unidos (EE.UU.)]** o **[!UICONTROL Europa (UE)]**.
4. Seleccione **[!UICONTROL Crear aplicación]**.

>[!IMPORTANT]
>
>La región de datos del programa AEM y Application Insights no se puede cambiar una vez creada la aplicación. La región determina dónde se almacenan los datos de Application Insights de la aplicación.

Si no hay ningún programa de AEM disponible, solicite a su administrador acceso. Si la carga de los programas falla, seleccione **[!UICONTROL Reintentar cargar los programas]**.

El asistente abre la página de la aplicación después de crearla. Con la infraestructura administrada de [!DNL LLM Apps], espere a que finalice la configuración de la infraestructura antes de continuar.

Para comprobar los repositorios más adelante, abra **[!UICONTROL Configuración]** de la aplicación. La sección **[!UICONTROL Repositorio]** muestra el programa y el nombre de cada repositorio y, para un repositorio de widgets que usa Traer su propio Git, su sitio EDS y su origen. Los repositorios no se pueden cambiar una vez creada la aplicación.

![Configuración de la aplicación: sección del repositorio con la plantilla y los repositorios de Edge Delivery Services, incluidos el sitio vinculado y el origen](/help/assets/guide-infrastructure/settings-repositories.png)

Las aplicaciones creadas anteriormente con la aplicación de aplicaciones LLM de Adobe [!DNL GitHub] siguen trabajando con sus repositorios existentes.

## Siguiente: crear las acciones

La aplicación ahora tiene su infraestructura, pero aún no se han generado acciones. Continúe con [Crear acciones](/help/guides/creating-actions.md) para analizar un sitio web o elegir la creación manual de acciones.

Para ver la relación entre los metadatos de acciones, los controladores, los widgets y el servidor MCP implementado, consulte [Cómo se conecta una aplicación](/help/guides/app-architecture.md).
