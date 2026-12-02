
# 🎓 EduNexa AI - Backend

![Java](https://img.shields.io/badge/Java-21-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5-green)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-blue)
![Kotlin](https://img.shields.io/badge/Kotlin-Android-purple)
![Maven](https://img.shields.io/badge/Maven-Build-red)
![Status](https://img.shields.io/badge/Status-En%20Desarrollo-yellow)

> Conecta. Aprende. Transforma.

## 📖 Descripción del proyecto

EduNexa AI es una plataforma educativa multiplataforma
diseñada para facilitar la gestión de aulas virtuales,
fortalecer el aprendizaje de los estudiantes y optimizar
los procesos académicos de los docentes mediante el uso
de inteligencia artificial.

La plataforma busca proporcionar un entorno educativo
intuitivo, accesible, seguro e innovador, permitiendo que
los estudiantes desarrollen sus proyectos académicos,
reciban recomendaciones de mejora y fortalezcan sus
conocimientos de manera interactiva.

El backend está diseñado utilizando Java, Spring Boot
y PostgreSQL, bajo una arquitectura por capas que
favorece la escalabilidad, mantenibilidad, seguridad
y calidad del software.

## 🎯 Objetivo general

Desarrollar una plataforma educativa multiplataforma
que permita gestionar aulas, actividades y proyectos
académicos mediante la integración de inteligencia
artificial, aplicando buenas prácticas de desarrollo,
seguridad y calidad de software.

## 🚀 Objetivos específicos

- Facilitar la administración de aulas educativas.
- Optimizar la gestión de actividades académicas.
- Implementar autenticación y autorización por roles.
- Fortalecer el aprendizaje mediante inteligencia artificial.
- Permitir el seguimiento del rendimiento académico.
- Garantizar la integración entre diferentes plataformas.
- Aplicar principios de Clean Code y calidad de software.
- Proteger la información personal de los usuarios.
- Implementar pruebas unitarias y de integración.

## 🛠️ Tecnologías utilizadas y previstas

| Tecnología | Descripción |
|------------|-------------|
| Java 21 | Lenguaje de programación backend |
| Spring Boot | Framework de desarrollo backend |
| Spring Security | Seguridad y autenticación |
| JWT | Autenticación mediante tokens |
| PostgreSQL | Base de datos relacional |
| Spring Data JPA | Persistencia de datos |
| Hibernate | Mapeo objeto-relacional |
| Maven | Gestión de dependencias |
| Flyway | Migraciones de base de datos |
| Lombok | Reducción de código repetitivo |
| WebClient | Consumo de servicios externos |
| OpenAI API | Integración de inteligencia artificial |
| Swagger | Documentación de servicios REST |
| JUnit 5 | Pruebas unitarias |
| Mockito | Simulación de dependencias |
| JaCoCo | Cobertura de código |
| SonarQube | Análisis de calidad de código |
| Docker | Contenedores |
| Azure DevOps | Integración y gestión del desarrollo |
| Git | Control de versiones |

## 🌐 Arquitectura multiplataforma

EduNexa AI está diseñado para funcionar en tres
entornos integrados mediante una API REST centralizada.

| Plataforma | Tecnología |
|------------|-------------|
| Backend | Java + Spring Boot |
| Aplicación web | React + TypeScript |
| Aplicación móvil | Kotlin + Jetpack Compose |
| Aplicación de escritorio | JavaFX |
| Base de datos | PostgreSQL |

```mermaid
flowchart TD
    A[Frontend React] --> D[API REST]
    B[Android Kotlin] --> D
    C[Escritorio JavaFX] --> D
    D --> E[Spring Security JWT]
    E --> F[Spring Boot Services]
    F --> G[PostgreSQL]
    F --> H[OpenAI API]
```

## 🏗️ Arquitectura del backend

El proyecto utiliza una arquitectura monolítica
modular por capas, aplicando principios SOLID,
separación de responsabilidades y buenas prácticas
de programación.

```mermaid
flowchart TD
    A[Cliente] --> B[Controller]
    B --> C[Service]
    C --> D[Repository]
    D --> E[PostgreSQL]
    C --> F[Servicios de IA]
```

### Capas del sistema

- Controller: exposición de servicios REST.
- Service: implementación de la lógica de negocio.
- Repository: acceso y persistencia de información.
- Entity: representación de las entidades del dominio.
- DTO: transferencia y validación de información.
- Security: autenticación y autorización.
- Config: configuraciones generales del sistema.
- Exception: manejo centralizado de errores.

## 📂 Estructura del proyecto

```text
edunexa-backend/
├── src/
│   ├── main/
│   │   ├── java/com/aulaia/
│   │   │   ├── config/
│   │   │   ├── controller/
│   │   │   ├── dto/
│   │   │   │   ├── request/
│   │   │   │   └── response/
│   │   │   ├── entity/
│   │   │   ├── enums/
│   │   │   ├── exception/
│   │   │   ├── repository/
│   │   │   ├── security/
│   │   │   ├── service/
│   │   │   └── AulaiaApplication.java
│   │   └── resources/
│   │       ├── application.yml
│   │       └── db/migration/
│   └── test/
├── docs/
├── pom.xml
├── mvnw
├── mvnw.cmd
├── .gitignore
└── README.md
```

## 👥 Roles del sistema

### Administrador

- Gestionar usuarios.
- Registrar docentes y estudiantes.
- Administrar roles y permisos.
- Supervisar el funcionamiento del sistema.
- Consultar registros de auditoría.

### Docente

- Crear y administrar aulas.
- Generar actividades académicas.
- Consultar estudiantes inscritos.
- Evaluar proyectos.
- Registrar calificaciones.
- Generar planes educativos con IA.
- Supervisar las recomendaciones de inteligencia artificial.

### Estudiante

- Ingresar a las aulas mediante códigos.
- Consultar actividades académicas.
- Crear y modificar proyectos.
- Recibir recomendaciones de mejora.
- Entregar trabajos académicos.
- Consultar calificaciones y retroalimentación.

## 🤖 Inteligencia artificial

EduNexa AI contempla la integración de inteligencia
artificial como herramienta de acompañamiento educativo.

### Asistente para estudiantes

- Identificación de fortalezas de los proyectos.
- Sugerencias de mejora.
- Explicación de conceptos.
- Generación de ideas.
- Recomendaciones adaptadas al grado escolar.
- Preguntas que promuevan el pensamiento crítico.

### Asistente para docentes

- Generación de planes de clase.
- Creación de actividades educativas.
- Propuestas de objetivos de aprendizaje.
- Diseño de metodologías pedagógicas.
- Sugerencias de evaluación.

La inteligencia artificial complementa el proceso
educativo y no reemplaza al docente ni realiza
completamente las actividades de los estudiantes.

El módulo dirigido a menores permanecerá deshabilitado
hasta implementar los controles de privacidad,
moderación y supervisión correspondientes.

## 🗄️ Modelo de base de datos

El sistema utiliza PostgreSQL como motor de base
de datos relacional.

### Entidades principales

| Tabla | Descripción |
|-------|-------------|
| usuarios | Información de usuarios |
| aulas | Aulas educativas |
| inscripciones | Estudiantes inscritos |
| actividades | Actividades académicas |
| proyectos | Proyectos de estudiantes |
| calificaciones | Evaluaciones académicas |
| retroalimentaciones | Recomendaciones docentes y de IA |
| planes_clase | Planeación educativa |

### Diagrama entidad-relación

```mermaid
erDiagram
    USUARIOS ||--o{ AULAS : administra
    USUARIOS ||--o{ INSCRIPCIONES : registra
    AULAS ||--o{ INSCRIPCIONES : contiene
    AULAS ||--o{ ACTIVIDADES : asigna
    AULAS ||--o{ PLANES_CLASE : organiza
    ACTIVIDADES ||--o{ PROYECTOS : recibe
    USUARIOS ||--o{ PROYECTOS : desarrolla
    PROYECTOS ||--o{ RETROALIMENTACIONES : recibe
    PROYECTOS ||--o| CALIFICACIONES : obtiene
```

## ⚙️ Requisitos de instalación

Antes de ejecutar el proyecto se requiere:

- Java Development Kit (JDK) 21.
- Maven o Maven Wrapper.
- PostgreSQL.
- Git.
- IntelliJ IDEA o Visual Studio Code.
- Postman (opcional).
- Docker (opcional).
- Una clave de OpenAI API para las funciones de IA.

## 📥 Instalación del proyecto

### 1. Clonar el repositorio

```bash
git clone URL_DEL_REPOSITORIO
cd edunexa-backend
```

### 2. Crear la base de datos

Ejecutar en PostgreSQL:

```sql
CREATE DATABASE aulaia;
```

### 3. Configurar las variables de entorno

| Variable | Descripción |
|----------|-------------|
| DB_URL | URL de conexión PostgreSQL |
| DB_USER | Usuario de base de datos |
| DB_PASSWORD | Contraseña de base de datos |
| JWT_SECRET | Secreto JWT codificado en Base64 |
| OPENAI_API_KEY | Clave de OpenAI API |
| OPENAI_MODEL | Modelo de inteligencia artificial |
| OPENAI_ENABLED | Habilitar integración con IA |
| ADMIN_EMAIL | Correo del administrador inicial |
| ADMIN_PASSWORD | Contraseña del administrador inicial |
| SPRING_PROFILES_ACTIVE | Perfil de ejecución |

Ejemplo para Windows PowerShell:

```powershell
$env:DB_USER="postgres"
$env:DB_PASSWORD="TU_PASSWORD"

$bytes = New-Object byte[] 32
$rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
$rng.GetBytes($bytes)
$env:JWT_SECRET=[Convert]::ToBase64String($bytes)
$rng.Dispose()

$env:OPENAI_ENABLED="false"
$env:SPRING_PROFILES_ACTIVE="dev"
$env:ADMIN_EMAIL="admin@edunexa.com"
$env:ADMIN_PASSWORD="TU_PASSWORD_SEGURO"
```

Las credenciales reales nunca deben almacenarse
directamente en el código fuente ni publicarse
en el repositorio.

### 4. Configurar application.yml

```yaml
server:
  port: 8080

spring:
  application:
    name: edunexa-backend

  datasource:
    url: ${DB_URL:jdbc:postgresql://localhost:5432/aulaia}
    username: ${DB_USER:postgres}
    password: ${DB_PASSWORD}

  jpa:
    hibernate:
      ddl-auto: validate
    show-sql: false
    open-in-view: false

  flyway:
    enabled: true
    locations: classpath:db/migration

security:
  jwt:
    secret: ${JWT_SECRET}
    expiration: 3600

openai:
  base-url: https://api.openai.com/v1
  api-key: ${OPENAI_API_KEY:}
  model: ${OPENAI_MODEL:}
  enabled: ${OPENAI_ENABLED:false}

springdoc:
  swagger-ui:
    path: /swagger-ui.html

management:
  endpoints:
    web:
      exposure:
        include: health,info
```

### 5. Compilar el proyecto

```bash
mvn clean install
```

### 6. Ejecutar el backend

```bash
mvn spring-boot:run
```

Para Windows utilizando Maven Wrapper:

```powershell
.\mvnw.cmd spring-boot:run
```

## 🔗 Servicios disponibles

Una vez iniciado correctamente el backend:

| Servicio | URL |
|----------|-----|
| Backend | http://localhost:8080 |
| Swagger UI | http://localhost:8080/swagger-ui.html |
| OpenAPI | http://localhost:8080/v3/api-docs |
| Health Check | http://localhost:8080/actuator/health |

## 📡 API REST

### Autenticación

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST | /api/auth/login | Iniciar sesión |
| POST | /api/usuarios | Registrar usuario |

### Aulas

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | /api/aulas | Consultar aulas |
| POST | /api/aulas | Crear aula |
| POST | /api/aulas/unirse | Inscribir estudiante |

### Actividades

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST | /api/actividades | Crear actividad |
| GET | /api/aulas/{id}/actividades | Consultar actividades |

### Proyectos

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST | /api/proyectos | Crear proyecto |
| PUT | /api/proyectos/{id} | Actualizar proyecto |
| GET | /api/proyectos/mis-proyectos | Consultar proyectos |
| POST | /api/proyectos/{id}/entregar | Entregar proyecto |
| GET | /api/proyectos/actividad/{id} | Consultar entregas |

### Calificaciones

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST | /api/calificaciones | Calificar proyecto |

### Inteligencia artificial

| Método | Endpoint | Estado previsto |
|--------|----------|-----------------|
| POST | /api/ia/plan-clase | Integración inicial |
| POST | /api/ia/mejorar-proyecto | Pendiente |

Los endpoints corresponden al diseño y código base
del proyecto y deben verificarse durante las pruebas.

## 🔐 Seguridad de la información

El sistema contempla los siguientes mecanismos:

- Autenticación mediante JWT.
- Autorización basada en roles.
- Cifrado unidireccional de contraseñas con BCrypt.
- Validación de solicitudes.
- Control de acceso a recursos.
- Protección de credenciales.
- Manejo centralizado de excepciones.
- Configuración de CORS.
- Protección de datos personales.
- Supervisión del contenido generado mediante IA.
- Uso de HTTPS en ambientes productivos.

## 🧪 Pruebas de software

El proyecto contempla pruebas unitarias, pruebas
de integración, pruebas funcionales y pruebas de
seguridad.

### Ejecutar pruebas unitarias

```bash
mvn clean test
```

### Generar reporte de cobertura

```bash
mvn clean verify
```

Reporte JaCoCo:

```text
target/site/jacoco/index.html
```

### Herramientas de calidad

- JUnit 5.
- Mockito.
- JaCoCo.
- SonarQube.
- Postman.
- Swagger.

## 📊 Métricas de calidad

Las siguientes métricas corresponden a metas
establecidas para el desarrollo del proyecto.

| Indicador | Meta |
|-----------|------|
| Cobertura de pruebas | Mayor o igual al 80% |
| Duplicidad de código | Menor o igual al 3% |
| Defectos críticos pendientes | 0 |
| Vulnerabilidades críticas conocidas | 0 |
| Complejidad ciclomática por método | Menor o igual a 10 |
| Cumplimiento de requerimientos MVP | 100% |
| Plataformas integradas | 3 de 3 |

Los resultados reales serán documentados después
de ejecutar las pruebas y herramientas de análisis.

## 📚 Normas de calidad de software

El desarrollo de EduNexa AI contempla la aplicación
de lineamientos de las siguientes normas:

### ISO 9001

Gestión de la calidad durante el proceso de desarrollo,
planificación, documentación, seguimiento y mejora continua.

### ISO/IEC 27001

Gestión de la seguridad de la información mediante
controles de acceso, protección de datos y análisis
de riesgos.

### ISO/IEC 25010

Evaluación de las características de calidad del
producto software, incluyendo funcionalidad,
rendimiento, mantenibilidad, seguridad e interacción
con los usuarios.

### ISO/IEC/IEEE 29119

Planificación, diseño, ejecución y documentación
de las pruebas de software.

La aplicación de estos lineamientos no implica
que el proyecto cuente con una certificación ISO.

## 🧹 Buenas prácticas de desarrollo

- Clean Code.
- Principios SOLID.
- Arquitectura por capas.
- Separación de responsabilidades.
- Nomenclatura significativa.
- Reutilización de componentes.
- Manejo de excepciones.
- Validación de datos.
- Control de versiones.
- Revisión de código.
- Documentación técnica.

## 🔄 Metodología de desarrollo

El proyecto utiliza una metodología ágil basada
en Scrum, organizada mediante iteraciones de trabajo.

### Fase 1 - Análisis y diseño

- Levantamiento de requerimientos.
- Historias de usuario.
- Diagramas UML.
- Diseño de arquitectura.
- Diseño de base de datos.

### Fase 2 - Desarrollo

- Configuración del backend.
- Implementación de servicios REST.
- Desarrollo de interfaces.
- Integración de inteligencia artificial.
- Integración multiplataforma.

### Fase 3 - Calidad y entrega

- Pruebas unitarias.
- Pruebas de integración.
- Análisis estático de código.
- Generación de métricas.
- Documentación técnica.
- Despliegue y sustentación.

## 🌿 Estrategia de ramas Git

```text
main
develop
feature/auth
feature/usuarios
feature/aulas
feature/actividades
feature/proyectos
feature/calificaciones
feature/inteligencia-artificial
feature/postgresql
release/v1.0.0
```

### Convención de commits

```text
feat: agregar nueva funcionalidad
fix: corregir errores
docs: actualizar documentación
refactor: mejorar estructura del código
test: agregar pruebas
chore: actualizar configuraciones
style: ajustar formato del código
```

Ejemplo:

```bash
git checkout -b feature/aulas

git add .

git commit -m "feat: implementar gestion de aulas"

git push origin feature/aulas
```

## 📋 Roadmap

- [ ] Configuración inicial de Spring Boot.
- [ ] Configuración de PostgreSQL.
- [ ] Migraciones con Flyway.
- [ ] Implementación de entidades.
- [ ] Implementación de repositorios.
- [ ] Implementación de autenticación JWT.
- [ ] Gestión de usuarios.
- [ ] Gestión de aulas.
- [ ] Gestión de actividades.
- [ ] Gestión de proyectos.
- [ ] Gestión de calificaciones.
- [ ] Integración de inteligencia artificial.
- [ ] Controles de seguridad para menores.
- [ ] Desarrollo frontend React.
- [ ] Desarrollo Android Kotlin.
- [ ] Desarrollo de escritorio JavaFX.
- [ ] Integración multiplataforma.
- [ ] Pruebas unitarias y de integración.
- [ ] Análisis de calidad SonarQube.
- [ ] Generación de métricas.
- [ ] Generación de APK.
- [ ] Generación de ejecutable de escritorio.
- [ ] Publicación en Azure DevOps.
- [ ] Documentación IEEE.
- [ ] Video de sustentación.

## 📦 Generación del ejecutable backend

```bash
mvn clean package
```

El archivo JAR se generará dentro de:

```text
target/
```

Para ejecutar el archivo generado:

```bash
java -jar target/aulaia-backend-1.0.0.jar
```

El nombre del JAR dependerá del artifactId y la
versión configurados en el pom.xml.

El ejecutable del backend no reemplaza al aplicativo
de escritorio requerido para la entrega académica.

## 👨‍💻 Equipo de desarrollo

Proyecto desarrollado por estudiantes del programa
de Ingeniería de Sistemas.

| Integrante | Responsabilidad |
|------------|-----------------|
| Nombre del integrante | Backend |
| Nombre del integrante | Frontend |
| Nombre del integrante | Android |
| Nombre del integrante | Escritorio y calidad |

## 🎓 Información académica

- Institución: Corporación Unificada Nacional - CUN.
- Programa: Ingeniería de Sistemas.
- Asignatura: Calidad de Software.
- Proyecto: ACA.
- Nombre: EduNexa AI.
- Año: 2026.
- Versión objetivo: 1.0.0.

## 🔗 Repositorio y sustentación

- Repositorio DevOps: Pendiente de publicación.
- Video de sustentación: Pendiente de publicación.
- Documentación técnica: Pendiente.
- Reportes de calidad: Pendiente.
- Instalador Android: Pendiente.
- Ejecutable de escritorio: Pendiente.

## 📄 Licencia

Proyecto desarrollado con fines académicos.

La licencia definitiva será establecida por el
equipo de desarrollo antes de su publicación.

---

### EduNexa AI

Conectamos la educación de hoy con la inteligencia
del mañana.

Desarrollado con Java, Spring Boot, Kotlin,
React, PostgreSQL e inteligencia artificial.
