# 🔤 Glosario de testing · Español ↔ English

Los términos que más vas a escuchar en el día a día, con su equivalente en inglés. Muchos equipos de habla hispana usan directamente el término en inglés, por eso conviene conocer los dos.

Para definiciones formales, mirá el [glosario oficial de ISTQB](https://glossary.istqb.org/).

[A](#a) · [B](#b) · [C](#c) · [D](#d) · [E](#e) · [F](#f) · [H](#h) · [I](#i) · [M](#m) · [O](#o) · [P](#p) · [R](#r) · [S](#s) · [T](#t) · [V](#v)

---

<a name="a"></a>
### A

| Español | English | Qué significa |
| --- | --- | --- |
| Aserción | Assertion | La verificación dentro de un test que compara el resultado real con el esperado. Si no se cumple, el test falla. |
| Automatización de pruebas | Test automation | Usar código o herramientas para ejecutar pruebas sin intervención manual. |
| Ambiente / entorno de pruebas | Test environment | La infraestructura donde se ejecutan las pruebas (QA, staging, preproducción). |

<a name="b"></a>
### B

| Español | English | Qué significa |
| --- | --- | --- |
| BDD (desarrollo guiado por comportamiento) | Behavior-Driven Development | Práctica que describe el comportamiento esperado en lenguaje natural (Given/When/Then) antes de implementarlo. |
| Bug / defecto | Bug / defect | Una diferencia entre el comportamiento real y el esperado del software. |

<a name="c"></a>
### C

| Español | English | Qué significa |
| --- | --- | --- |
| Caja blanca | White-box testing | Diseñar pruebas mirando el código y la estructura interna. |
| Caja negra | Black-box testing | Diseñar pruebas solo a partir de entradas, salidas y requisitos, sin ver el código. |
| Caso de prueba | Test case | Conjunto de precondiciones, pasos, datos y resultado esperado para verificar algo concreto. |
| Cobertura | Coverage | Qué proporción del código o de los requisitos ejercitan las pruebas. Alta cobertura no garantiza buenos tests. |
| Criterios de aceptación | Acceptance criteria | Las condiciones que una historia de usuario tiene que cumplir para considerarse terminada. |
| Contrato (testing de) | Contract testing | Verificar que un consumidor y un proveedor de una API siguen de acuerdo en el formato de los mensajes. |

<a name="d"></a>
### D

| Español | English | Qué significa |
| --- | --- | --- |
| Datos de prueba | Test data | La información que se usa como entrada o estado inicial de una prueba. |
| Doble de prueba | Test double | Objeto que reemplaza una dependencia real en un test. Incluye *mocks*, *stubs*, *fakes* y *spies*. |

<a name="e"></a>
### E

| Español | English | Qué significa |
| --- | --- | --- |
| E2E (de punta a punta) | End-to-end testing | Probar un flujo completo como lo haría un usuario, atravesando todas las capas del sistema. |
| Estrategia de pruebas | Test strategy | El enfoque general: qué se prueba, a qué nivel, con qué herramientas y con qué prioridad. |
| Evaluación (de LLMs) | Evals | Medir la calidad de las respuestas de un modelo de IA con métricas como relevancia, fidelidad o alucinación. |

<a name="f"></a>
### F

| Español | English | Qué significa |
| --- | --- | --- |
| Falso negativo | False negative | El test pasa, pero el bug existe. El más peligroso porque da falsa confianza. |
| Falso positivo | False positive | El test falla, pero no hay ningún bug real. |
| Flaky / inestable | Flaky test | Un test que a veces pasa y a veces falla sin que cambie el código. |

<a name="h"></a>
### H

| Español | English | Qué significa |
| --- | --- | --- |
| Heurística | Heuristic | Una regla práctica y falible que ayuda a decidir qué probar. Muy usada en testing exploratorio. |

<a name="i"></a>
### I

| Español | English | Qué significa |
| --- | --- | --- |
| Integración (prueba de) | Integration testing | Verificar que dos o más componentes funcionan bien juntos. |
| Inyección de prompts | Prompt injection | Ataque que manipula las instrucciones de un LLM a través de la entrada del usuario o de contenido externo. |

<a name="m"></a>
### M

| Español | English | Qué significa |
| --- | --- | --- |
| Mock | Mock | Doble de prueba que además verifica cómo fue llamado (con qué argumentos, cuántas veces). |
| Mutación (testing de) | Mutation testing | Introducir pequeños cambios en el código para ver si los tests los detectan. Mide la calidad de los tests. |

<a name="o"></a>
### O

| Español | English | Qué significa |
| --- | --- | --- |
| Oráculo de prueba | Test oracle | La fuente que te dice cuál es el resultado correcto: un requisito, otro sistema, el sentido común. |

<a name="p"></a>
### P

| Español | English | Qué significa |
| --- | --- | --- |
| Page Object | Page Object Model (POM) | Patrón de automatización que encapsula cada página en una clase, para no repetir selectores en los tests. |
| Particiones de equivalencia | Equivalence partitioning | Agrupar entradas que el sistema debería tratar igual y probar un valor por grupo. |
| Pirámide de tests | Test pyramid | Modelo que sugiere muchos tests unitarios, menos de integración y pocos E2E. |
| Plan de pruebas | Test plan | Documento con el alcance, el enfoque, los recursos y el cronograma de las pruebas. |
| Prioridad | Priority | Qué tan urgente es arreglar un bug para el negocio. No siempre coincide con la severidad. |
| Prueba de carga | Load testing | Medir cómo responde el sistema con la cantidad de usuarios esperada. |
| Prueba de estrés | Stress testing | Llevar el sistema más allá de su capacidad para ver cómo y dónde falla. |
| Prueba exploratoria | Exploratory testing | Diseñar y ejecutar pruebas al mismo tiempo, aprendiendo del sistema mientras se prueba. |
| Prueba de humo | Smoke testing | Un set mínimo de pruebas para confirmar que lo básico funciona antes de seguir probando. |
| Prueba unitaria | Unit testing | Probar una unidad pequeña de código (función, clase) aislada del resto. |

<a name="r"></a>
### R

| Español | English | Qué significa |
| --- | --- | --- |
| Regresión | Regression testing | Volver a probar lo que ya funcionaba para confirmar que un cambio no lo rompió. |
| Red teaming | Red teaming | Atacar un sistema a propósito, con mentalidad de adversario, para encontrar vulnerabilidades. |
| Reporte de bug | Bug report | Descripción de un defecto con pasos para reproducirlo, resultado esperado, resultado real y evidencia. |

<a name="s"></a>
### S

| Español | English | Qué significa |
| --- | --- | --- |
| Selector / localizador | Selector / locator | La forma de encontrar un elemento en la página (rol, texto, `data-testid`, CSS, XPath). |
| Severidad | Severity | Cuánto impacto técnico tiene un bug. |
| Shift-left | Shift-left testing | Mover las pruebas lo más temprano posible en el ciclo de desarrollo. |
| Stub | Stub | Doble de prueba que devuelve respuestas fijas, sin verificar cómo fue llamado. |

<a name="t"></a>
### T

| Español | English | Qué significa |
| --- | --- | --- |
| TDD (desarrollo guiado por pruebas) | Test-Driven Development | Escribir primero el test que falla, después el código mínimo que lo hace pasar y, por último, refactorizar. |
| Trazabilidad | Traceability | Poder vincular cada requisito con sus pruebas y sus defectos. |

<a name="v"></a>
### V

| Español | English | Qué significa |
| --- | --- | --- |
| Valores límite | Boundary value analysis | Probar justo en los bordes de cada rango (mínimo, máximo y uno de cada lado), donde suelen aparecer los bugs. |
| Validación | Validation | ¿Construimos el producto correcto? Responde a la necesidad real del usuario. |
| Verificación | Verification | ¿Construimos el producto correctamente? Cumple con la especificación. |

---

¿Falta un término? [Proponelo acá](https://github.com/Nicolopez603/recursos-testing/issues/new?template=nuevo-recurso.yml) o hacé un PR siguiendo la [guía para contribuir](CONTRIBUTING.md).

[⬅ Volver al README](README.md)
