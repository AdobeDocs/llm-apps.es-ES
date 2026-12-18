---
title: Permisos para crear y administrar aplicaciones
description: Comprenda qué permisos de Cloud Manager, Admin Console y AEM necesita para crear y cambiar una aplicación LLM de Adobe y cómo una aplicación los hereda de su entorno de AEM.
source-git-commit: 8c5a0bafe724eba654d9104877c949ad9263904e
workflow-type: tm+mt
source-wordcount: '875'
ht-degree: 0%
---

# Permisos para crear y administrar aplicaciones {#permissions}

>[!IMPORTANT]
>
>LLM Apps está disponible para todos los clientes de AEM Sites Cloud Service para desarrollar y administrar sus propias aplicaciones. Una vez que comience la medición, cada invocación de la aplicación se contará en las solicitudes de contenido de AEM Sites del cliente. Adobe anunciará la tasa de medición y la fecha de inicio antes de que la medición entre en vigor.

**En esta guía:** Aprenda qué permisos necesita para crear y cambiar una aplicación, cómo obtenerlos y cómo vincular una aplicación más antigua a un entorno de AEM.

Cada aplicación con sus propios repositorios está vinculada a un programa de AEM y a un entorno de AEM. [!DNL LLM Apps] no tiene sus propias funciones de usuario: hereda quién puede administrar la aplicación desde ese programa y entorno, y desde su organización de Adobe en Admin Console.

Usted elige el programa y el entorno en el último paso del asistente para crear aplicaciones, en **[!UICONTROL ¿Quién puede administrar esta aplicación?]**. Ver [Escriba los detalles de la aplicación](/help/guides/create-app.md#app-details). La vinculación de la aplicación no cambia nada en el programa o entorno de AEM. [!DNL LLM Apps] solo usa el vínculo para decidir quién puede administrar la aplicación.

![Crear su aplicación LLM — Detalles de la aplicación con un programa AEM y un entorno AEM seleccionados (nombres enmascarados) en ¿Quién puede administrar esta aplicación?, descritos en rojo](/help/assets/guide-infrastructure/playground-app-details.png)

El programa y el entorno no se pueden cambiar una vez creada la aplicación.

## Aplicaciones de Playground {#playground-apps}

Las aplicaciones de patio, que son los hosts de Adobe, no necesitan los requisitos siguientes. Cuando cree uno, seguirá seleccionando un programa y un entorno de AEM, y podrá seleccionar cualquier entorno al que pueda acceder. Ver [Crear una aplicación de patio](/help/guides/create-app.md#playground).

## Aplicaciones con sus propios repositorios {#own-repositories}

Para crear una aplicación o hacer que **any** cambie a una existente, necesita los tres elementos siguientes en la organización de Adobe en la que inició sesión. Los cambios incluyen editar, implementar y eliminar la aplicación y cambiar sus acciones, variables, colaboradores, envío o código. Los administradores de Admin Console de su organización conceden este acceso.

1. **Administradores de AEM en el entorno de la aplicación.** Debe aparecer bajo **Usuarios** en el perfil de producto de Administradores de AEM para el nivel de Author o Publish del entorno seleccionado para la aplicación y poder acceder a su programa en [!DNL Cloud Manager]. El programa debe incluir AEM Sites o [!DNL Edge Delivery Services]. No se cuenta estar en la lista de **administradores** del perfil ni pertenecer a otro entorno del mismo programa.
1. **La función de desarrollador** en cualquier perfil de producto de su organización. No tiene que ser un perfil [!DNL App Builder]. Ser usuario o administrador de un perfil de producto, sin la función Desarrollador, no cuenta.
1. **Un derecho de [!DNL App Builder] activo** en su organización. Los administradores normalmente lo conceden agregándolo como usuario en un perfil de producto de [!DNL Adobe Developer App Builder].

### Obtener acceso {#grant-access}

Pida al administrador los requisitos que le faltan.

Una vez actualizado el acceso, vuelva a cargar [!DNL LLM Apps]. Es posible que los cambios en los permisos de AEM no se apliquen inmediatamente; si la aplicación sigue siendo de solo lectura, espere unos minutos y vuelva a cargar.

## Elija un entorno al crear una aplicación {#choose-environment}

La lista **[!UICONTROL Entorno de AEM]** en el asistente para crear aplicaciones solo muestra los entornos en los que cumple los tres requisitos. Si no aparece ningún entorno en la lista, el asistente informa de que no hay entornos aptos. Solicite a los administradores el acceso que falta e inténtelo de nuevo.

En el caso de las aplicaciones con sus propios repositorios, el programa de AEM es el programa del repositorio de acciones. No se puede cambiar en el último paso.

## Aplicaciones de solo lectura {#read-only}

Si puede abrir una aplicación pero le falta un requisito, la aplicación es de solo lectura. La página de la aplicación muestra una etiqueta **[!UICONTROL Solo lectura]** y los botones que cambian la aplicación no están disponibles. Pase el ratón sobre un botón o céntrelo para ver por qué.

Select usó la etiqueta **[!UICONTROL Solo lectura]** para abrir **[!UICONTROL Detalles de acceso]**. Enumera los requisitos que faltan. Envíe la lista a su administrador y vuelva a cargar la página después de actualizar el acceso.

Si **[!UICONTROL no pudimos comprobar su acceso.]** aparece en su lugar, la comprobación de acceso ha fallado, no sus permisos. Actualice la página para intentarlo de nuevo.

## Vincular una aplicación existente a un entorno de AEM {#link-existing-app}

Es posible que las aplicaciones con sus propios repositorios creados antes de este requisito no estén vinculadas a un entorno de AEM y que algunas tampoco lo estén a un programa. Nadie puede editar una aplicación de este tipo hasta que esté vinculada. En la lista de aplicaciones, estas muestran **[!UICONTROL Se requiere el entorno]** o **[!UICONTROL Se requiere el programa y el entorno]**. Al abrir una, se muestra la página de la aplicación **[!UICONTROL Vincular esta aplicación a un entorno de AEM]**.

Lo que seleccione dependerá de lo que ya tenga la aplicación:

- **La aplicación ya tiene un programa:** se muestra el **[!UICONTROL programa AEM]** y no se puede cambiar. Select usa el **[!UICONTROL entorno de AEM]** y luego selecciona **[!UICONTROL Vincular aplicación]**.
- **La aplicación no tiene:** seleccione el **[!UICONTROL programa de AEM]**, luego el **[!UICONTROL entorno de AEM]** y después seleccione **[!UICONTROL Vincular aplicación]**.

Solo se muestran los entornos donde puede vincular la aplicación. Para vincular una aplicación, necesita los requisitos 1 y 2 del entorno que seleccione. No necesita acceso de [!DNL App Builder]. Si no tiene la función **Desarrollador**, el banner lo indicará en lugar de mostrar los selectores.

La vinculación no cambia nada en el programa o entorno de AEM. Una vez guardado el vínculo, no se puede cambiar y los tres requisitos se aplican a cada cambio en la aplicación.
