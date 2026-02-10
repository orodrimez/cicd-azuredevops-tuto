# Guía práctica: CI/CD con Azure DevOps y Azure App Service (.NET)

Este archivo documenta **paso a paso** cómo crear un flujo completo de **CI/CD en Azure DevOps** para desplegar una aplicación **.NET** en **Azure App Service**.

> La aplicación en sí no es importante.
> El objetivo es **documentar el proceso real de CI/CD**, los recursos involucrados y el flujo de trabajo.

---

## 🎯 Objetivo

* Crear un proyecto en Azure DevOps
* Subir código a Azure Repos
* Crear un pipeline de Integración Continua (CI)
* Crear un pipeline de Despliegue Continuo (CD)
* Desplegar automáticamente a Azure App Service
* Entender qué recursos se crean y cuáles generan costo

---

## 🧱 Prerrequisitos

Antes de comenzar necesitas:

* Cuenta de **Azure** activa
* **Azure DevOps Organization** creada
* **Git** instalado en tu máquina
* **.NET SDK 8** instalado
* Acceso al **Azure Portal**

---

## 🧩 Paso 1 – Crear proyecto en Azure DevOps

1. Entrar a [https://dev.azure.com](https://dev.azure.com)
2. Crear una **Organization** (si no existe)
3. Crear un **New Project** con la siguiente configuración:

   * **Name:** `SimpleApi`
   * **Visibility:** Private
   * **Version control:** Git
   * **Work item process:** Basic

Este proyecto contendrá el repositorio y los pipelines.

---

## 🧩 Paso 2 – Subir el código al repositorio de Azure DevOps

Desde la carpeta del proyecto local:

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://dev.azure.com/<ORG>/<PROJECT>/_git/<PROJECT>
git push -u origin main
```

A partir de este momento, **Azure DevOps es el dueño del repositorio**.

---

## 🧩 Paso 3 – Crear el Azure App Service

En **Azure Portal**:

1. Crear un nuevo recurso → **App Service**
2. Configurar:

   * **Publish:** Code
   * **Runtime stack:** .NET 8
   * **Operating System:** Windows
3. Crear o seleccionar un **App Service Plan**
4. Crear el recurso

> ⚠️ **El App Service Plan es el recurso que genera costo** en Azure.

---

## 🧩 Paso 4 – Crear la Service Connection en Azure DevOps

Esto permite que Azure DevOps pueda desplegar recursos en Azure.

1. Azure DevOps → **Project Settings**
2. **Service connections**
3. **New service connection**
4. Tipo: **Azure Resource Manager**
5. **Identity type:** App registration (automatic)
6. **Scope:** Subscription
7. **Service connection name:**

   ```
   azure-sc-simpleapi
   ```
8. Activar:

   * ✅ **Grant access permission to all pipelines**

---

## 🧩 Paso 5 – Crear el pipeline CI/CD

1. Azure DevOps → **Pipelines**
2. **New pipeline**
3. Seleccionar **Azure Repos Git**
4. Seleccionar el repositorio del proyecto
5. Usar un archivo `azure-pipelines.yml`

El pipeline se encarga de:

* Restaurar dependencias
* Compilar el proyecto
* Ejecutar pruebas
* Publicar la aplicación
* Desplegarla en Azure App Service

---

## 🔁 Flujo de trabajo final

1. Se realiza un `push` a la rama `main`
2. Azure DevOps ejecuta el pipeline de CI
3. Se genera un artefacto de despliegue
4. Se ejecuta el pipeline de CD
5. La aplicación se despliega automáticamente en Azure App Service

---

## 💰 Costos

* **Azure DevOps** (repositorios y pipelines básicos): **$0**
* **Azure App Service Plan:** genera costo mientras exista

---

## 🧹 Limpieza de recursos (evitar cargos)

Para eliminar todos los recursos creados:

1. Azure Portal
2. **Resource Groups**
3. Eliminar el Resource Group donde se creó el App Service

Esto elimina:

* App Service
* App Service Plan
* Recursos asociados

---

## 🏁 Resultado

* CI/CD funcional
* Deploy automático
* Proceso reproducible
* Documentación clara del flujo completo
