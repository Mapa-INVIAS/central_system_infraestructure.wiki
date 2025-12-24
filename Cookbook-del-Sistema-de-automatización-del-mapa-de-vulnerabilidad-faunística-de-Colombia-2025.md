Bajo este **cookbook** se pretende que el usuario este en capacidad de crear, gestionar y activar el sistema de preprocesamiento del sistema INVIASVIVO el cual contiene el sistema de automatización del mapa de vulnerabilidad faunística de Colombia.

```mermaid
flowchart LR
    A[Instalar dependencias] --> B[Configurar APIs externas]
    B --> C[Preprocesamiento]
    C --> D[Orquestación de servicios]
    D --> E[Empaquetamiento de resultados]
    E --> F[Estado de inactividad]

    %% Subtareas
    A --> A1[Python3]
    A --> A2[Conda]
    A --> A3[Pip]

    B --> B1[Credenciales]
    B --> B2[Archivo seguro]
    B --> B3[Validación conexión]

    C --> C1[Contenedor insumos]
    C --> C2[Script generación]
    C --> C3[Logs activación]

    D --> D1[Contenedores paralelos]
    D --> D2[Kubernetes/Compose]
    D --> D3[Monitoreo métricas]

    E --> E1[Generar CSV/JSON/GeoTIFF]
    E --> E2[Comprimir resultados]
    E --> E3[Subir a servidor/cloud]

    F --> F1[Apagar contenedores]
    F --> F2[Liberar recursos nube]
    F --> F3[Watchdog próxima ejecución]

```

# 1. Introducción

## 1.1. Objetivo

## 1.2. Alcance

## 1.3.Usuarios


# 2. Arquitectura del sistema

## 2.1. Componentes principales

### 2.1.1. Generación de insumos

### 2.1.2. Intercomunicación con API's

### 2.1.3. Contenedores en la nube

### 2.1.4. Lenguajes científicos y web

### 2.1.5. Módulo de empaquetamiento


# 3. Recetas principales

## 3.1. Receta 1: Preparación del entorno

## 3.2. Receta 2: Activación del módulo de insumos

## 3.3. Receta 3: Procesamiento automático

## 3.4. Receta 4: Empaquetamiento y despliegue

## 3.5. Receta 5: Estado de inactividad


# 4. Buenas prácticas


# 5. Troubleshooting

