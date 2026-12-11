# Plan de preparación: Entrevista Software Engineer Backend

Plan de 6 semanas (≈1.5–2 h/día entre semana, 3 h el fin de semana). Ajusta la duración según la fecha de tu entrevista: si tienes menos tiempo, prioriza las semanas 1, 2, 4 y 6.

Marca las tareas cambiando `- [ ]` por `- [x]`, o ábrelas en la página de seguimiento (progreso guardado en tu navegador).

## Semana 1 — Fundamentos de lenguaje y estructuras de datos

- [ ] Repasar Java: colecciones (HashMap, TreeMap, ArrayList, LinkedList, Deque, PriorityQueue) y su complejidad
- [ ] Repasar Java: equals/hashCode, inmutabilidad, generics, streams, Optional
- [ ] Repasar Java: manejo de excepciones, try-with-resources, records
- [ ] Concurrencia básica: threads, Runnable/Callable, ExecutorService, CompletableFuture
- [ ] Concurrencia: synchronized, volatile, locks, ConcurrentHashMap, deadlocks y race conditions
- [ ] JVM: heap/stack, garbage collection, memory leaks típicos
- [ ] Big-O: explicar complejidad de tiempo y espacio de lo que escribes
- [ ] LeetCode: 5 problemas de Arrays/Strings (Two Sum, Valid Anagram, Group Anagrams, etc.)
- [ ] LeetCode: 5 problemas de HashMap/Sets
- [ ] Resumen de la semana: escribir 5 cosas que aún no domino

## Semana 2 — Algoritmos (patrones de entrevista)

- [ ] Two pointers y sliding window (4 problemas)
- [ ] Stack y queue (3 problemas)
- [ ] Linked lists (3 problemas)
- [ ] Binary search (3 problemas)
- [ ] Árboles y recorridos BFS/DFS (5 problemas)
- [ ] Grafos: BFS/DFS, detección de ciclos, topological sort (3 problemas)
- [ ] Heaps / Top-K (3 problemas)
- [ ] Recursión y backtracking (3 problemas)
- [ ] Programación dinámica básica: fibonacci, climbing stairs, coin change, knapsack (4 problemas)
- [ ] Mock coding interview (45 min, hablando en voz alta)

## Semana 3 — Bases de datos

- [ ] SQL: JOINs (inner, left, right, full), GROUP BY, HAVING, subqueries, CTEs
- [ ] SQL: window functions (ROW_NUMBER, RANK, LAG/LEAD, SUM OVER)
- [ ] 10 ejercicios SQL (LeetCode/HackerRank) incluyendo "segundo salario más alto" y duplicados
- [ ] Índices: B-tree, índices compuestos, covering index, cuándo NO indexar
- [ ] Leer un `EXPLAIN` / plan de ejecución y optimizar una query lenta
- [ ] Transacciones: ACID, niveles de aislamiento, dirty/phantom reads, locks
- [ ] Normalización vs desnormalización; diseño de un esquema (e-commerce, reservas)
- [ ] Problema N+1 y cómo evitarlo con el ORM (JPA/Hibernate)
- [ ] NoSQL: cuándo usar document/key-value/columnar; Redis y casos de uso
- [ ] CAP theorem y consistencia eventual explicados con un ejemplo propio

## Semana 4 — Diseño de APIs, arquitectura y sistemas distribuidos

- [ ] REST: verbos, códigos de estado, idempotencia, versionado, paginación, filtros
- [ ] Autenticación/autorización: sesiones vs JWT, OAuth2, OIDC
- [ ] Seguridad básica: OWASP Top 10, SQL injection, CSRF, XSS, rate limiting
- [ ] Spring Boot: inyección de dependencias, ciclo de vida de beans, transacciones, validación
- [ ] Testing: unitario, integración, mocks, testcontainers, pirámide de tests
- [ ] Mensajería: Kafka/RabbitMQ, at-least-once vs exactly-once, idempotent consumers
- [ ] Caching: estrategias (cache-aside, write-through), invalidación, TTL, cache stampede
- [ ] Microservicios vs monolito; patrones: API Gateway, circuit breaker, retry con backoff, saga, outbox
- [ ] Observabilidad: logs estructurados, métricas, tracing, SLI/SLO
- [ ] Construir un mini-proyecto con una API REST + DB + cache + tests y publicarlo

## Semana 5 — System design

- [ ] Marco de respuesta: requisitos → estimaciones → API → modelo de datos → arquitectura → cuellos de botella
- [ ] Conceptos: load balancers, escalado horizontal/vertical, sharding, replicación, consistent hashing
- [ ] Diseñar un acortador de URLs
- [ ] Diseñar un rate limiter
- [ ] Diseñar un sistema de notificaciones
- [ ] Diseñar un feed / timeline
- [ ] Diseñar un sistema de reservas (concurrencia, doble reserva)
- [ ] Diseñar un sistema de procesamiento de pagos (idempotencia, reconciliación)
- [ ] Hacer 2 mocks de system design con un amigo o grabándome
- [ ] Revisar mis proyectos reales y preparar el diagrama de arquitectura de uno

## Semana 6 — Comportamental, repaso y simulacros

- [ ] Preparar 6–8 historias STAR (conflicto, fallo, liderazgo, decisión técnica, incidente en producción, logro)
- [ ] Preparar "cuéntame sobre ti" (90 segundos) y "por qué esta empresa"
- [ ] Preparar preguntas inteligentes para el entrevistador
- [ ] Investigar la empresa: producto, stack, noticias, cultura
- [ ] Repasar mis errores: rehacer los problemas que fallé
- [ ] 3 mocks de coding completos con tiempo límite
- [ ] 1 mock de entrevista comportamental
- [ ] Practicar explicar un proyecto mío de punta a punta (decisiones, trade-offs, qué cambiaría)
- [ ] Preparar el entorno: internet, editor, cámara, agua, horario descansado
- [ ] Dormir bien la noche anterior

## Recursos sugeridos

- [ ] NeetCode 150 (lista de problemas por patrón)
- [ ] "Designing Data-Intensive Applications" (capítulos 1–3, 5–7, 11)
- [ ] ByteByteGo / System Design Primer (GitHub)
- [ ] Mock interviews: Pramp, interviewing.io o con colegas

## Reglas durante las prácticas

- Habla en voz alta mientras resuelves: aclara requisitos, propón fuerza bruta, luego optimiza.
- Si no resuelves un problema en 25–30 min, mira la solución, entiéndela y vuelve a resolverlo a los 2 días.
- Lleva un registro de errores recurrentes y revísalo cada semana.
