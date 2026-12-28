# Jesús Francisco Granados Mora

**Backend Developer Junior | Python · FastAPI · AI Agents · AWS**

Costa Rica · Abierto a oportunidades junior remotas e híbridas

[Portafolio](https://ciscojes.github.io/) · [LinkedIn](https://www.linkedin.com/in/jesus-granados-ba9aab1b4/) · [GitHub](https://github.com/Ciscojes) · [Proyectos](https://github.com/Ciscojes?tab=repositories)

## Sobre mí

Soy desarrollador de software junior con enfoque en backend con Python, inteligencia artificial aplicada y desarrollo de aplicaciones web.

Construyo APIs con FastAPI y PostgreSQL, desarrollo agentes conversacionales con LangGraph e integro sistemas de generación aumentada por recuperación (RAG) que permiten consultar documentos y obtener respuestas con referencias verificables.

Mi proyecto principal es **[ORQENTIVA Technologies](https://github.com/Ciscojes/orqentiva-technologies)**, una plataforma académica para gestionar reservas y consultar las políticas de distintos negocios. En este proyecto, el agente propone una cita, el usuario la confirma y la API comprueba que el horario siga disponible antes de guardarla.

Complemento mi experiencia en desarrollo con formación en AWS, DevOps y redes, además de proyectos prácticos de infraestructura en la nube.

Busco incorporarme a un equipo donde pueda contribuir al diseño, implementación y mantenimiento de aplicaciones y seguir aprendiendo buenas prácticas de ingeniería.

## Tecnologías y competencias

| Área | Tecnologías y prácticas |
| --- | --- |
| Backend | Python, FastAPI, Pydantic, Node.js, Express |
| Inteligencia artificial | LangGraph, LLM, RAG híbrido, embeddings, Gemini, Groq |
| Bases de datos | PostgreSQL, SQLAlchemy, Alembic, SQLite, Supabase |
| Frontend | TypeScript, JavaScript, React, Next.js, Vite |
| Cloud y DevOps | AWS EC2, EBS, Docker, Docker Compose, NGINX, Linux |
| Testing y calidad | Pytest, pruebas de integración y E2E, Playwright, GitHub Actions |
| Arquitectura y diseño | APIs REST, multi-tenancy, control de acceso por roles, desarrollo guiado por especificaciones (SDD) |
| Redes | Cisco, routing, switching y fundamentos de ciberseguridad |

## Proyectos destacados

### 01. [ORQENTIVA Technologies](https://github.com/Ciscojes/orqentiva-technologies)

**Plataforma multiempresa de reservas con un agente de IA y RAG híbrido.**

Desarrollé este MVP académico para mi trabajo final de máster. Cada negocio administra sus servicios, profesionales, horarios, reservas y documentos de forma independiente.

#### Inteligencia artificial y agentes

- Implementé un [agente conversacional con LangGraph](https://github.com/Ciscojes/orqentiva-technologies/blob/main/app/services/chat.py) que solicita los datos que faltan y consulta la disponibilidad.
- Combiné reglas deterministas con un modelo de lenguaje opcional mediante una API compatible con OpenAI. Si el modelo falla, el chat continúa con las reglas.
- Integré [búsqueda por palabras y por significado](https://github.com/Ciscojes/orqentiva-technologies/blob/main/app/services/knowledge.py) con embeddings de un modelo multilingüe local.
- Añadí comprobaciones para descartar respuestas generadas con referencias o cifras ausentes de los párrafos recuperados.
- Evalué por separado la extracción de datos de una reserva y la recuperación de información documental.

#### Backend y arquitectura

- Desarrollé una API REST con Python y FastAPI con aislamiento de datos por negocio.
- Implementé autenticación, sesiones revocables y control de acceso por roles.
- Utilicé PostgreSQL, SQLAlchemy y migraciones con Alembic.
- Incorporé [controles de disponibilidad y reintentos idempotentes](https://github.com/Ciscojes/orqentiva-technologies/blob/main/app/services/agenda.py) para evitar conflictos de horario y reservas duplicadas.
- Separé la propuesta del agente de la confirmación explícita del usuario.

#### Calidad y resultados técnicos

| Comprobación | Resultado |
| --- | --- |
| [Pruebas Python al integrar el PR #3](https://github.com/Ciscojes/orqentiva-technologies/actions/runs/49717164965) | 261 aprobadas |
| [Extracción completa de datos de reserva](https://github.com/Ciscojes/orqentiva-technologies/blob/main/docs/evaluation-017/informe-extraccion.md) | 39/40 con reglas y LLM frente a 21/40 solo con reglas |
| [Recuperación del párrafo esperado con contexto amplio](https://github.com/Ciscojes/orqentiva-technologies/blob/main/docs/evaluation-019/informe-rag.md) | 32/32 preguntas |
| Recuperación del párrafo esperado con un límite de cuatro párrafos | 26/32 preguntas |
| [Integración continua de backend y frontend](https://github.com/Ciscojes/orqentiva-technologies/actions/runs/49717164965) | Pruebas, compilación y lint aprobados |

Las evaluaciones de IA utilizan casos ficticios del MVP. La evaluación de RAG mide si el sistema recupera el párrafo esperado antes de generar una respuesta.

**Stack tecnológico**

Python · FastAPI · PostgreSQL · SQLAlchemy · Alembic · LangGraph · React · TypeScript · Docker · Pytest · GitHub Actions

[Repositorio](https://github.com/Ciscojes/orqentiva-technologies) · [Arquitectura](https://github.com/Ciscojes/orqentiva-technologies/blob/main/docs/ARQUITECTURA_TFM.md) · [Evaluación RAG](https://github.com/Ciscojes/orqentiva-technologies/blob/main/docs/evaluation-019/informe-rag.md) · [Memoria técnica](https://github.com/Ciscojes/orqentiva-technologies/blob/main/docs/DEFENSA_TFM.md) · [PR #3](https://github.com/Ciscojes/orqentiva-technologies/pull/3)

### 02. [CloudPulse HA](https://github.com/Ciscojes/cloudpulse-ha)

**Infraestructura y despliegue de aplicaciones en AWS.**

Desplegué un panel web de demostración en una instancia de Amazon EC2 para identificar la instancia y comprobar la disponibilidad del servidor web.

- Configuré Amazon Linux 2023, NGINX y almacenamiento EBS cifrado.
- Automaticé la instalación con Bash.
- Obtuve el identificador de la instancia y la zona de disponibilidad mediante IMDSv2.
- Verifiqué la respuesta HTTP del servicio y el estado de la infraestructura.

**Resultado documentado**

NGINX respondió con HTTP 200. Las comprobaciones de sistema, instancia y almacenamiento finalizaron correctamente. La demostración ya concluyó.

**Stack tecnológico**

AWS EC2 · Amazon Linux · EBS · NGINX · Bash · JavaScript

[Repositorio](https://github.com/Ciscojes/cloudpulse-ha) · [Script de despliegue](https://github.com/Ciscojes/cloudpulse-ha/blob/main/deploy/install-nginx.sh) · [Evidencias de AWS](https://github.com/Ciscojes/cloudpulse-ha/blob/main/docs/RESULTADOS.md)

### 03. [JobRadar](https://github.com/Ciscojes/jobradar)

**Plataforma colaborativa para búsqueda y seguimiento de empleo.**

La aplicación centraliza oportunidades laborales, automatiza búsquedas y envía notificaciones sobre nuevas ofertas.

Mis principales contribuciones incluyen el desarrollo frontend, la experiencia de usuario, las notificaciones, las pruebas y las prácticas de ingeniería del proyecto.

**Stack tecnológico del proyecto**

Next.js · FastAPI · PostgreSQL · Docker · Telegram

[Repositorio](https://github.com/Ciscojes/jobradar)

### 04. [Atajo](https://github.com/Ciscojes/atajo)

**Gestor de enlaces personales para escritorio y móvil.**

[Probar sin cuenta](https://ciscojes.github.io/atajo/?preview) · [Ver capturas en el portafolio](https://ciscojes.github.io/#atajo) · [Repositorio](https://github.com/Ciscojes/atajo)

Desarrollé Atajo para organizar enlaces por categoría y consultarlos desde distintos dispositivos. La demo permite editar una colección de ejemplo que se restablece al recargar la página.

- Integré la autenticación de Supabase y configuré [políticas de acceso por fila en PostgreSQL](https://github.com/Ciscojes/atajo/blob/main/supabase/schema.sql) para separar los enlaces de cada usuario.
- Implementé tres vistas y una búsqueda que permite ampliar la consulta a todas las categorías sin volver a escribirla.
- Automaticé [pruebas con Playwright](https://github.com/Ciscojes/atajo/blob/main/tests/atajo.spec.js) para comprobar la edición, el orden de los enlaces y la accesibilidad en escritorio y móvil.

**Stack tecnológico**

JavaScript · HTML · CSS · Supabase · PostgreSQL · Playwright · GitHub Actions

### 05. [AICON Web](https://github.com/Ciscojes/aicon-web)

**Plataforma de gestión inmobiliaria y comercial.**

Aplicación web para AICON Edificadora que integra un sitio público, catálogo inmobiliario, panel administrativo y CRM.

- Gestión de propiedades, clientes y visitas.
- Autenticación y autorización mediante roles.
- Políticas de acceso a datos y migraciones.
- Desarrollo guiado por especificaciones.
- Pruebas automatizadas e integración continua.

**Stack tecnológico**

Next.js · React · TypeScript · Supabase · GitHub Actions

[Repositorio](https://github.com/Ciscojes/aicon-web) · [Estado del proyecto](https://github.com/Ciscojes/aicon-web/blob/main/docs/STATUS.md)

### 06. [Tutor educativo con Gemini](https://github.com/Ciscojes/tutor-css-gemini)

**Asistente educativo basado en recuperación documental e inteligencia artificial.**

Esta aplicación permite consultar documentos PDF de HTML y CSS y obtener explicaciones con referencias a las páginas utilizadas.

- Implementación de RAG con Gemini.
- Extracción de información mediante OCR.
- Indexación incremental de documentos.
- Búsqueda de texto completo mediante SQLite FTS5.
- Generación de ejercicios y material de estudio.

**Stack tecnológico**

Node.js · Express · Gemini · SQLite FTS5 · OCR

[Repositorio](https://github.com/Ciscojes/tutor-css-gemini)

### Otros proyectos

- [Deciflujo](https://github.com/Ciscojes/deciflujo) — Gestión financiera para pequeñas empresas.
- [GathSession](https://github.com/Ciscojes/Gathsession) — Desarrollo frontend responsive.
- [Beauty Spa](https://github.com/Ciscojes/spa-beauty) — Implementación web a partir de un diseño de Figma.

[Ver todos mis repositorios](https://github.com/Ciscojes?tab=repositories)

## Cómo trabajo

- Analizo requisitos y defino criterios de aceptación.
- Trabajo con especificaciones (SDD) y separo la lógica de negocio de la infraestructura.
- Utilizo Git y GitHub para gestionar y revisar cambios.
- Escribo pruebas unitarias, de integración y de regresión.
- Automatizo verificaciones con GitHub Actions.
- Documento la arquitectura y las decisiones técnicas.
- Utilizo herramientas de IA como apoyo al desarrollo y reviso los cambios propuestos.

En aplicaciones con IA, presto especial atención a la validación de las respuestas, el aislamiento de datos, la trazabilidad de las fuentes y el control de las operaciones que modifican información.

## Formación

| Institución | Formación | Estado |
| --- | --- | --- |
| BIG School | Máster en Desarrollo de Software con Inteligencia Artificial | Fase final |
| Commit Academy | Cloud Computing, AWS y DevOps | En curso |
| Conquer Blocks | Desarrollo Web Full Stack | En curso |
| Universidad Castro Carazo | Técnico en Redes | Formación realizada |
| Cisco Networking Academy | CCNA y CCNP Enterprise | Formación realizada |
| VTEK Academy | Desarrollo Full Stack con Python, 192 horas | Formación realizada |
| INA | Ejecutivo en Inglés para Servicios | Formación realizada |

Formación complementaria en fundamentos de AWS con certificado de finalización.

## Actualmente profundizo en

- Arquitecturas de agentes de inteligencia artificial.
- Evaluación y optimización de sistemas RAG.
- Infraestructura de alta disponibilidad en AWS.
- Automatización de procesos con n8n.
- Model Context Protocol (MCP).
- DevOps e integración continua.

## Trayectoria profesional

Desde 2019 trabajo en AICON Edificadora en el área de carpintería y construcción.

Esa experiencia me ha enseñado a planificar el trabajo, resolver problemas en equipo y cuidar los detalles. Aplico esas habilidades en mi transición profesional hacia la ingeniería de software.

## Objetivo profesional

Me interesan oportunidades en los siguientes puestos.

- Junior Python Backend Developer
- Junior Full Stack Developer
- Junior Software Developer
- Junior AI Application Developer
- Cloud & DevOps Trainee

Disponible para oportunidades remotas e híbridas en Costa Rica y posiciones remotas internacionales.

## Contacto

- [Portafolio profesional](https://ciscojes.github.io/)
- [LinkedIn — Jesús Granados](https://www.linkedin.com/in/jesus-granados-ba9aab1b4/)
- [GitHub](https://github.com/Ciscojes)
