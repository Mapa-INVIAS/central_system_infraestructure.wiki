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

***

## 1.2. Alcance
Este Cookbook cubre el ciclo operativo completo del sistema en su versión 2025, desde la preparación del entorno de ejecución hasta la generación y empaquetamiento de resultados para su entrega/consumo institucional. Incluye: instalación de dependencias, configuración de credenciales y APIs externas, ejecución del preprocesamiento de insumos, orquestación de servicios/contendores para la ejecución automatizada, empaquetamiento de productos (formatos como CSV/JSON/GeoTIFF) y transición a estado de inactividad para liberar recursos y dejar el sistema en condiciones de una siguiente corrida programada. No aborda el análisis científico de interpretación del mapa (uso misional) ni reemplaza el Manual de Usuario institucional; su función es técnica–operativa. 


## 1.3.Usuarios
Se contemplan tres perfiles de usuario, con responsabilidades diferenciadas:

1. Usuario técnico OTIC / DevOps (Administrador del sistema): instala dependencias, gestiona credenciales, valida conectividad, controla despliegues (contenedores), monitorea ejecución y atiende incidentes.

2. Usuario técnico SIG / Analista de datos (Operador técnico): valida disponibilidad y consistencia de insumos, revisa productos intermedios y finales, verifica proyecciones/resoluciones y apoya la validación de resultados para entrega.

3. Usuario misional (Subdirección de Sostenibilidad / áreas ambientales): consume productos finales (mapas/capas) para análisis y toma de decisiones; no opera scripts ni administra infraestructura.

# 2. Arquitectura del sistema

## 2.1. Componentes principales
El Sistema de Automatización del Mapa de Vulnerabilidad Faunística del INVIAS se estructura a partir de un conjunto de componentes técnicos interconectados que permiten ejecutar de forma automatizada, reproducible y trazable el flujo completo de procesamiento, desde la adquisición de insumos hasta la generación y empaquetamiento de los productos finales. Estos componentes han sido diseñados bajo principios de modularidad, desacoplamiento y sostenibilidad institucional, facilitando su operación y mantenimiento dentro de la infraestructura tecnológica del INVIAS.
La organización por componentes permite identificar responsabilidades claras en cada etapa del pipeline, aislar fallos, validar resultados intermedios y realizar tareas de mantenimiento sin afectar el funcionamiento global del sistema.
### 2.1.1. Generación de insumos
Este componente es responsable de la adquisición, preparación y estandarización de los insumos ambientales y territoriales utilizados por el sistema. Incluye la descarga y construcción de variables a partir de fuentes externas, así como la organización de los archivos resultantes en una estructura de directorios definida por región y periodo de análisis.
La generación de insumos se ejecuta de manera automatizada y controlada, garantizando que los datos utilizados cumplan con las especificaciones técnicas requeridas en términos de formato, resolución espacial y sistema de referencia. Desde el punto de vista operativo, este componente constituye la base del pipeline, ya que cualquier inconsistencia en los insumos puede propagarse a las etapas posteriores del sistema. 
### 2.1.2. Intercomunicación con API's
El sistema interactúa con servicios externos mediante interfaces de programación (API’s) que permiten acceder a información ambiental, satelital y de soporte al procesamiento. Este componente gestiona la autenticación, la conectividad y la correcta comunicación con dichos servicios, utilizando mecanismos seguros de manejo de credenciales y control de permisos.
La intercomunicación con API’s se encuentra integrada al flujo automatizado, de modo que las consultas, exportaciones y descargas se ejecutan sin intervención manual, siempre que los accesos se encuentren correctamente configurados. El mantenimiento de este componente se centra en la verificación periódica de credenciales, la atención de cambios en los servicios externos y la gestión de restricciones de red o seguridad institucional.
### 2.1.3. Contenedores en la nube
El Sistema de Automatización del Mapa de Vulnerabilidad Faunística del INVIAS utiliza contenedores como mecanismo principal para asegurar la reproducibilidad del entorno de ejecución, la estabilidad del pipeline y la portabilidad del sistema entre diferentes infraestructuras institucionales. El uso de contenedores permite encapsular dependencias, versiones de librerías y configuraciones del sistema, reduciendo la variabilidad entre ejecuciones y facilitando las tareas de operación y mantenimiento.

Los contenedores se emplean principalmente en las etapas de preprocesamiento, procesamiento geoespacial y orquestación del flujo automatizado, permitiendo que cada componente del sistema se ejecute en un entorno controlado y consistente. Esta estrategia evita conflictos con otros servicios alojados en la infraestructura institucional y minimiza el impacto de actualizaciones del sistema operativo o de cambios en configuraciones globales del servidor.

Desde el punto de vista operativo, los contenedores se gestionan como unidades de ejecución temporales, que se activan durante las corridas del sistema y se detienen una vez finalizado el procesamiento. Este enfoque permite optimizar el uso de recursos computacionales, liberar memoria y capacidad de almacenamiento al finalizar cada ejecución y mantener el sistema en un estado de inactividad controlada cuando no se encuentra en operación.

La configuración de los contenedores incluye la definición explícita de versiones de Python, librerías geoespaciales y dependencias requeridas por el pipeline, así como la vinculación de volúmenes de almacenamiento para el acceso a insumos, productos intermedios y resultados finales. Esta vinculación garantiza que la información generada persista más allá del ciclo de vida del contenedor y que pueda ser auditada, respaldada o reutilizada en ejecuciones posteriores.

El uso de contenedores facilita además la ejecución del sistema tanto en entornos locales como en infraestructura en la nube o servidores institucionales, sin requerir modificaciones sustanciales del código. Esta flexibilidad resulta especialmente relevante para el mantenimiento del sistema, ya que permite replicar entornos de prueba, validar actualizaciones o atender incidencias sin afectar el entorno productivo.

La gestión de los contenedores se integra al flujo general del sistema y se encuentra documentada en el Cookbook, de modo que el personal técnico puede levantar, ejecutar y detener los servicios de forma controlada, siguiendo procedimientos estandarizados. Esta integración contribuye a la sostenibilidad del sistema y a su operación autónoma dentro del ecosistema tecnológico del INVIAS.
### 2.1.4. Lenguajes científicos y web
El Sistema de Automatización del Mapa de Vulnerabilidad Faunística del INVIAS se apoya en un conjunto de lenguajes y tecnologías seleccionados para cubrir de manera integrada las necesidades de procesamiento científico, automatización de flujos, orquestación del sistema y exposición de servicios, garantizando estabilidad, reproducibilidad y compatibilidad con la infraestructura institucional.

El lenguaje Python constituye el eje central del sistema y es utilizado para la automatización del pipeline, el procesamiento geoespacial, la gestión de insumos y productos, la interacción con servicios externos y la orquestación general de los flujos de ejecución. Python permite integrar de forma consistente las distintas etapas del sistema, facilitando el mantenimiento del código, el control de dependencias y la reproducibilidad de las ejecuciones a lo largo del tiempo.

Para la modelación probabilística, el sistema integra el uso de R, particularmente para la ejecución del modelo MaxEnt, aprovechando las capacidades del lenguaje y de sus paquetes especializados en análisis estadístico y modelación ecológica. La interacción entre Python y R se realiza de forma automatizada dentro del pipeline, de modo que el responsable de operación no requiere intervenir manualmente en la ejecución del modelo, siempre que los insumos y el entorno se encuentren correctamente configurados.

El sistema utiliza Java de manera indirecta como parte del entorno de ejecución requerido por MaxEnt, el cual depende de la máquina virtual de Java para su funcionamiento. Este componente no es operado directamente por el usuario, pero debe mantenerse disponible y actualizado en el entorno de ejecución para garantizar la correcta ejecución de la etapa de modelación.

En el ámbito de la orquestación y exposición del sistema, se emplea Django como framework web en Python, permitiendo estructurar el sistema como un servicio, gestionar configuraciones, controlar ejecuciones y facilitar la integración con otros componentes institucionales cuando se requiere. Django actúa como capa de soporte para la operación del sistema, sin reemplazar la lógica científica ni el procesamiento geoespacial subyacente.

Adicionalmente, el sistema incorpora lenguajes de consulta y scripting propios de los servicios externos utilizados, tales como los scripts de Google Earth Engine para la adquisición y preprocesamiento de información satelital. Estos scripts forman parte del flujo automatizado y se ejecutan bajo control del pipeline principal, manteniendo coherencia con las demás etapas del sistema.

La combinación de Python, R, Java (como dependencia de ejecución), Django y los lenguajes de scripting asociados a servicios geoespaciales externos permite que el sistema opere de manera integrada, modular y reproducible, cubriendo tanto las necesidades de análisis científico como las de automatización y operación institucional, sin introducir dependencias innecesarias o tecnologías ajenas al entorno del INVIAS.
### 2.1.5. Módulo de empaquetamiento
El módulo de empaquetamiento es responsable de consolidar los productos finales generados por el sistema y prepararlos para su entrega o consumo institucional. Este componente organiza los resultados por región y fecha de ejecución, genera exportables en formatos estandarizados y asegura que cada paquete incluya la información necesaria para su identificación y trazabilidad.

El empaquetamiento se ejecuta como parte del flujo automatizado y evita la sobrescritura de resultados históricos, permitiendo conservar un registro completo de las ejecuciones realizadas. Desde el punto de vista de mantenimiento y auditoría, este componente facilita la verificación de entregables, la comparación entre periodos y la recuperación de información ante eventuales fallos.

# 3. Recetas principales
La presente sección describe las recetas operativas del Sistema de Automatización del Mapa de Vulnerabilidad Faunística del INVIAS. Cada receta corresponde a una etapa funcional del pipeline y se encuentra alineada con la arquitectura modular del sistema, garantizando una ejecución reproducible, controlada y trazable.
Las recetas están diseñadas para ser ejecutadas por personal técnico autorizado, siguiendo un orden lógico que no debe alterarse, ya que cada etapa depende de los productos generados en la anterior.

## 3.1. Receta 1: Preparación del entorno
Esta receta tiene como objetivo dejar operativo el entorno de ejecución del sistema, asegurando que las dependencias, librerías y configuraciones necesarias se encuentren correctamente instaladas y aisladas del resto de la infraestructura institucional.

El sistema utiliza Python como lenguaje base, con entornos virtuales administrados mediante Conda, lo que permite controlar versiones y evitar conflictos entre dependencias.

**Pasos operativos**
1. Verificar que Conda se encuentre instalado y accesible desde la línea de comandos.

2. Ubicarse en el directorio raíz del proyecto.

3. Crear el entorno virtual a partir del archivo de definición.

Comandos asociados (según README)
conda env create -f environment.yml
4. Activar el entorno creado.

conda activate invias_env
5. Verificar que las dependencias principales se encuentren disponibles.

python --version
pip list
Esta receta debe ejecutarse una sola vez por entorno o repetirse únicamente cuando se realicen cambios controlados en las dependencias del sistema.
## 3.2. Receta 2: Activación del módulo de insumos
Esta receta permite configurar los accesos a los servicios externos utilizados por el sistema, particularmente aquellos relacionados con la adquisición y preprocesamiento de información ambiental y satelital.

El sistema gestiona las credenciales mediante archivos de configuración y variables de entorno, evitando su exposición directa en el código fuente.

**Pasos operativos**
1. Verificar la existencia de los archivos de credenciales requeridos.

2. Confirmar que las rutas definidas en los archivos de configuración correspondan al entorno local o institucional.

3. Validar permisos de lectura sobre los archivos de credenciales.

4. Probar conectividad con los servicios externos antes de iniciar el procesamiento.

Cuando el sistema se ejecuta sobre infraestructura institucional, estos accesos deben estar alineados con las políticas de seguridad y red definidas por la OTIC del INVIAS.
## 3.3. Receta 3: Procesamiento automático
Esta receta corresponde a la ejecución del módulo encargado de la generación y preparación de insumos ambientales y territoriales. Incluye la descarga de información, su estandarización espacial y la organización de los archivos resultantes.

La ejecución de esta receta produce insumos que no deben modificarse manualmente, ya que constituyen la base de trazabilidad del sistema.

**Pasos operativos**
1. Confirmar que el entorno virtual se encuentre activo.

2. Verificar que las carpetas de trabajo estén creadas y accesibles.

3. Ejecutar el script de generación de insumos correspondiente.

(el nombre del script puede variar según la estructura del repositorio, pero se ejecuta siempre desde el entorno activo)

python manage.py runserver
o, cuando se ejecuta como proceso batch:

python scripts/generate_inputs.py
4. Verificar la generación de archivos en el directorio de insumos.

5. Revisar los logs asociados a la ejecución.
## 3.4. Receta 4: Empaquetamiento y despliegue
Esta receta ejecuta el núcleo del pipeline, integrando el procesamiento geoespacial, la preparación de variables ambientales y la modelación probabilística de la vulnerabilidad faunística.

La ejecución se realiza de forma secuencial y automatizada, siguiendo el flujo definido en el Cookbook.

**Pasos operativos**
1. Validar que los insumos requeridos estén completos.

2. Levantar los servicios o contenedores necesarios (si aplica).

3. Ejecutar el flujo principal de procesamiento.

Ejemplo de ejecución típica:

python scripts/run_pipeline.py
Durante esta etapa se generan productos intermedios que permiten verificar el correcto avance del sistema antes de la generación de resultados finales.


## 3.5. Receta 5: Estado de inactividad
Esta receta consolida los productos finales generados por el sistema y los organiza para su entrega o consumo institucional. El empaquetamiento se realiza por región y fecha de ejecución, garantizando trazabilidad y control de versiones.

**Pasos operativos**
1. Verificar que el procesamiento haya finalizado sin errores críticos.

2. Ejecutar el módulo de empaquetamiento.

python scripts/package_results.py
3. Confirmar la creación del paquete final en el directorio de salida.

4. Validar integridad y contenido del paquete generado.

## 3.6. Receta 6 – Estado de inactividad
Esta receta permite dejar el sistema en un estado controlado de inactividad, liberando recursos y asegurando que el entorno quede preparado para futuras ejecuciones.

**Pasos operativos**
1. Detener servicios o contenedores activos.

2. Limpiar archivos temporales definidos por política.

3. Conservar logs, insumos y productos finales.

4. Registrar la ejecución en la bitácora correspondiente.

# 4. Buenas prácticas
La operación del Sistema de Automatización del Mapa de Vulnerabilidad Faunística del INVIAS debe realizarse bajo un conjunto de buenas prácticas orientadas a garantizar la estabilidad del pipeline, la trazabilidad de los resultados, la reproducibilidad de las ejecuciones y la sostenibilidad del sistema dentro de la infraestructura institucional. Estas prácticas no introducen nuevas reglas operativas, sino que formalizan comportamientos esperados durante la ejecución y mantenimiento del sistema.

Una de las prácticas fundamentales es la ejecución por corridas controladas, entendidas como procesos completos que abarcan desde la generación de insumos hasta el empaquetamiento de resultados. Cada corrida debe estar claramente identificada por región y periodo de análisis, evitando la sobrescritura de insumos, productos intermedios o resultados finales. Esta práctica facilita la comparación entre periodos, la auditoría técnica y la recuperación de información ante fallos.

El sistema debe operarse siempre dentro de un entorno aislado y reproducible, utilizando los mecanismos definidos para la gestión de dependencias. La instalación o actualización de librerías fuera del entorno controlado del sistema no es una práctica recomendada, ya que puede introducir inconsistencias difíciles de diagnosticar. Cualquier cambio en las dependencias debe realizarse de manera planificada, documentada y preferiblemente validada en un entorno de prueba antes de aplicarse en el entorno operativo.

La gestión segura de credenciales y accesos constituye otra buena práctica esencial. Las credenciales utilizadas para interactuar con servicios externos no deben almacenarse directamente en el código fuente ni compartirse en repositorios públicos. Su manejo debe realizarse a través de archivos protegidos o variables de entorno, con permisos restringidos, y su vigencia debe verificarse antes de cada ejecución programada del sistema.

Durante la ejecución del pipeline, se recomienda mantener un monitoreo básico de recursos computacionales, especialmente en procesos de gran escala o cuando se procesan múltiples regiones. La observación de consumo de memoria, espacio en disco y tiempos de ejecución permite anticipar problemas de capacidad y ajustar la operación antes de que se presenten fallos críticos. Esta práctica es particularmente relevante en entornos compartidos dentro de la infraestructura institucional.

Otra buena práctica consiste en evitar modificaciones manuales sobre los productos intermedios o finales generados por el sistema. Cualquier corrección, ajuste o regeneración de resultados debe realizarse mediante una nueva ejecución controlada del pipeline, preservando así la trazabilidad y la coherencia metodológica. La edición manual de archivos rompe el principio de reproducibilidad y dificulta los procesos de auditoría y supervisión.

La revisión sistemática de logs y registros de ejecución es una práctica recomendada incluso cuando las corridas finalizan sin errores críticos. Advertencias recurrentes, tiempos de ejecución atípicos o mensajes no bloqueantes pueden ser indicadores tempranos de problemas que, si no se atienden, podrían escalar en ejecuciones posteriores. El análisis periódico de estos registros fortalece el mantenimiento preventivo del sistema.

Finalmente, se recomienda documentar cada ejecución mediante una bitácora de operación, registrando información mínima como fecha, región procesada, responsable, estado de la corrida y observaciones relevantes. Esta documentación no solo apoya la trazabilidad técnica, sino que también facilita la comunicación entre equipos, la elaboración de informes y la atención de requerimientos de supervisión institucional.

# 5. Troubleshooting
La presente sección describe los problemas más comunes que pueden presentarse durante la operación del Sistema de Automatización del Mapa de Vulnerabilidad Faunística del INVIAS, junto con las causas probables y las acciones recomendadas para su resolución. El objetivo de este apartado es facilitar una atención rápida de incidencias, reducir tiempos de indisponibilidad y evitar reprocesamientos innecesarios.

Las situaciones aquí descritas corresponden a escenarios observables durante la ejecución real del sistema y se encuentran alineadas con el flujo documentado en el Cookbook y con las prácticas de mantenimiento definidas para la infraestructura institucional.

## 5.1. Problemas de autenticación o acceso a servicios externos
**Síntomas comunes**

* Errores de autenticación al iniciar la ejecución.

* Fallas en la descarga de insumos desde servicios externos.

* Mensajes asociados a permisos insuficientes o credenciales inválidas.

**Causas probables**

* Credenciales vencidas o revocadas.

* Rutas incorrectas a archivos de credenciales.

* Cambios en políticas de seguridad o red institucional.

* Restricciones de acceso por VPN o firewall.

**Acciones recomendadas**

* Verificar la vigencia y permisos de las credenciales configuradas.

* Confirmar que las rutas a archivos de autenticación estén correctamente definidas en el entorno.

* Validar conectividad a los servicios externos desde el entorno de ejecución.

* Coordinar con la OTIC la revisión de restricciones de red cuando aplique.

* Reintentar la ejecución únicamente de la etapa afectada una vez corregido el acceso.

## 5.2. Fallas durante la generación o descarga de insumos
**Síntomas comunes**

* Archivos incompletos o ausentes en el directorio de insumos.

* Interrupciones durante la descarga de información.

* Tiempos de espera excedidos.

**Causas probables**

* Inestabilidad en la conexión a los servicios externos.

* Límites de cuota o restricciones temporales del servicio.

* Ejecuciones simultáneas que superan la capacidad del entorno.

* Problemas de escritura en el sistema de archivos.

**Acciones recomendadas**

* Revisar los logs de la etapa de generación de insumos para identificar el punto de falla.

* Reintentar la descarga de los insumos afectados.

* Dividir la ejecución por regiones o periodos cuando el volumen de datos sea elevado.

* Verificar permisos de escritura y espacio disponible en disco.

* Evitar modificar manualmente los insumos parciales; regenerarlos mediante reejecución controlada.

## 5.3. Errores en el procesamiento geoespacial
**Síntomas comunes**

* Fallos durante rasterización, cálculo de distancias o generación de mosaicos.

* Mensajes relacionados con memoria insuficiente o archivos no legibles.

* Inconsistencias en dimensiones o alineación espacial de capas.

**Causas probables**

* Insuficiencia de memoria RAM o espacio en disco.

* Insumos con sistemas de referencia espacial inconsistentes.

* Archivos de entrada corruptos o incompletos.

* Conflictos entre versiones de librerías geoespaciales.

**Acciones recomendadas**

* Verificar disponibilidad de recursos computacionales antes de reejecutar.

* Validar que todos los insumos compartan el sistema de referencia esperado.

* Revisar la integridad de los archivos de entrada.

* Confirmar que el entorno de ejecución corresponda a la versión estable del sistema.

* Reejecutar únicamente la etapa afectada cuando sea posible.

## 5.4. Problemas en la etapa de modelación probabilística
**Síntomas comunes**

* La ejecución de la modelación no inicia o se interrumpe.

* Errores asociados a paquetes de R o dependencias de Java.

* Ausencia de resultados esperados tras la etapa de modelación.

**Causas probables**

* Entorno de R incompleto o mal configurado.

* Dependencias requeridas por MaxEnt no disponibles.

* Rutas incorrectas a insumos preparados para la modelación.

* Incompatibilidades entre versiones de software.

**Acciones recomendadas**

* Verificar que R y los paquetes requeridos estén correctamente instalados.

* Confirmar la disponibilidad del entorno de Java requerido por MaxEnt.

* Validar la estructura de carpetas y la existencia de los insumos de entrada.

* Revisar logs específicos de la etapa de modelación para identificar la causa exacta.

* Evitar ajustes manuales sobre el modelo; corregir el entorno y reejecutar.

## 5.5. Productos finales incompletos o ausentes
**Síntomas comunes**

* El paquete final no contiene todos los archivos esperados.

* Resultados faltantes para una región o periodo específico.

* Inconsistencias entre productos intermedios y finales.

**Causas probables**

* Fallos parciales en etapas previas del pipeline.

* Rutas incorrectas definidas en el módulo de empaquetamiento.

* Interrupción del proceso antes de finalizar la generación de resultados.

**Acciones recomendadas**

* Verificar que todas las etapas del pipeline se hayan ejecutado correctamente.

* Revisar logs del módulo de empaquetamiento.

* Confirmar que el empaquetador apunte a los directorios correctos.

* Regenerar el paquete final una vez corregida la causa raíz.

* No editar manualmente el contenido del paquete final.

## 5.6. Degradación progresiva del rendimiento
**Síntomas comunes**

* Incremento significativo en los tiempos de ejecución.

* Mayor consumo de recursos respecto a corridas anteriores.

* Fallas recurrentes en procesos que antes se ejecutaban correctamente.

**Causas probables**

* Acumulación de archivos temporales o productos intermedios.

* Cambios no documentados en el entorno de ejecución.

* Actualizaciones automáticas del sistema operativo o dependencias.

* Incremento del volumen de datos procesados.

**Acciones recomendadas**

* Revisar y limpiar archivos temporales según las políticas definidas.

* Verificar que el entorno de ejecución no haya sido modificado.

* Comparar recursos disponibles frente a corridas previas.

* Ajustar la planificación de ejecuciones o el dimensionamiento de recursos.

## 5.7. Incidencias relacionadas con infraestructura institucional
**Síntomas comunes**

* Imposibilidad de conexión a servicios externos.

* Bloqueos inesperados durante la ejecución.

* Cambios en el comportamiento del sistema sin modificaciones aparentes.

**Causas probables**

* Restricciones de red, firewall o VPN.

* Cambios en políticas de seguridad institucional.

* Mantenimientos programados de infraestructura.

**Acciones recomendadas**

* Verificar el estado de la red institucional.

* Coordinar con OTIC la validación de accesos y restricciones.

* Documentar el incidente y, si es necesario, reprogramar la ejecución.

* Evitar ejecuciones forzadas en condiciones de infraestructura inestable.