# Hola, soy Rubén Rangel 👋

*[Read in English](README.md)*

**Ingeniero full-stack senior en Medellín, Colombia: Laravel, Node.js e IA aplicada.**
Llevo más de 20 años poniendo software en producción, y hoy trabajo con agentes de IA todos los días. La experiencia es lo que me permite usarlos bien: sé qué medir, qué verificar y qué no delegar.

📍 Disponible para roles senior full-stack o backend: remoto, híbrido o presencial en Medellín o Argentina.

🌐 [rubenrangel.org](https://rubenrangel.org/es) · ✍️ [Blog](https://rubenrangel.org/es/blog) · 💼 [LinkedIn](https://www.linkedin.com/in/rubenerangelg/) · 📧 rubenrang@gmail.com

---

## 🔨 Proyectos

- **[ai-agent-demo](https://github.com/rubenerangel/ai-agent-demo)**: un agente que resuelve reclamos de reembolso de un e-commerce con datos simulados. El modelo decide qué herramientas llamar y en qué orden, y el navegador reproduce cada paso. Laravel y la Messages API de Anthropic. [Pruébalo en vivo](https://rubenrangel.org/es/agent-demo).
- **[home-showings](https://github.com/rubenerangel/home-showings)**: reservas para visitar casas, hecho para que ningún horario se reserve dos veces. Bloqueos ordenados en una sola transacción, restricciones de exclusión de PostgreSQL como última defensa y pruebas de concurrencia con procesos reales. Laravel 13, Vue 3, TypeScript, PostgreSQL.
- **[arrow-fin](https://github.com/rubenerangel/arrow-fin)**: una prueba técnica. Resumen diario de posiciones, P&L y riesgo para traders de futuros, en vivo por WebSocket, con el aislamiento entre clientes impuesto en la capa de datos. NestJS, Prisma, PostgreSQL.
- **[pyme-contable](https://github.com/rubenerangel/pyme-contable)** *(en progreso)*: contabilidad para pymes de construcción en Colombia. Por ahora tiene la base multiempresa: seguridad a nivel de fila, bitácora de auditoría y asientos que el propio PostgreSQL obliga a cuadrar. Laravel 13, PostgreSQL.
- **[LeadBrief](https://github.com/rubenerangel/leadbrief)** *(en progreso)*: resúmenes de contactos para vendedores donde cada afirmación debe citar su nota de origen. Por ahora tiene el modelo de dominio, datos sintéticos reproducibles y [requisitos con una línea base de latencia medida](https://github.com/rubenerangel/leadbrief/blob/main/docs/NFR.md); siguen la recuperación y las evaluaciones. Laravel, pgvector, modelos locales en Ollama.

**Laboratorios de infraestructura:** [tf-exp](https://github.com/rubenerangel/tf-exp) (Terraform con un plan en cada PR, acceso a AWS sin llaves por OIDC y aprobación manual para producción), [ecr-lab](https://github.com/rubenerangel/ecr-lab) (imágenes a AWS ECR desde GitHub Actions) y [go-docker-vercel](https://github.com/rubenerangel/go-docker-vercel) (una imagen de Go [que pasó de 354 MB a 16 MB](https://rubenrangel.org/es/blog/de-354-mb-a-16-mb-docker-por-dentro-multi-stage-y-deploy-a-vercel)).

## 🤖 Cómo trabajo con IA

En mis proyectos personales desarrollo con Claude Code sobre un harness propio. **La instrucción guía al agente; lo que lo detiene es código**: hooks que protegen los tests aprobados, un guard que limita qué puede tocar cada agente, CI que bloquea el merge y una revisión independiente de solo lectura.

- **Mido antes de cambiar.** Tras un experimento de 24 corridas pasé de seis agentes a un flujo híbrido: 57 % menos tokens de salida y 44 % menos tiempo activo que el anterior (medianas en las dos tareas donde lo probé). Cedió algo de calidad, y también lo dejé por escrito. [Lee el experimento](https://rubenrangel.org/es/blog/un-agente-o-seis-mi-flujo-de-ia-era-lento-y-caro-asi-que-lo-medi).
- **Uso Claude en mi propio sitio**: un asistente de chat, la demo del agente y la moderación de un formulario, con límites de uso y presupuesto diario, además de borradores para LinkedIn que apruebo uno por uno.
- **[Directorio de ayuda para Venezuela](https://rubenrangel.org/es/ayudavenezuela)**: construido y desplegado en solitario en 24 horas tras el terremoto de junio de 2026. Claude Haiku modera el formulario de ayuda y, si falla, no se publica nada.

## ✍️ Artículos recientes

- [Puse Cloudflare Access delante de mi admin. Una URL con %2F se lo saltaba.](https://rubenrangel.org/es/blog/puse-cloudflare-access-delante-de-mi-admin-una-url-con-2f-se-lo-saltaba)
- [Cinco cachés y un solo deploy: Laravel en contenedores](https://rubenrangel.org/es/blog/cinco-caches-y-un-solo-deploy-laravel-en-contenedores)
- [Stripe mete a sus agentes de IA en cajas. Hice lo mismo en mi sistema contable.](https://rubenrangel.org/es/blog/stripe-mete-a-sus-agentes-de-ia-en-cajas-hice-lo-mismo-en-mi-sistema-contable)

## 💼 Experiencia destacada

| Empresa | Qué hice | Stack |
|---|---|---|
| **Ansira** (2024 a 2026) | Colaborador del equipo de Contact Management de un SaaS de marketing con más de 100 marcas y más de 1M de contactos. Lideré el refactor de la capa de conexión a 3 clientes hacia un único Factory e implementé la corrección de un incidente con Kafka tras cargar 3M de contactos. | PHP, Laravel, Vue.js, Java, Kafka, BigQuery |
| **SproutLoud** (2022 a 2024, adquirida por Ansira) | Lideré el reemplazo de una clase acoplada de 1,200 líneas con Strangler Fig: un mes, sin incidentes en producción. Implementé un microservicio de formularios web. | PHP, Laravel, Vue.js, PostgreSQL, Datadog |
| **Imaginamos** (2022) | Backend de una plataforma de admisiones escolares: 4 microservicios en Kubernetes. | NestJS, TypeScript, PostgreSQL, Redis, AWS (EKS, ECR, S3, SES) |
| **Tres Astronautas** (2021 a 2022) | API de una plataforma de gestión inmobiliaria: pagos con Wompi de punta a punta, con tarjetas tokenizadas y renovación automática de membresías. | NestJS, TypeScript, MongoDB Atlas, Docker, AWS |
| **Tecnova** (2021 a 2022) | Validación de los archivos que alimentan el sistema de precios de combustibles de la Comisión Nacional de Energía de Chile. | PHP, Laravel, MySQL |

## 🧰 Stack

- **Backend:** PHP · Laravel · Node.js · NestJS · TypeScript · Java (Spring Boot)
- **Frontend:** Vue.js · Angular
- **IA:** Claude Code · API de Anthropic · tool calling · harness de agentes y evaluaciones
- **Datos y eventos:** PostgreSQL · MySQL · MongoDB · DynamoDB · Redis · BigQuery · Kafka
- **Cloud y DevOps:** AWS · Google Cloud · Docker · Kubernetes · Terraform · GitHub Actions · Datadog
- **Prácticas:** TDD · arquitectura hexagonal · inyección de dependencias · CI/CD
