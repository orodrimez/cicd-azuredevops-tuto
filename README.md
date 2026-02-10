Azure DevOps CI/CD – Guía paso a paso (.NET + App Service)

Este repositorio documenta el proceso completo para crear un flujo CI/CD en Azure DevOps y desplegar una API .NET en Azure App Service, usando pipelines YAML.

La API es irrelevante; el objetivo es entender y reproducir el flujo.

🎯 Objetivo

Crear un proyecto en Azure DevOps

Subir código a Azure Repos

Configurar CI/CD con YAML

Desplegar automáticamente a Azure App Service (Windows)

Usar ZIP Deploy (forma correcta para Windows)

🧱 Prerrequisitos

Cuenta de Azure activa

Azure DevOps Organization creada

.NET SDK 8 instalado localmente

Azure CLI (opcional)

🧩 Paso 1 – Crear proyecto en Azure DevOps

Entrar a https://dev.azure.com

Crear Organization (si no existe)

Crear New Project

Name: SimpleApi

Visibility: Private

Version control: Git

Work item process: Basic

🧩 Paso 2 – Subir el código al repo

Desde el proyecto local:

git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://dev.azure.com/<ORG>/<PROJECT>/_git/<PROJECT>
git push -u origin main

🧩 Paso 3 – Crear App Service en Azure

En Azure Portal:

Create resource → App Service

Configuración:

Publish: Code

Runtime stack: .NET 8

Operating System: Windows

Crear o usar un App Service Plan

Crear el recurso

⚠️ El App Service Plan es lo que genera costo.

🧩 Paso 4 – Crear Service Connection en Azure DevOps

En Azure DevOps:

Project Settings

Service connections

New service connection

Tipo: Azure Resource Manager

Identity type: App registration (automatic)

Scope: Subscription

Name:

azure-sc-simpleapi


Marcar:

✅ Grant access permission to all pipelines

🧩 Paso 5 – Crear el pipeline YAML

En Azure DevOps:

Pipelines → New pipeline

Azure Repos Git

Seleccionar el repo

Existing YAML

Usar el archivo azure-pipelines.yml

📄 azure-pipelines.yml (CI + CD completo)

🧩 Paso 6 – Ejecutar el pipeline

Guardar el YAML

El pipeline se ejecuta automáticamente

Cada push a main:

Build

Publish

Deploy

🧠 Notas importantes

El deploy solo publica el .csproj especificado

ZIP Deploy es obligatorio para Windows App Service

Azure DevOps no cobra por repos ni pipelines básicos

El costo viene del App Service Plan

🧹 Limpieza (para evitar costos)

Para eliminar todo:

Azure Portal

Resource Groups

Eliminar el RG del App Service

🏁 Resultado final

CI/CD funcional

Deploy automático

Pipeline reproducible

Proceso documentado
