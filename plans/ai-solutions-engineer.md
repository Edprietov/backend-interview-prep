# Plan de preparación: AI Solutions Engineer (LLMs / RAG / Agentes + Backend y Cloud)

Plan de 6 semanas (≈1.5–2 h/día entre semana, 3 h el fin de semana). Perfil objetivo: ingeniero que lleva soluciones de IA "del prototipo a producción", con base de backend (Kotlin/Java/Python, Spring Boot, GraphQL) y cloud (AWS). La entrevista suele mezclar: coding, diseño de sistemas de IA, experiencia práctica con LLMs y comunicación con clientes/stakeholders.

Marca las tareas cambiando `- [ ]` por `- [x]`, o ábrelas en la página de seguimiento.

## Semana 1 — Fundamentos de LLMs y prompting

- [ ] Explicar cómo funciona un LLM: tokens, embeddings, atención, ventana de contexto, temperatura/top-p
- [ ] Diferencias entre pre-training, fine-tuning, RLHF e instruction tuning
- [ ] Cuándo usar prompting vs RAG vs fine-tuning (y sus costos/trade-offs)
- [ ] Prompt engineering: system prompts, few-shot, chain-of-thought, salidas estructuradas (JSON schema)
- [ ] Limitaciones: alucinaciones, sesgo, prompt injection, fuga de datos; cómo mitigarlas
- [ ] Usar la API de un proveedor (Claude/OpenAI/Bedrock) con streaming y manejo de errores/reintentos
- [ ] Contar tokens y estimar costo/latencia de un caso de uso real
- [ ] Practicar: explicar LLMs, RAG y agentes a una persona no técnica en 2 minutos
- [ ] Resumen de la semana: escribir 5 cosas que aún no domino

## Semana 2 — RAG de principio a fin

- [ ] Pipeline RAG: ingesta → limpieza → chunking → embeddings → indexado → retrieval → generación
- [ ] Estrategias de chunking (tamaño, overlap, por estructura/semántico) y su impacto
- [ ] Modelos de embeddings: cómo elegirlos, dimensionalidad, multilingüe
- [ ] Bases vectoriales: pgvector, OpenSearch, Pinecone, Qdrant; índices HNSW/IVF y trade-offs
- [ ] Búsqueda híbrida (BM25 + vectorial), reranking, query rewriting, HyDE, metadata filtering
- [ ] Control de acceso en RAG: permisos por documento/usuario, multi-tenant
- [ ] Citar fuentes y manejar "no sé" cuando no hay contexto suficiente
- [ ] Construir un RAG mini (Python o Kotlin) sobre documentos propios y publicarlo
- [ ] Diagnosticar un mal RAG: ¿falla el retrieval o la generación? Checklist propio

## Semana 3 — Agentes, tool use y evaluación

- [ ] Agente = LLM + herramientas + bucle + memoria: explicarlo y dibujarlo
- [ ] Function/tool calling: definir esquemas, validar argumentos, manejar errores de herramientas
- [ ] Patrones: ReAct, plan-and-execute, router, multi-agente, human-in-the-loop
- [ ] MCP (Model Context Protocol): qué resuelve y cómo exponer una herramienta
- [ ] Frameworks: LangChain/LangGraph, LlamaIndex, Spring AI / LangChain4j; cuándo NO usar un framework
- [ ] Guardrails: validación de entradas/salidas, límites de pasos, presupuesto de tokens, permisos mínimos
- [ ] Evaluación: datasets de prueba, LLM-as-judge, métricas de RAG (faithfulness, relevance, recall@k)
- [ ] Evaluación de agentes: éxito de tarea, trayectorias, regresión al cambiar prompt/modelo
- [ ] Construir un agente con 2–3 herramientas y un conjunto de evals

## Semana 4 — IA en producción y AWS

- [ ] Latencia: streaming, caché semántica, prompt caching, modelos pequeños para tareas simples
- [ ] Costos: monitorear tokens por feature/cliente, límites y alertas
- [ ] Confiabilidad: timeouts, retries con backoff, fallback entre modelos/proveedores, rate limits
- [ ] Observabilidad de LLMs: trazas de prompts, versionado de prompts, logs sin datos sensibles
- [ ] Seguridad y privacidad: PII, retención de datos, prompt injection indirecta, auditoría
- [ ] AWS para IA: Bedrock, Knowledge Bases, SageMaker, OpenSearch Serverless, S3, Lambda, ECS/EKS
- [ ] AWS base: IAM (mínimo privilegio), VPC, SQS/SNS/EventBridge, API Gateway, Secrets Manager, CloudWatch
- [ ] Arquitectura asíncrona para tareas largas de IA (colas, jobs, webhooks, reintentos idempotentes)
- [ ] Infra como código (Terraform o CDK) y CI/CD para una app de IA
- [ ] Desplegar el mini-proyecto de RAG/agente en AWS y documentar la arquitectura

## Semana 5 — Backend, coding y system design

- [ ] Repasar Kotlin: null safety, data classes, coroutines/Flow, extension functions, sealed classes
- [ ] Repasar Java/Spring Boot: DI, transacciones, validación, testing, WebFlux vs MVC
- [ ] Repasar Python: tipado, asyncio, FastAPI/Pydantic, manejo de dependencias
- [ ] GraphQL: schema, resolvers, N+1 y DataLoader, paginación, subscriptions, vs REST
- [ ] SQL e índices; transacciones y aislamiento; Redis/caché
- [ ] LeetCode: 12–15 problemas (arrays/hash, árboles/grafos, heaps, DP básica) en el lenguaje de la entrevista
- [ ] System design: asistente de soporte con RAG sobre documentación interna
- [ ] System design: agente que automatiza un flujo de negocio con aprobación humana
- [ ] System design: pipeline de ingesta de documentos a gran escala con reindexado
- [ ] System design: plataforma interna para que varios equipos consuman LLMs (gateway, cuotas, evals)
- [ ] 2 mocks de system design hablando en voz alta (con amigo o grabado)

## Semana 6 — Rol de Solutions Engineer, comportamental y simulacros

- [ ] Preparar 3 proyectos de IA propios: problema, arquitectura, decisiones, resultados medibles, qué cambiarías
- [ ] Historia de "prototipo a producción": qué falló, cómo lo midieron, cómo lo arreglaron
- [ ] Practicar descubrimiento con cliente: preguntas para entender el problema antes de proponer una solución
- [ ] Practicar expectativas: explicar límites de la IA, riesgos y por qué no todo debe ser un LLM
- [ ] Preparar un demo corto (5 min) y manejar preguntas difíciles/fallos en vivo
- [ ] Preparar 6–8 historias STAR (conflicto, fallo, liderazgo, decisión técnica, incidente, logro)
- [ ] Preparar "cuéntame sobre ti" (90 s), "por qué esta empresa" y preguntas para el entrevistador
- [ ] Investigar la empresa: producto, clientes, stack de IA, competidores
- [ ] Si la entrevista es en inglés: practicar 2 mocks completos en inglés
- [ ] 2 mocks de coding con límite de tiempo + 1 mock comportamental
- [ ] Preparar el entorno: internet, editor, cámara, horario descansado

## Recursos sugeridos

- [ ] Documentación de Anthropic/OpenAI sobre prompt engineering, tool use y evals
- [ ] Docs de AWS Bedrock y Knowledge Bases
- [ ] "Designing Machine Learning Systems" (Chip Huyen) o su blog sobre LLMs en producción
- [ ] Curso corto de RAG/agentes (DeepLearning.AI) para consolidar vocabulario
- [ ] NeetCode 150 (selección de problemas por patrón)

## Reglas durante las prácticas

- Mide siempre: no digas "mejoró", di con qué dataset/métrica y cuánto.
- En diseño, empieza por requisitos, riesgos y evaluación, no por el modelo.
- Si no resuelves un problema en 25–30 min, mira la solución, entiéndela y vuelve a resolverlo a los 2 días.
