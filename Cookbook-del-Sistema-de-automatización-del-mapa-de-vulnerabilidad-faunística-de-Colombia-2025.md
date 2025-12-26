Bajo este **cookbook** se pretende que el usuario este en capacidad de crear, gestionar y activar el sistema de preprocesamiento del sistema INVIASVIVO el cual contiene el sistema de automatización del mapa de vulnerabilidad faunística de Colombia.

```mermaid
gantt
    title Cookbook del Sistema de Automatización
    dateFormat  YYYY-MM-DD
    axisFormat  %d/%m

    section Preparación
    Instalar dependencias       :done,    des1, 2025-01-01, 5d
    Configurar APIs externas    :active,  des2, 2025-01-06, 3d

    section Procesamiento
    Preprocesamiento            :des3, 2025-01-09, 4d
    Orquestación de servicios   :des4, 2025-01-13, 5d

    section Resultados
    Empaquetamiento de datos    :des5, 2025-01-18, 3d
    Subida a servidor/cloud     :des6, 2025-01-21, 2d

    section Finalización
    Estado de inactividad       :des7, 2025-01-23, 2d
```

# 1. Introducción

El sistema de automatización del mapa de vulnerabilidad se encuentra constituido por herramientas de proceso que reducen la intervención humana para la activación procesos. La fuentes de información (insumos base), son dependientes de sistemas externos evitando costos en el mantenimiento de servidores, no obstante si puede verse como una debilidad futura en caso que la entidad toma la decisiones de realizar modificaciones a su infraestructura (cambio dell endpoin), como en caso que entre en estado de mantenimiento. Esto afecta directamente al desarrollo de procesos y resultados. 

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

```mermaid
flowchart LR
    subgraph Prep[Preparación]
        A1[Instalar Python3]
        A2[Instalar Docker]
        A3[Instalar Node.js]
        A4[Configurar APIs externas]
    end

    subgraph Proc[Procesamiento]
        B1[Preprocesamiento]
        B2[Orquestación de servicios]
    end

    subgraph Res[Resultados]
        C1[Empaquetamiento de datos]
        C2[Subida a servidor/cloud]
    end

    subgraph Fin[Finalización]
        D1[Estado de inactividad]
    end

    %% Flujo de dependencias
    A1 --> A4
    A2 --> A4
    A3 --> A4
    A4 --> B1
    B1 --> B2
    B2 --> C1
    C1 --> C2
    C2 --> D1

```

## 1.1. Objetivo

Establecer una guía operativa que permita al personal técnico del INVIAS crear, gestionar y activar el sistema de preprocesamiento del entorno INVIASVIVO, incluyendo el módulo de automatización del mapa de vulnerabilidad faunística de Colombia, garantizando condiciones mínimas de reproducibilidad, trazabilidad y estabilidad del flujo. El Cookbook organiza las actividades en etapas (preparación, configuración de APIs, preprocesamiento, orquestación, empaquetamiento y estado de inactividad) para reducir la intervención humana y facilitar la operación periódica del sistema. 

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

