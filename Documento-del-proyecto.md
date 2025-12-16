
# Documentación del Proyecto: Hub de Estadísticas de Baloncesto

## Índice del Documento

1.  [Indicadores del Proyecto](#1-indicadores-del-proyecto)
2.  [Integración con Otros Equipos](#2-integración-con-otros-equipos)
3.  [Resumen Ejecutivo](#3-resumen-ejecutivo-800-palabras-aproximadamente)
4.  [Descripción del Sistema](#4-descripción-del-sistema-1500-palabras-aproximadamente)
    * 4.1. [Visión Funcional](#41-visión-funcional)
    * 4.2. [Visión Arquitectónica y Componentes](#42-visión-arquitectónica-y-componentes)
    * 4.3. [Cambios Explícitos Desarrollados](#43-cambios-desarrollados-en-el-proyecto-explicitación)
5.  [Visión Global del Proceso de Desarrollo](#5-visión-global-del-proceso-de-desarrollo)
    * 5.1. [Metodología y Estrategia de Ramificación: EGC Flow](#51-metodología-y-estrategia-de-ramificación-egc-flow)
    * 5.2. [Integración Continua (CI) con GitHub Actions](#52-integración-continua-ci-con-github-actions)
    * 5.3. [Despliegue Continuo (CD) y Gestión de Releases](#53-despliegue-continuo-cd-y-gestión-de-releases)
    * 5.4. [Ciclo de Vida de un Cambio](#54-ciclo-de-vida-de-un-cambio)
6.  [Entorno de Desarrollo](#6-entorno-de-desarrollo)
    * 6.1. [Especificaciones Técnicas](#61-especificaciones-técnicas)
    * 6.2. [Pasos para la Instalación y Configuración Completa](#62-pasos-para-la-instalación-y-configuración-completa)
7.  [Ejercicio de Propuesta de Cambio](#7-ejercicio-de-propuesta-de-cambio-añadir-el-campo-de-licencia)
8.  [Conclusiones y Trabajo Futuro](#8-conclusiones-y-trabajo-futuro)
    * 8.1. [Conclusiones](#81-conclusiones)
    * 8.2. [Trabajo Futuro](#82-trabajo-futuro)

---

## 1. Indicadores del proyecto

(_debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces_)

| Miembro del equipo | Horas | Commits | LoC | Test | Issues | Work Item | Dificultad |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| [Masa Calderon, Alfonso](https://github.com/Fonx95) | 47 | 10 | 985 | 5 | 5 | WI-Viewing minor edit history | H |
| [Alcaraz Zambrano, Manuel](https://github.com/) | - | - | - | - | - | - | - |
| [García León, Guillermo](https://github.com/) | - | - | - | - | - | - | - |
| [Esoinosa Elías, Emilio](https://github.com/) | - | - | - | - | - | - | - |
| [Molins López, Alexis](https://github.com/) | - | - | - | - | - | - | - |
| **TOTAL** | - | - | - | - | - | | H (2)/M(2)/L(2) |

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma:

- Horas: número de horas empleadas en el proyecto
- Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
- LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
- Test: solo contar los test realizados por el equipo nuevos
- Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
- Work Item: principal WI del que se ha hecho cargo el miembro del proyecto
- Dificultad: señalar el grado de dificultad en cada caso. Además, en los totales, poner cuántos se han hecho de cada grado de dificultad entre paréntesis.

## 2. Integración con otros equipos

No nos hemos integrado con ningún equipo

## 3. Resumen ejecutivo (800 palabras aproximadamente)

ACBHUB es una plataforma web desarrollada por el equipo de AcbHub que funciona como un repositorio de modelos de datos que recoge estadísticas de baloncesto orientado a la ACB. Estos modelos son ficheros csv con información real de partidos con la anotación de los miembros del equipo, pases, asistencias...

Este sistema se fundamenta en una **arquitectura moderna en Python**, utilizando el microframework **Flask** para la lógica *backend* y **MariaDB** para la capa de persistencia. La calidad del código se asegura mediante un proceso de **Integración Continua (CI)** implementado con **GitHub Actions**, que replica el entorno de producción (incluyendo la base de datos) para la detección temprana de regresiones. El desarrollo sigue prácticas estándar de la industria, empleando ramificación Git para la gestión de características, lo que facilita la futura adopción de pipelines de **Despliegue Continuo (CD)**.

## 4. Descripción del sistema (1.500 palabras aproximadamente)

El sistema desarrollado opera como un *hub* centralizado de ficheros de datos estadísticos. Su objetivo principal es ofrecer un repositorio robusto y accesible para la **gestión, visualización y distribución de estadísticas sobre partidos de la liga ACB y otras ligas de baloncesto**.

### 4.1. Visión Funcional

Desde la perspectiva del usuario, el sistema se articula en torno a la gestión de *DataSets* (conjuntos de datos).

**A. Gestión y Creación de DataSets:**
El flujo comienza con la creación de nuevos *DataSets*. El usuario autenticado puede iniciar un proceso de carga de datos donde:
* Se define la metadata principal del *DataSet* (Título, Descripción, Tags y Liga).
* Se cargan los ficheros de datos. El sistema trata estos ficheros como componentes individuales (`BasketModel`), aunque un mismo *DataSet* puede estar compuesto por varios ficheros, permitiendo al usuario dividir o estructurar su conjunto de datos a voluntad.

**B. Funcionalidades de Edición y Visualización:**
Una vez creado, el sistema ofrece herramientas para mantener y visualizar la salud y el historial del *DataSet*:
* **Edición de Metadatos:** Se permite la edición de la metadata principal, asegurando que los ficheros de datos (`BasketModel`) presentes en el formulario no causen errores de serialización o validación de los campos principales.
* **Historial de Ediciones (`DSChangeLog`):** Se ha implementado un sistema robusto que registra cada actualización de metadatos. Este historial se visualiza de forma resumida, mostrando únicamente un índice, el usuario y la fecha de la modificación. Un botón "View" despliega los detalles completos (título, descripción, liga y tags) de ese cambio.
* **Métricas de Uso:** Se contabiliza el **número de descargas** de cada *DataSet*.
* **Visualización y Descarga:** El usuario puede visualizar los metadatos y ficheros asociados, así como descargar el *DataSet* completo.
* **Integración Externa:** Se ha desarrollado una característica de **"Embeddable badge"** que permite a otros sistemas enlazar o mostrar la información del *DataSet* de forma simple.

**C. Validación de Ficheros:**
Un subsistema clave (`csvvalidation`) se encarga de asegurar la calidad de los datos cargados, validando que los ficheros cumplan con el formato requerido (CSV) y con otras restricciones estructurales.

### 4.2. Visión Arquitectónica y Componentes

La arquitectura del sistema es moderna, desacoplada y se basa en el stack **Python/Flask/MariaDB**, siguiendo el principio de la Inversión de Dependencias (IoC). 

**A. Stack Tecnológico:**
* **Backend:** Construido con **Python** (v3.12) y el microframework **Flask** (v3.1.1) para la gestión de rutas y contexto de la aplicación.
* **Persistencia:** Se utiliza **MariaDB** (v12.0.2) como base de datos relacional.
* **ORM y Capa de Datos:** La interacción con la base de datos se maneja mediante **SQLAlchemy** bajo un **Patrón Repository**. Esto garantiza que la lógica de negocio sea independiente de la tecnología de persistencia.

**B. Estructura Modular:**
La aplicación se organiza en los siguientes módulos clave:
* **`auth`:** Gestión de autenticación y sesiones de usuario.
* **`dataset`:** Módulo central para la lógica de negocio de los *DataSets*, metadatos, historial de cambios y métricas de uso.
* **`hubfile`:** Gestiona la subida, almacenamiento y visualización de los ficheros físicos.
* **`csvvalidation`:** Contiene la lógica para validar el formato de los ficheros CSV cargados.
* **`core`:** Contiene la base de los patrones arquitectónicos (`BaseRepository.py`, `BaseService.py`).

**C. Patrones de Diseño Clave:**
* **Patrón Repository:** La capa de repositorios abstrae las consultas a la base de datos.
* **Servicios Abstractos:** La lógica de negocio está organizada en clases de Servicio, asegurando la **independencia de la lógica de negocio** de los detalles técnicos.

**D. Subsistemas:**

El sistema interactúa únicamente con la base de datos MariaDB para la persistencia de datos. La interacción con Zenodo se ha mantenido **virtualizada** y el sistema **no almacena el `deposition_id`** real.

### 4.3. Cambios Desarrollados en el Proyecto (Explicitación)

Los principales cambios y características desarrolladas en el marco de este proyecto son:

1.  **Contabilización de Descargas:** Implementación de la lógica para registrar y contabilizar el número de descargas de cada *DataSet*.
2.  **Adaptación de la Plataforma:** Adaptación del *core* (`uvlhub`) a la estructura de nuestro sistema.
3.  **Implementación del Historial de Cambios:** Creación de la funcionalidad completa para registrar cada actualización de metadatos y su visualización en una interfaz colapsable.
4.  **Robustez en la Edición de Metadatos:** Corrección de la validación de formularios que contenían `FieldList` de `BasketModel` para permitir la edición del *DataSet* principal sin errores de serialización/validación.
5.  **"Embeddable badge" Funcional:** Desarrollo de la funcionalidad que genera un *badge* con información básica para ser incrustado en otros sitios web externos.
6.  **Descarga Completa de *DataSet*:** Implementación de la funcionalidad que permite al usuario descargar un *DataSet* completo, incluyendo todos sus ficheros adjuntos.


## 5. Visión global del proceso de desarrollo

El proceso de desarrollo se ha estructurado con un enfoque en la calidad y la trazabilidad, utilizando herramientas de control de versiones e integración continua estándar de la industria.

### 5.1. Metodología y Estrategia de Ramificación (EGC Flow)

El control de versiones se gestiona mediante **Git** bajo una estrategia de ramificación denominada **EGC Flow**, que establece una clara separación de entornos:
* **`main`:** La rama principal, siempre estable y lista para producción.
* **`trunk`:** La rama de desarrollo principal. Todas las *features* y *bugfixes* se integran aquí.
* **`feature/` y `bugfix/`:** Ramas de desarrollo creadas para el desarrollo de nuevas funcionalidades y la eliminación de errores.

### 5.2. Integración Continua (CI) con GitHub Actions

El pilar de la calidad del proyecto es el pipeline de **Integración Continua (CI)** implementado con **GitHub Actions**. Este proceso se ejecuta automáticamente en cada *push* a las ramas de desarrollo, asegurando que solo el código estable pueda ser fusionado a `trunk`. 

**Tareas ejecutadas en el CI:**
* **Pruebas de Software:** Ejecución de **pruebas unitarias y de integración** usando **Pytest** para verificar la lógica de negocio y la interacción entre componentes.
* **Análisis Estático de Código:** Verificación del formato y el estilo de código mediante **Ruff** (linter y *formatter*).
* **Estrategia de Commits:** Verificación del uso de **Conventional Commit**, lo que facilita la comprensión rápida del historial de cambios.

### 5.3. Despliegue Continuo (CD) y Gestión de Releases

El sistema cuenta con un proceso de **Despliegue Continuo (CD)** automatizado:
* **Trigger de Despliegue:** Al **publicar un *tag*** en la rama **`main`**, el pipeline de CI/CD se activa.
* **Despliegue Automático:** La aplicación se despliega automáticamente en el servicio de *hosting* **Koyeb.com**.
* **Gestión de Releases:** Se crea de forma **automática una nueva *Release*** en GitHub asociada a ese *tag*.

### 5.4. Ciclo de Vida de un Cambio

El proceso de evolución del sistema, desde la propuesta de cambio hasta su puesta en producción, sigue el siguiente ciclo:

1.  **Gestión de Incidencia:** El primer paso es la creación de la incidencia en el tablero de proyecto en GitHub. Si es de una complejidad elevada, se describirá con mayor detalle, se asignará a los miembros responsables de la tarea y se añadirán las etiquetas pertinentes.
2.  **Creación de Rama:** La persona asignada creará una rama siguiendo el esquema definido en el apartado Estrategia de Ramificación: EGC Flow. Esto se puede realizar mediante el comando `git branch` o desde la propia página de GitHub.
3.  **Desarrollo e Implementación:** El siguiente paso es el desarrollo de la implementación. Para ello se trabajará en el entorno hasta que se compruebe que los cambios realizados han sido satisfactorios.
4.  **Commits y Push:** Una vez terminada la implementación, se hará un *commit* o varios (siguiendo **Conventional Commit**) y un *push*, para observar los cambios aplicados en el repositorio remoto.
5.  **Ejecución de CI:** Una vez subido, se ejecutará el CI definido en el apartado Integración continua (CI).
6.  **Fusión a `trunk`:** Si el CI ha salido correcto, se procederá a fusionar nuestra rama con la rama **`trunk`** mediante la función `merge`. Se comprueba que no hayan surgido conflictos y en el caso de que los hubiera, se resuelven antes de la fusión. Ya podemos pasar nuestra incidencia a la columna **Done**.
7.  **Paso a `main`:** Por último, estos cambios se pasarán a `main` cuando se realice la fusión de las ramas `trunk` y se publique el *tag* correspondiente para activar el Despliegue Continuo.

---

## 6. Entorno de desarrollo (800 palabras aproximadamente)

El entorno de desarrollo se ha estandarizado para maximizar la compatibilidad y la colaboración del equipo, que trabaja sobre un entorno **Ubuntu Latest**.

### 6.1. Especificaciones Técnicas

| Componente | Versión | Propósito |
| :--- | :--- | :--- |
| **Sistema Operativo** | Ubuntu Latest | Entorno base de trabajo del equipo. |
| **Lenguaje de Programación** | Python 3.12 | Versión para el *backend* de la aplicación. |
| **Microframework Web** | Flask 3.1.1 | Utilizado para la gestión de rutas y servicios. |
| **Base de Datos** | MariaDB 12.0.2 | Motor de persistencia. |
| **Gestor de Dependencias** | Pip | Uso exclusivo del fichero `requirements.txt`. |

### 6.2. Pasos para la Instalación y Configuración Completa

Para poner en funcionamiento el sistema al completo, se deben seguir los siguientes pasos en un entorno compatible:

1.  **Clonar el Repositorio:**
    ```bash
    git clone [URL_del_repositorio]
    cd [nombre_del_repositorio]
    ```
2.  **Crear y Activar Entorno Virtual:**
    ```bash
    python3.12 -m venv venv
    source venv/bin/activate
    ```
3.  **Instalar Dependencias:**
    ```bash
    pip install -r requirements.txt
    ```
4.  **Configurar Variables de Entorno:** Se deben configurar las variables de entorno necesarias (conexión a DB, *secrets*, etc.) en un fichero `.env`.
5.  **Inicializar la Base de Datos:** Asumiendo que MariaDB está accesible, se ejecutan las migraciones de esquema.
    ```bash
    flask db upgrade
    ```
6.  **Ejecutar la Aplicación:**
    ```bash
    flask run
    ```


## 7. Ejercicio de propuesta de cambio: Añadir el campo de Licencia

**Propuesta de Cambio:** Añadir el campo **Tipo de Licencia (`license_type`)** al modelo de metadatos del *DataSet* (`DSMetaData`).

Este ejercicio ilustra el ciclo completo de evolución y gestión de la configuración del proyecto, utilizando los comandos y el flujo **EGC Flow**.

1.  **Creación de la Incidencia y Rama:**
    Se crea la incidencia en el tablero de proyecto en GitHub, describiendo el cambio, asignando responsables y añadiendo etiquetas. La persona asignada crea la rama de *feature* desde `trunk`.
    ```bash
    # Se crea la rama y se sincroniza con trunk
    git checkout trunk
    git pull
    git checkout -b feature/add-license-field
    ```

2.  **Desarrollo de la Implementación:**
    Se trabaja en el entorno local (IDE) para implementar el cambio:
    * Se modifica el modelo `DSMetaData` en `models.py` para incluir el nuevo campo `license_type`.
    * Se modifica el formulario `DataSetForm` en `forms.py` para capturar este nuevo dato.
    * Se actualiza la lógica de `DataSetService` para manejar el almacenamiento de la licencia.

3.  **Creación y Aplicación de Migración de BD:**
    Se utiliza el sistema de migración (Alembic) para generar el archivo de cambio de esquema:
    ```bash
    # Generación del script de migración
    flask db migrate -m "Added license_type to DSMetaData"
    # Aplicación del cambio a la base de datos local
    flask db upgrade
    ```

4.  **Pruebas y Verificación Local:**
    Se crean o modifican los tests unitarios y de integración (en `test_unit.py`) para asegurar que el nuevo campo se valida y se persiste correctamente.
    ```bash
    pytest app/modules/dataset/tests/test_unit.py
    ```

5.  **Commit y Push:**
    Una vez comprobado que los cambios son satisfactorios en el entorno local, se realizan los *commits* y el *push* al repositorio remoto.
    ```bash
    git add .
    # Uso de Conventional Commit
    git commit -m "feat: added license type field to dataset metadata"
    git push origin feature/add-license-field
    ```

6.  **Ejecución de CI y Fusión a `trunk`:**
    El *push* activa el CI. Si GitHub Actions reporta éxito (pruebas y lint pasan), se procede a fusionar la rama `feature/` directamente a `trunk`.
    ```bash
    git checkout trunk
    git merge feature/add-license-field
    # Resolución de posibles conflictos antes de la fusión
    git push origin trunk
    # La incidencia se pasa a la columna Done.
    ```

7.  **Paso a Producción (CD):**
    Para llevar el cambio a producción, se fusiona `trunk` a `main` y se publica un nuevo *tag* que activa el Despliegue Continuo.
    ```bash
    git checkout main
    git merge trunk
    git tag v1.1.0 # Versión actualizada
    git push origin main --tags
    ```
    El *tag* activa el pipeline de CD, que despliega automáticamente la versión `v1.1.0` en Koyeb.com.

---

## 8. Conclusiones y trabajo futuro

### 8.1. Conclusiones

El proyecto ha logrado establecer un **hub de datos de baloncesto estable y funcional** sobre una **arquitectura moderna (Python/Flask)** basada en el patrón **Repository y Servicios abstractos**, lo que garantiza mantenibilidad y escalabilidad. La implementación de un **proceso CI/CD robusto** con GitHub Actions y el uso de pruebas exhaustivas han asegurado una alta calidad del código. La funcionalidad de **Historial de Cambios** (`DSChangeLog`) añade una capa crucial de trazabilidad de datos, un requisito fundamental en cualquier sistema de gestión de activos de información.

### 8.2. Trabajo Futuro

Se identifican las siguientes áreas de mejora para futuras implementaciones y evolución del sistema:

1.  **Integración Real con Zenodo:** Pasar de la virtualización actual a una integración completa, permitiendo a los usuarios sincronizar sus *DataSets* con un depósito real de Zenodo y almacenar el identificador de depósito (`deposition_id`) de forma persistente.
2.  **Mejora en la Gestión de Almacenamiento:** Implementar una gestión de almacenamiento más avanzada (Ej: uso de servicios de almacenamiento de objetos como S3 o Azure Blob Storage) para los ficheros, en lugar del almacenamiento local actual.
3.  **Mejoras de UX en la Subida:** Implementar la carga de ficheros mediante *drag-and-drop* y proporcionar retroalimentación de validación en tiempo real para el subsistema `csvvalidation`.
4.  **Monitoreo y Métricas Avanzadas:** Integrar herramientas de monitoreo (Ej: Prometheus/Grafana) para seguir el rendimiento del *backend* y las métricas de uso de la base de datos y la aplicación en tiempo real.
5.  **Versión de API:** Crear un *endpoint* de API RESTful para permitir a aplicaciones externas interactuar programáticamente con los *DataSets* (lectura y descarga).