<p align="center">
  <img src="assets/banner.svg" alt="Recursos sobre Testing: material curado de QA y testing en español e inglés" width="100%">
</p>

<p align="center">
  <a href="https://github.com/Nicolopez603/recursos-testing/actions/workflows/links.yml"><img src="https://github.com/Nicolopez603/recursos-testing/actions/workflows/links.yml/badge.svg" alt="Chequeo de links"></a>
  <a href="https://github.com/Nicolopez603/recursos-testing/stargazers"><img src="https://img.shields.io/github/stars/Nicolopez603/recursos-testing?style=flat&color=yellow" alt="Stars"></a>
  <a href="https://github.com/Nicolopez603/recursos-testing/commits/main"><img src="https://img.shields.io/github/last-commit/Nicolopez603/recursos-testing?label=%C3%BAltima%20actualizaci%C3%B3n" alt="Última actualización"></a>
  <a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/PRs-bienvenidos-brightgreen" alt="PRs bienvenidos"></a>
</p>

<p align="center">
  <b>Una lista curada de recursos para aprender y crecer en testing y QA.</b><br>
  Cursos, libros, sitios para practicar, herramientas, IA aplicada al testing, comunidades y referentes.<br>
  <i>A curated list of software testing &amp; QA resources, in Spanish and English.</i>
</p>

> [!TIP]
> **¿Recién empezás?** Andá directo a la [ruta de aprendizaje](#ruta). **¿Ya trabajás en QA?** Mirá [IA aplicada al Testing](#ia) y [Herramientas](#herramientas).
>
> Todos los links se verifican automáticamente cada semana. Si encontrás uno roto, [avisanos acá](https://github.com/Nicolopez603/recursos-testing/issues/new?template=link-roto.yml).

- 📖 También en **Notion**: [Recursos de Testing](https://apuntesdenico.notion.site/Recursos-de-Testing-Testing-Resources-19c6ab34612047e4aa6fd5da376662bd)
- ⭐ Si te sirvió, dejale una estrella al repo. Ayuda a que llegue a más gente.
- 🤝 ¿Conocés un recurso que falta? Leé la [guía para contribuir](CONTRIBUTING.md).

**Idioma de cada recurso:** <img src="assets/es.png" width="20" alt="ES"> Español · <img src="assets/en.png" width="20" alt="EN"> English

---

## Contenido

| | Sección | Qué vas a encontrar |
| :-: | --- | --- |
| 🧭 | [Ruta de aprendizaje](#ruta) | Por dónde empezar, paso a paso |
| 📐 | [Fundamentos y certificaciones](#fundamentos) | ISTQB, glosario, pirámide de tests, metodologías |
| 🗺️ | [Roadmap](#roadmap) | El mapa completo del rol de QA |
| 🎓 | [Cursos y tutoriales gratuitos](#cursos) | Teoría y práctica sin costo |
| 📚 | [Libros](#libros) | Clásicos y novedades |
| 🏋️ | [Material para practicar](#practicar) | Web, API, mobile, performance, seguridad e IA |
| 🛠️ | [Herramientas](#herramientas) | E2E, API, unit, performance, seguridad, accesibilidad y más |
| 🤖 | [IA aplicada al Testing](#ia) | Agentes, MCP, evaluación y seguridad de LLMs |
| 👥 | [Referentes](#referentes) | A quién seguir |
| 📰 | [Blogs y newsletters](#blogs) | Para leer cada semana |
| 🎙️ | [Podcasts](#podcasts) | Para escuchar |
| 💬 | [Comunidades y eventos](#comunidades) | Slack, Discord, conferencias |
| 🎤 | [Talks y webinars](#talks) | Charlas grabadas |
| 🔤 | [Glosario ES/EN](GLOSARIO.md) | Los términos que más se usan, en los dos idiomas |
| 🤝 | [Contribuir](#contribuir) | Cómo sumar recursos |

---

<a name="ruta"></a>
## 🧭 Ruta de aprendizaje

Un camino sugerido usando solo recursos de esta lista. No hace falta hacerlo en orden estricto, pero cada paso se apoya en el anterior.

| Paso | Qué aprender | Con qué |
| :-: | --- | --- |
| 1 | **Fundamentos:** qué es testear, niveles y tipos de prueba, técnicas de diseño | [Syllabus ISTQB CTFL v4.0](#fundamentos) · [La pirámide de tests](https://martinfowler.com/articles/practical-test-pyramid.html) · [Glosario](GLOSARIO.md) |
| 2 | **Testing exploratorio:** encontrar bugs pensando, no siguiendo un guion | *Explore It!* ([Libros](#libros)) · [Black Box Puzzles](http://blackboxpuzzles.workroomprds.com/) · [Parking Calculator](https://www.shino.de/parkcalc/) |
| 3 | **APIs:** HTTP, REST, códigos de estado, autenticación | [Bruno](https://www.usebruno.com/) o [Postman](https://www.postman.com/) · [Restful-Booker](https://restful-booker.herokuapp.com/) · [API Challenges](https://apichallenges.eviltester.com/) |
| 4 | **Programación básica + automatización web** | [Playwright](https://playwright.dev/) · [Practice Software Testing](https://practicesoftwaretesting.com/) · [Sauce Demo](https://www.saucedemo.com/) |
| 5 | **CI/CD:** que tus tests corran solos en cada cambio | [Tutorial de GitHub Actions](#cursos) · [Docs de GitHub Actions](https://docs.github.com/es/actions) |
| 6 | **Especializarte** en lo que más te guste | Performance con [k6](https://k6.io/) + [QuickPizza](https://quickpizza.grafana.com/) · Seguridad con [Web Security Academy](https://portswigger.net/web-security) · [IA aplicada al testing](#ia) |

---

<a name="fundamentos"></a>
## 📐 Fundamentos y certificaciones

### Teoría que todo QA debería conocer

- [La pirámide de tests práctica](https://martinfowler.com/articles/practical-test-pyramid.html) <img src="assets/en.png" width="20" alt="EN"> - Artículo de Ham Vocke en el sitio de Martin Fowler. Explica cuántos tests de cada nivel (unit, integración, UI) conviene tener y por qué.
- [Glosario oficial ISTQB](https://glossary.istqb.org/) <img src="assets/es.png" width="20" alt="ES"> <img src="assets/en.png" width="20" alt="EN"> - Definiciones estándar de la industria, con versión en español.
- [Rapid Software Testing](https://rapid-software-testing.com/) <img src="assets/en.png" width="20" alt="EN"> - Metodología de James Bach y Michael Bolton centrada en el pensamiento crítico y el contexto, en lugar de procesos rígidos.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) <img src="assets/en.png" width="20" alt="EN"> - La guía de referencia para testear la seguridad de aplicaciones web.
- [Glosario de este repo](GLOSARIO.md) <img src="assets/es.png" width="20" alt="ES"> <img src="assets/en.png" width="20" alt="EN"> - Los términos más usados en el día a día, con su equivalente en inglés.

### Certificaciones ISTQB

| Certificación | Para quién | Nota |
| --- | --- | --- |
| [CTFL v4.0 - Foundation Level](https://istqb.org/certifications/certified-tester-foundation-level-ctfl-v4-0/) | Todos. Es la base y el requisito previo de las demás | Disponible en español |
| [CT-AI v2.0 - AI Testing](https://istqb.org/certifications/artificial-inteligence-tester/) | Quien testea sistemas basados en IA (machine learning, LLMs) | Requiere CTFL |
| [CT-GenAI - Testing with Generative AI](https://isqi.org/ISTQB-Certified-Tester-Testing-with-Generative-AI-CT-GenAI/CT-GenAI) | Quien usa IA generativa para testear | Requiere CTFL. Syllabus v1.1 (abril 2026), disponible en español |

> [!NOTE]
> Las certificaciones ayudan a ordenar conceptos y a pasar filtros de RR. HH., pero no reemplazan la práctica. Usá el syllabus como mapa de estudio, aunque no rindas el examen.

---

<a name="roadmap"></a>
## 🗺️ Roadmap

Testing es una parte esencial del ciclo de vida de cualquier producto: los resultados tienen que coincidir con lo esperado y resolver la necesidad para la que se creó. Un buen QA entiende cómo se integran los componentes del software y tiene la curiosidad para romperlos antes que el usuario.

- [QA Engineer Roadmap - roadmap.sh](https://roadmap.sh/qa) <img src="assets/en.png" width="20" alt="EN"> - Roadmap interactivo y mantenido por la comunidad: fundamentos, automatización, API, performance, seguridad y CI/CD. Se actualiza todos los años.
- [QA Projects - roadmap.sh](https://roadmap.sh/qa/projects) <img src="assets/en.png" width="20" alt="EN"> - Ideas de proyectos para practicar, de principiante a avanzado. Ideal para armar portfolio.

---

<a name="cursos"></a>
## 🎓 Cursos y tutoriales gratuitos

### Testing manual y fundamentos

| Curso | Idioma |
| --- | :-: |
| [Curso: API al Grano](https://www.youtube.com/watch?v=OFnXHvK2A0I&list=PLLYWsphuMYKvII5bbgZKbSHLQzg2_MrK0) | <img src="assets/es.png" width="20" alt="ES"> |
| [Curso: Documentación en Testing](https://www.youtube.com/watch?v=laawNIdX9js&list=PLWkxwEHYPPt0SNGj4h-FCMm5VZYCYhPT9) | <img src="assets/es.png" width="20" alt="ES"> |
| [Curso: SQL](https://www.youtube.com/playlist?list=PLD7eg3qMJCTGGAeI8uleZW0S1dIPpf83O) | <img src="assets/es.png" width="20" alt="ES"> |
| [Curso: Básico de T-SQL](https://www.youtube.com/playlist?list=PLvvCS7ui1Q64ZMPk27cK9IMwjtGlGxUuS) | <img src="assets/es.png" width="20" alt="ES"> |
| [Curso: Jira](https://www.youtube.com/watch?v=qu5A7KUuuMA&list=PLLYWsphuMYKsE9rW_NDwmEoEYnfi99LdO) | <img src="assets/es.png" width="20" alt="ES"> |
| [Curso: Jira para Testers](https://www.youtube.com/watch?v=LeRxpTy-eNU&list=PLqjBJxfhRo93j22-HMybkUriF86hPhyQp) | <img src="assets/es.png" width="20" alt="ES"> |
| [Curso: Testing Manual](https://www.youtube.com/watch?v=9zXC5fz3QtA&list=PLqjBJxfhRo93lBtxw4wiGN5HTNNstdNfT) | <img src="assets/es.png" width="20" alt="ES"> |
| [ISTQB - Foundation Level](https://www.youtube.com/playlist?list=PL2TAY4y5YTPX7Vi8UuOMCOLe0b47T4qHe) | <img src="assets/es.png" width="20" alt="ES"> |

### Automatización

| Curso | Idioma |
| --- | :-: |
| [Curso: Automatizando API con Python](https://www.youtube.com/watch?v=6r2M1FEMauw&list=PLjM3-neCG6qzdWgTNCszZTBwVG7Ob75S-) | <img src="assets/es.png" width="20" alt="ES"> |
| [Tutorial: Appium + WebDriverIO](https://www.youtube.com/watch?v=rWada6_2p6U) | <img src="assets/es.png" width="20" alt="ES"> |
| [Curso: Cypress](https://www.youtube.com/watch?v=drzcQ3Tt1hU&list=PLjM3-neCG6qxbI9lGKq2i0Co4kkAPWI0a) | <img src="assets/es.png" width="20" alt="ES"> |
| [Tutorial: Cypress, web testing desde 0](https://www.youtube.com/watch?v=IPn4Qo9GokE&t=3329s) | <img src="assets/es.png" width="20" alt="ES"> |
| [Tutorial: GitHub Actions desde 0](https://www.youtube.com/watch?v=cVfx7GWC-yk) | <img src="assets/es.png" width="20" alt="ES"> |
| [Curso: JMeter desde 0](https://www.youtube.com/watch?v=E2zwM8s7thY&list=PLWkxwEHYPPt2pHcsxG7MSmgt5Z5NlBq39) | <img src="assets/es.png" width="20" alt="ES"> |
| [Tutorial: Postman + Newman](https://www.youtube.com/watch?v=G3Y9LVbS8rY) | <img src="assets/es.png" width="20" alt="ES"> |
| [Tutorial: REST Assured para API testing](https://www.youtube.com/watch?v=gNTOF4Th7X0) | <img src="assets/es.png" width="20" alt="ES"> |
| [Curso: Selenium Con Python](https://www.youtube.com/watch?v=g0hiM8ZVPMg&list=PLjM3-neCG6qx4RFeq2X-TpWS_tJTk1qZP) | <img src="assets/es.png" width="20" alt="ES"> |
| [Curso: Selenium con Java](https://www.youtube.com/watch?v=sZJdlrV2sds&list=PLjM3-neCG6qwYzuAGvZrRnhJ2tt-4WiG4) | <img src="assets/es.png" width="20" alt="ES"> |
| [Curso: TestNG](https://www.youtube.com/watch?v=ziBk-qh6VjU&list=PLjM3-neCG6qzUz5uX8c_L0AodhJdTn3Tp) | <img src="assets/es.png" width="20" alt="ES"> |
| [Curso: UnitTest](https://www.youtube.com/watch?v=1UtkZHHOBWo&list=PLjM3-neCG6qzC-1vbOoEHMGT3kkhrnfCt) | <img src="assets/es.png" width="20" alt="ES"> |
| [Course: Cypress](https://www.youtube.com/watch?v=uIX8nHBfo-o&list=PLYDwWPRvXB8-8LG2hZv25HO6C3w_vezZb) | <img src="assets/en.png" width="20" alt="EN"> |
| [Course: Docker](https://www.youtube.com/watch?v=5I6AKxrCHBI&list=PLYDwWPRvXB8-XKYMt3BDOjyGgdwOwIubc) | <img src="assets/en.png" width="20" alt="EN"> |
| [Course: Jenkins](https://www.youtube.com/watch?v=3Ax9bcj3OrM&list=PLYDwWPRvXB89p_NxZJSjsldRR0vUdv3-g) | <img src="assets/en.png" width="20" alt="EN"> |
| [Course: Postman](https://www.youtube.com/watch?v=imwPHA7bXDM&list=PLYDwWPRvXB8-3QhgZvW1xOE-T-I2W7iDx) | <img src="assets/en.png" width="20" alt="EN"> |
| [Course: TestCafe](https://www.youtube.com/watch?v=wbJZd9CuVM4&list=PLYDwWPRvXB8_TDgPmQyMNjN6gaI8yS7KQ) | <img src="assets/en.png" width="20" alt="EN"> |
| [Multiple-Courses: TAU](https://testautomationu.applitools.com/) | <img src="assets/en.png" width="20" alt="EN"> |
| [Multiple-Courses: AutomationStepByStep](https://automationstepbystep.com/) | <img src="assets/en.png" width="20" alt="EN"> |

### Plataformas con muchos cursos

- [Test Automation University](https://testautomationu.applitools.com/) <img src="assets/en.png" width="20" alt="EN"> - Decenas de cursos gratis de Selenium, Cypress, Playwright, Appium, API y más. Incluye un curso nuevo de Playwright con IA agéntica.
- [Web Security Academy (PortSwigger)](https://portswigger.net/web-security) <img src="assets/en.png" width="20" alt="EN"> - El mejor material gratis para aprender testing de seguridad web, con laboratorios interactivos.
- [Documentación oficial de Playwright](https://playwright.dev/docs/intro) <img src="assets/en.png" width="20" alt="EN"> - Probablemente el mejor "curso" de Playwright: completa, con ejemplos y actualizada en cada versión.
- [k6 Learning Hub](https://grafana.com/docs/learning-hub/) <img src="assets/en.png" width="20" alt="EN"> - Rutas guiadas de Grafana para aprender performance testing con k6.
- [AutomationStepByStep](https://automationstepbystep.com/) <img src="assets/en.png" width="20" alt="EN"> - Cursos cortos de muchas herramientas, ideales para arrancar.

---

<a name="libros"></a>
## 📚 Libros

### En español

| Libro | Autor | Nota |
| --- | --- | --- |
| [Introducción a las Pruebas de Sistemas de Información](https://www.federico-toledo.com/libro-de-testing-introduccion-a-las-pruebas-de-sistemas-de-informacion/) | Federico Toledo | **Gratis.** Ideal para empezar |
| [Cómo ser un Tester: Introducción a las Pruebas de Software](https://www.amazon.es/dp/1791767931) | - | Introducción práctica |
| Calidad en el desarrollo de software | Guillermo Pantaleo | Calidad de punta a punta |
| Agile Testing Condensed (edición en español) | Janet Gregory y Lisa Crispin | Versión corta de los clásicos de testing ágil |

### En inglés

**Los clásicos**

| Libro | Autor | Por qué leerlo |
| --- | --- | --- |
| [Lessons Learned in Software Testing](https://www.amazon.co.uk/dp/0471081124) | Kaner, Bach, Pettichord | Lecciones cortas que siguen vigentes |
| [Explore It!](https://pragprog.com/titles/ehxta/explore-it/) | Elisabeth Hendrickson | El mejor libro sobre testing exploratorio |
| [Agile Testing: A Practical Guide](https://www.amazon.co.uk/dp/0321534468) | Lisa Crispin, Janet Gregory | Cómo trabaja un tester en un equipo ágil |
| [The Domain Testing Workbook](https://www.amazon.co.uk/dp/0989811905) | Cem Kaner y otros | Particiones de equivalencia y valores límite a fondo |
| [Fifty Quick Ideas to Improve Your Tests](https://www.amazon.co.uk/dp/0993088112) | Gojko Adzic y otros | Ideas concretas, ideal para argumentar mejoras |
| [Perfect Software and Other Illusions about Testing](https://leanpub.com/perfectsoftware) | Gerald Weinberg | Qué puede y qué no puede hacer el testing |
| [Thinking, Fast and Slow](https://www.amazon.co.uk/dp/0141033576) | Daniel Kahneman | Sesgos y toma de decisiones: experimentos = tests |

**Novedades**

| Libro | Autor | Por qué leerlo |
| --- | --- | --- |
| [Taking Testing Seriously](https://www.oreilly.com/library/view/taking-testing-seriously/9781394253197/) | James Bach, Michael Bolton | **2025.** El primer libro que explica la metodología Rapid Software Testing completa |
| [Unit Testing: Principles, Practices, and Patterns](https://www.manning.com/books/unit-testing) | Vladimir Khorikov | Qué hace bueno a un test unitario |
| [The Art of Unit Testing, 3rd Edition](https://www.manning.com/books/the-art-of-unit-testing-third-edition) | Roy Osherove, Vladimir Khorikov | De tus primeros tests a suites mantenibles |
| [Effective Software Testing](https://www.manning.com/books/effective-software-testing) | Maurício Aniche | Testing sistemático para developers |
| [Testing Web APIs](https://www.manning.com/books/testing-web-apis) | Mark Winteringham | Estrategia y automatización de APIs |
| [Testing JavaScript Applications](https://www.manning.com/books/testing-javascript-applications) | Lucas da Costa | Herramientas y técnicas para JS |
| [Chaos Engineering](https://www.manning.com/books/chaos-engineering) | Mikolaj Pawlikowski | Experimentos controlados de fallas |
| [A Frontend Web Developer's Guide to Testing](https://www.amazon.com/dp/B09TKYS7Y1) | Eran Kinsbruner | Comparativa de frameworks E2E modernos |
| [Accelerating Software Quality](https://www.amazon.com/dp/B08FKWD2TR) | Eran Kinsbruner | ML e IA en la era DevOps |

**Usabilidad y UX**

| Libro | Autor | Por qué leerlo |
| --- | --- | --- |
| [Don't Make Me Think](https://www.amazon.co.uk/dp/0321965515) | Steve Krug | La base del testing de usabilidad |
| [UI is Communication](https://www.amazon.co.uk/dp/0123969808) | Everett McKay | Cómo hacer interfaces intuitivas |

---

<a name="practicar"></a>
## 🏋️ Material para practicar

> [!WARNING]
> Son entornos **compartidos**. No corras pruebas de carga pesadas ni ataques automáticos contra ellos. Para eso, levantá la app en local cuando el proyecto lo permita.

### 🌐 Web

| Sitio | Ideal para |
| --- | --- |
| [Practice Software Testing (Toolshop)](https://practicesoftwaretesting.com/) | E-commerce moderno con UI + API + Swagger, y versiones con bugs a propósito |
| [Sauce Demo](https://www.saucedemo.com/) | Usuarios preconfigurados que cambian el comportamiento (lento, bloqueado, con errores) |
| [The Internet](https://the-internet.herokuapp.com/) | Casos difíciles: iframes, shadow DOM, alertas, drag & drop |
| [Test Pages (EvilTester)](https://testpages.eviltester.com/) | Páginas para practicar automatización y exploración |
| [UI Testing Playground](http://www.uitestingplayground.com/) | Las trampas típicas de automatización: esperas, IDs dinámicos, overlays |
| [Automation Exercise](https://www.automationexercise.com/) | E-commerce con API y casos de prueba de ejemplo |
| [Restful-Booker Platform](https://automationintesting.online/) | App de reservas con frontend en React y API |
| [Thinking Tester Contact List](https://thinking-tester-contact-list.herokuapp.com/) | App simple con API documentada |
| [Coffee Cart](https://coffee-cart.app/) | App chica, ideal para tu primer framework de automatización |
| [OrangeHRM Demo](https://opensource-demo.orangehrmlive.com/) | Sistema de RR. HH. con formularios y tablas complejas |
| [Playwright TodoMVC Demo](https://demo.playwright.dev/todomvc/) | La TodoMVC que usa la documentación de Playwright |
| [LetCode](https://letcode.in/test) | Muchos ejemplos de elementos para practicar E2E |
| [Parabank](https://parabank.parasoft.com/) | Banco de prueba con servicios SOAP y REST |
| [XYZ Bank](https://www.globalsqa.com/angularJs-protractor/BankingProject/#/login) | Banco de ejemplo escrito en Angular |
| [Demo OpenCart](https://demo.opencart.com/) | Demo open source de un e-commerce |
| [Presta Shop](https://demo.prestashop.com/) | Otro e-commerce de demo |
| [QA Automation Practice](https://qa-automation-practice.netlify.app/) | HTML y endpoints REST para practicar |
| [Basic Calculator](https://testsheepnz.github.io/BasicCalculator.html) | Calculadora con bugs: ¿tus tests los encuentran todos? |
| [Automate Now Sandbox](https://automatenow.io/sandbox-automation-testing-practice-website/) | Controles típicos de UI en una sola página |
| [The Lab (Boozang)](http://thelab.boozang.com/) | Ejercicios originales de automatización |
| [Travel Agileway](http://travel.agileway.net/login) | App de viajes con escenarios para explorar |
| [Polymer Shop](https://shop.polymer-project.org/) | E-commerce con Web Components |
| [TodoMVC](https://todomvc.com/) | La misma app en muchos frameworks de JavaScript |

### 🔍 Testing exploratorio

| Sitio | Ideal para |
| --- | --- |
| [Black Box Puzzles](http://blackboxpuzzles.workroomprds.com/) | Acertijos para descubrir cómo funciona algo sin ver el código |
| [Parking Calculator](https://www.shino.de/parkcalc/) | Una calculadora llena de bugs |
| [Todo List con bugs](http://todolist.james.am/) | Lista de tareas con errores a propósito |

### 🔌 API

| Sitio | Ideal para |
| --- | --- |
| [Restful-Booker](https://restful-booker.herokuapp.com/) | Reservas con autenticación y buena documentación |
| [API Challenges (EvilTester)](https://apichallenges.eviltester.com/) | Desafíos guiados que te enseñan a testear una API |
| [Practice Software Testing API](https://api.practicesoftwaretesting.com/api/documentation) | API REST con Swagger detrás del Toolshop |
| [Swagger Petstore](https://petstore.swagger.io/) | El ejemplo clásico de OpenAPI |
| [Automation Exercise API](https://www.automationexercise.com/api_list) | Endpoints con casos de prueba sugeridos |
| [Airport Gap](https://airportgap.dev-tester.com/) | API REST pensada para aprender automatización |
| [Req \| Res](https://reqres.in/) | API REST simple lista para responder |
| [JSON Placeholder](https://jsonplaceholder.typicode.com/) | API falsa para pruebas y prototipos |
| [httpbin](https://httpbin.org/) | Devuelve lo que le mandás: ideal para entender HTTP |
| [Rick and Morty API](https://rickandmortyapi.com/graphql) | GraphQL con documentación |
| [Countries GraphQL](https://countries.trevorblades.com/) | GraphQL simple con datos de países |
| [Pokémon API](https://pokeapi.co/) | REST con muchos datos para explorar |
| [Jolpica F1 API](https://github.com/jolpica/jolpica-f1) | Datos de Fórmula 1 desde 1950 (reemplazo de la Ergast API, que cerró en 2024) |
| [REST Countries](https://restcountries.com/) | Países y su información |
| [randomuser.me](https://randomuser.me/) | Genera datos de usuarios aleatorios |
| [API NASA](https://api.nasa.gov/) | APIs públicas de la NASA. Requiere API key gratuita |
| [Marvel API](https://developer.marvel.com/docs) | Personajes y cómics. Requiere registro |

### 📱 Mobile

| App | Ideal para |
| --- | --- |
| [My Demo App - Android (Sauce Labs)](https://github.com/saucelabs/my-demo-app-android) | App nativa de ejemplo para practicar con Appium o Espresso |
| [My Demo App - iOS (Sauce Labs)](https://github.com/saucelabs/my-demo-app-ios) | La versión iOS, para Appium o XCUITest |
| [DVIA - Damn Vulnerable iOS App](https://damnvulnerableiosapp.com/) | Seguridad mobile en iOS |

### ⚡ Performance

| Sitio | Ideal para |
| --- | --- |
| [QuickPizza (Grafana)](https://quickpizza.grafana.com/) | La app de demo oficial de k6. Reemplaza a test.k6.io |
| [BlazeDemo](https://blazedemo.com/) | Agencia de viajes de BlazeMeter para JMeter |
| [JPetStore (OctoPerf)](https://petstore.octoperf.com/) | Tienda de mascotas para pruebas de carga |

### 🔐 Seguridad

| Sitio | Ideal para |
| --- | --- |
| [Web Security Academy](https://portswigger.net/web-security) | Laboratorios gratuitos de cada vulnerabilidad web |
| [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/) | La app vulnerable más completa. Corre en local con Docker |
| [crAPI](https://github.com/OWASP/crAPI) | API vulnerable de OWASP, ideal para seguridad de APIs |
| [VAmPI](https://github.com/erev0s/VAmPI) | API vulnerable basada en OpenAPI 3 |
| [DVWA](https://github.com/digininja/DVWA) | Damn Vulnerable Web App, un clásico para empezar |
| [Google Gruyere](https://google-gruyere.appspot.com/) | Codelab de Google sobre vulnerabilidades web |
| [Zero Bank](http://zero.webappsecurity.com/) | Banco de demo con vulnerabilidades |
| [bWAPP](http://www.itsecgames.com/) | App descargable con muchas vulnerabilidades |
| [TryHackMe](https://tryhackme.com/) | Guías y desafíos de ciberseguridad en el navegador (gratis y pago) |

### ♿ Accesibilidad

| Sitio | Ideal para |
| --- | --- |
| [Accessibility Tool Audit (GOV.UK)](https://alphagov.github.io/accessibility-tool-audit/test-cases.html) | Página con errores de accesibilidad para comparar qué detecta cada herramienta |

### 🤖 IA

| Sitio | Ideal para |
| --- | --- |
| [Gandalf (Lakera)](https://gandalf.lakera.ai/) | Juego para aprender prompt injection: convencé a la IA de que te dé la contraseña |

---

<a name="herramientas"></a>
## 🛠️ Herramientas

### E2E web

| Herramienta | Lenguajes | Para qué |
| --- | --- | --- |
| [Playwright](https://playwright.dev/) | TS/JS, Python, Java, .NET | Chromium, Firefox y WebKit con una sola API. Auto-waits, trazas y agentes de IA |
| [Cypress](https://www.cypress.io/) | JS/TS | Corre dentro del navegador. Muy buena experiencia para frontend |
| [Selenium](https://www.selenium.dev/) | Java, Python, C#, JS, Ruby | El estándar W3C WebDriver. Máxima compatibilidad |
| [WebdriverIO](https://webdriver.io/) | JS/TS | Web y mobile (vía Appium) con el mismo framework |

### API

| Herramienta | Para qué |
| --- | --- |
| [Postman](https://www.postman.com/) | El cliente de API más usado, con scripts de tests y Newman para CI |
| [Bruno](https://www.usebruno.com/) | Cliente open source que guarda las colecciones como archivos en tu repo: se versionan con Git |
| [REST Assured](https://rest-assured.io/) | Tests de API en Java con sintaxis legible |
| [Karate](https://github.com/karatelabs/karate) | API, mocks y performance en un mismo framework, con sintaxis tipo Gherkin |
| [Schemathesis](https://github.com/schemathesis/schemathesis) | Genera miles de casos automáticamente a partir de tu OpenAPI o GraphQL |
| [Pact](https://docs.pact.io/) | Contract testing: verifica que consumidor y proveedor sigan de acuerdo sin levantar todo |
| [WireMock](https://wiremock.org/) | Simula APIs de terceros para testear sin depender de ellas |

### Unit e integración

| Herramienta | Ecosistema | Para qué |
| --- | --- | --- |
| [Vitest](https://vitest.dev/) | JS/TS (Vite) | Rápido y compatible con la API de Jest |
| [Jest](https://jestjs.io/) | JS/TS | El framework de unit tests más usado en JavaScript |
| [Testing Library](https://testing-library.com/) | JS/TS | Testear componentes como los usa una persona, no por su implementación |
| [pytest](https://docs.pytest.org/) | Python | Fixtures y plugins, el estándar en Python |
| [JUnit 5](https://junit.org/) | Java | El estándar en Java |
| [xUnit.net](https://xunit.net/) | C# / .NET | El más usado en .NET moderno |
| [Testcontainers](https://testcontainers.com/) | Varios | Bases de datos y colas reales en contenedores descartables |

### Mobile

| Herramienta | Para qué |
| --- | --- |
| [Appium](https://appium.io/) | El estándar para automatizar Android e iOS con WebDriver |
| [Maestro](https://github.com/mobile-dev-inc/maestro) | Flujos E2E en YAML, tolerante a la inestabilidad de los dispositivos |

### Performance

| Herramienta | Para qué |
| --- | --- |
| [k6](https://k6.io/) | Pruebas de carga escritas en JavaScript, pensadas para CI |
| [JMeter](https://jmeter.apache.org/) | El clásico con interfaz gráfica, muchos plugins y protocolos |
| [Gatling](https://gatling.io/) | Alta carga con poco hardware. Scripts en Java, Kotlin, Scala o JS |
| [Locust](https://locust.io/) | Escenarios de carga escritos en Python |

### Seguridad

| Herramienta | Para qué |
| --- | --- |
| [ZAP](https://www.zaproxy.org/) | Escáner de seguridad web open source (antes "OWASP ZAP"; desde 2024 es "ZAP by Checkmarx") |
| [Burp Suite Community](https://portswigger.net/burp/communitydownload) | Proxy para interceptar y modificar tráfico. Versión gratuita |

### Accesibilidad

| Herramienta | Para qué |
| --- | --- |
| [axe-core](https://github.com/dequelabs/axe-core) | Motor de reglas WCAG. Se integra con Playwright, Cypress, Selenium y WebdriverIO |
| [Accesibilidad con Playwright](https://playwright.dev/docs/accessibility-testing) | Guía oficial para correr axe dentro de tus tests E2E |
| [Lighthouse](https://developer.chrome.com/docs/lighthouse/overview) | Auditoría de accesibilidad, performance y SEO desde Chrome |
| [Accessibility Insights](https://accessibilityinsights.io/) | Extensión de Microsoft que te guía en una auditoría manual WCAG |

### Visual, mutation testing y reportes

| Herramienta | Para qué |
| --- | --- |
| [Snapshots visuales de Playwright](https://playwright.dev/docs/test-snapshots) | Compara capturas de pantalla entre ejecuciones |
| [BackstopJS](https://github.com/garris/BackstopJS) | Regresión visual con reportes navegables |
| [Stryker](https://stryker-mutator.io/) | Mutation testing para JS/TS, C# y Scala: mide si tus tests detectan bugs de verdad |
| [PIT](https://pitest.org/) | Mutation testing para Java |
| [Allure Report](https://allurereport.org/) | Reportes de ejecución claros, para casi cualquier framework |

### Listas "awesome" para profundizar

Cada una es una lista curada solo de esa herramienta. Están en inglés.

- [Awesome Playwright](https://github.com/mxschmitt/awesome-playwright) · [Awesome Selenium](https://github.com/christian-bromann/awesome-selenium) · [Awesome Appium](https://github.com/SrinivasanTarget/awesome-appium)
- [Awesome k6](https://github.com/grafana/awesome-k6) · [Awesome JMeter](https://github.com/aliesbelik/awesome-jmeter) · [Awesome Gatling](https://github.com/aliesbelik/awesome-gatling)
- [Awesome Regression Testing](https://github.com/mojoaxel/awesome-regression-testing) · [Awesome TAP](https://github.com/sindresorhus/awesome-tap)

---

<a name="ia"></a>
## 🤖 IA aplicada al Testing

La IA cambió el día a día de QA en tres frentes: **usar IA para testear**, **evaluar la calidad** de sistemas que usan LLMs y **testear su seguridad**. Los LLMs no son deterministas: la misma pregunta puede dar respuestas distintas, así que los asserts clásicos (`expect(x).toBe(y)`) no alcanzan.

### Usar IA para testear

| Recurso | Qué hace |
| --- | --- |
| [Playwright Test Agents](https://playwright.dev/docs/test-agents) | Tres agentes oficiales: **planner** (explora la app y escribe un plan), **generator** (lo convierte en tests) y **healer** (repara los que fallan). Se inicializan con `npx playwright init-agents` |
| [Playwright MCP](https://github.com/microsoft/playwright-mcp) | Servidor MCP oficial que le da un navegador real a un asistente de IA, usando el árbol de accesibilidad en lugar de capturas |
| [Playwright CLI](https://github.com/microsoft/playwright-cli) | Alternativa al MCP para agentes de código: misma automatización, menos tokens |

### Evaluar aplicaciones con LLMs

| Herramienta | Qué hace |
| --- | --- |
| [Promptfoo](https://github.com/promptfoo/promptfoo) | Evaluación de prompts y red teaming con configuración en YAML. Se integra fácil en CI |
| [DeepEval](https://github.com/confident-ai/deepeval) | "Pytest para LLMs": métricas como alucinación, relevancia y fidelidad escritas como tests |
| [Ragas](https://github.com/explodinggradients/ragas) | Especializado en sistemas RAG: precisión del contexto y fidelidad de la respuesta |

### Seguridad de LLMs

| Recurso | Qué hace |
| --- | --- |
| [OWASP Top 10 para aplicaciones LLM](https://genai.owasp.org/llm-top-10/) | Los riesgos más críticos: prompt injection, filtración del system prompt, fuga de datos y más |
| [garak (NVIDIA)](https://github.com/NVIDIA/garak) | Escáner de vulnerabilidades para LLMs: prueba jailbreaks, prompt injection, alucinaciones y toxicidad |
| [Gandalf](https://gandalf.lakera.ai/) | Juego para practicar prompt injection |

> Para certificarte en el tema, mirá **CT-GenAI** y **CT-AI** en [Certificaciones](#fundamentos).

---

<a name="referentes"></a>
## 👥 Referentes

Personas y organizaciones que comparten contenido de calidad sobre testing.

| Nombre | Redes | Idioma |
| --- | :-: | :-: |
| Nadia Cavalleri | <a href="https://x.com/NadiaCavalleri"><img src="assets/twitter.png" width="20" alt="X"></a> <a href="http://youtube.com/c/NadiaSoledadCavalleri/videos"><img src="assets/youtube.png" width="20" alt="YouTube"></a> <a href="https://www.linkedin.com/in/ncavalleri/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/es.png" width="20" alt="ES"> |
| Carlos Gauto | <a href="https://x.com/char_automatiza"><img src="assets/twitter.png" width="20" alt="X"></a> <a href="https://www.youtube.com/c/CharlyAutomatiza"><img src="assets/youtube.png" width="20" alt="YouTube"></a> <a href="https://www.twitch.tv/charlyautomatiza">Twitch</a> <a href="https://www.linkedin.com/in/gautocarlos/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/es.png" width="20" alt="ES"> |
| Federico Toledo | <a href="https://x.com/fltoledo"><img src="assets/twitter.png" width="20" alt="X"></a> <a href="https://www.linkedin.com/in/federicotoledo/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/es.png" width="20" alt="ES"> |
| Diego Gavilanes | <a href="https://x.com/thetesteriam"><img src="assets/twitter.png" width="20" alt="X"></a> <a href="https://www.linkedin.com/in/diego-gavilanes-azambuya/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/es.png" width="20" alt="ES"> |
| Damian Pereira | <a href="https://x.com/damianpereira86"><img src="assets/twitter.png" width="20" alt="X"></a> <a href="https://www.linkedin.com/in/damian-pereira/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/es.png" width="20" alt="ES"> |
| Joan Esquivel | <a href="https://x.com/joanmediaes"><img src="assets/twitter.png" width="20" alt="X"></a> <a href="https://www.youtube.com/channel/UC46Yt3QNDiA1rK60E2Y_YnQ/videos"><img src="assets/youtube.png" width="20" alt="YouTube"></a> <a href="https://www.linkedin.com/in/joanesquivel/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/es.png" width="20" alt="ES"> |
| Patricio Miner | <a href="https://x.com/RangeTester"><img src="assets/twitter.png" width="20" alt="X"></a> <a href="https://www.youtube.com/c/TheFreeRangeTester"><img src="assets/youtube.png" width="20" alt="YouTube"></a> <a href="https://www.linkedin.com/in/patricio-m-690b3729/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/es.png" width="20" alt="ES"> |
| Esteban Balvin | <a href="https://www.youtube.com/c/GeekQA"><img src="assets/youtube.png" width="20" alt="YouTube"></a> <a href="https://www.linkedin.com/in/esteban-balvin-763a6773/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/es.png" width="20" alt="ES"> |
| Pablo Soifer | <a href="https://x.com/PabloSoifer1"><img src="assets/twitter.png" width="20" alt="X"></a> <a href="https://www.youtube.com/c/Draculinio"><img src="assets/youtube.png" width="20" alt="YouTube"></a> <a href="https://www.linkedin.com/in/pablo-soifer-9a087322/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/es.png" width="20" alt="ES"> |
| Leonardo Corrales | <a href="https://x.com/Leocorrales84"><img src="assets/twitter.png" width="20" alt="X"></a> <a href="https://www.linkedin.com/in/leonardo-corrales/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/es.png" width="20" alt="ES"> |
| Edgardo Crovetto | <a href="https://x.com/edgardocrovetto"><img src="assets/twitter.png" width="20" alt="X"></a> <a href="https://www.linkedin.com/in/edgardocrovetto/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/es.png" width="20" alt="ES"> |
| Karine Ramos | <a href="https://www.youtube.com/c/QualityStream/videos"><img src="assets/youtube.png" width="20" alt="YouTube"></a> <a href="https://www.linkedin.com/in/karine-ramos-02006485/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/es.png" width="20" alt="ES"> |
| Matias Pirez | <a href="https://x.com/matiaspirez"><img src="assets/twitter.png" width="20" alt="X"></a> <a href="https://www.youtube.com/c/TestingParaTodos/videos"><img src="assets/youtube.png" width="20" alt="YouTube"></a> <a href="https://www.linkedin.com/in/matiaspirez/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/es.png" width="20" alt="ES"> |
| Elyer Maldonado | <a href="https://www.youtube.com/c/Saitest/videos"><img src="assets/youtube.png" width="20" alt="YouTube"></a> <a href="https://www.linkedin.com/in/elyermad/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/es.png" width="20" alt="ES"> |
| Damian Meydac Jean | <a href="https://www.linkedin.com/in/damianmeydacjean/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/es.png" width="20" alt="ES"> |
| Alfred Tejeda | <a href="https://x.com/atejeda_qa"><img src="assets/twitter.png" width="20" alt="X"></a> <a href="https://www.linkedin.com/in/alfredtejeda/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/es.png" width="20" alt="ES"> |
| Irene Valentina | <a href="https://www.linkedin.com/in/irerda/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/es.png" width="20" alt="ES"> |
| Florencia Teves | <a href="https://www.linkedin.com/in/florenciateves/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/es.png" width="20" alt="ES"> |
| Olga Carreras | <a href="https://x.com/olgacarreras"><img src="assets/twitter.png" width="20" alt="X"></a> <a href="https://www.youtube.com/user/UsableyAccesible"><img src="assets/youtube.png" width="20" alt="YouTube"></a> <a href="https://www.linkedin.com/in/olgacarreras/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/es.png" width="20" alt="ES"> |
| Fabrizio Otranto | <a href="https://www.linkedin.com/in/fabrizio-otranto/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/es.png" width="20" alt="ES"> |
| Leonardo Espindola | <a href="https://x.com/espindolaleoapi"><img src="assets/twitter.png" width="20" alt="X"></a> <a href="https://www.youtube.com/c/LeonardoExequielEspindola/videos"><img src="assets/youtube.png" width="20" alt="YouTube"></a> <a href="https://www.linkedin.com/in/leonardoespindola/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/es.png" width="20" alt="ES"> |
| Lisandra Armas | <a href="https://x.com/lisyarmas"><img src="assets/twitter.png" width="20" alt="X"></a> <a href="https://www.linkedin.com/in/lisandra-armas-aguila/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/es.png" width="20" alt="ES"> |
| Francisco Moreno | <a href="https://x.com/morvader"><img src="assets/twitter.png" width="20" alt="X"></a> <a href="https://www.linkedin.com/in/franciscomorenosanz/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/es.png" width="20" alt="ES"> |
| Delvis Echeverria | <a href="https://x.com/DelvisEcheverri"><img src="assets/twitter.png" width="20" alt="X"></a> <a href="https://www.linkedin.com/in/delvisecheverria/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/es.png" width="20" alt="ES"> |
| Ximena Romero | <a href="https://x.com/ximer81"><img src="assets/twitter.png" width="20" alt="X"></a> <a href="https://www.linkedin.com/in/ximena-romero-2a225269/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/es.png" width="20" alt="ES"> |
| Angie Jones | <a href="https://x.com/techgirl1908"><img src="assets/twitter.png" width="20" alt="X"></a> <a href="https://www.youtube.com/user/angieluvboo"><img src="assets/youtube.png" width="20" alt="YouTube"></a> <a href="https://www.linkedin.com/in/angiejones/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/en.png" width="20" alt="EN"> |
| Janet Gregory | <a href="https://x.com/janetgregoryca"><img src="assets/twitter.png" width="20" alt="X"></a> <a href="https://www.linkedin.com/in/janetgregory/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/en.png" width="20" alt="EN"> |
| Eran Kinsbruner | <a href="https://x.com/ek121268"><img src="assets/twitter.png" width="20" alt="X"></a> <a href="https://www.linkedin.com/in/erankinsbruner/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/en.png" width="20" alt="EN"> |
| Simon Prior | <a href="https://x.com/LeadTestInclude"><img src="assets/twitter.png" width="20" alt="X"></a> <a href="https://www.linkedin.com/in/simon-prior-0499372/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/en.png" width="20" alt="EN"> |
| Tristan Lombard | <a href="https://x.com/TristanLombard2"><img src="assets/twitter.png" width="20" alt="X"></a> <a href="https://www.linkedin.com/in/tristanlombard/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/en.png" width="20" alt="EN"> |
| Erika Chestnut | <a href="https://x.com/erika_chestnut"><img src="assets/twitter.png" width="20" alt="X"></a> <a href="https://www.linkedin.com/in/erikachestnut/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/en.png" width="20" alt="EN"> |
| Katya Aronov | <a href="https://www.linkedin.com/in/katya-aronov/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/en.png" width="20" alt="EN"> |
| Ian Goddard | <a href="https://www.linkedin.com/in/goddardian/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/en.png" width="20" alt="EN"> |
| Lisi Hocke | <a href="https://x.com/lisihocke"><img src="assets/twitter.png" width="20" alt="X"></a> <a href="https://www.linkedin.com/in/lisihocke/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/en.png" width="20" alt="EN"> |
| Lisa Crispin | <a href="https://www.linkedin.com/in/lisa-crispin-88420a/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/en.png" width="20" alt="EN"> |
| Carlos Kidman | <a href="https://x.com/CarlosKidman"><img src="assets/twitter.png" width="20" alt="X"></a> <a href="https://www.youtube.com/channel/UCNvYBOCETf7MByrYKDTU3fQ/videos"><img src="assets/youtube.png" width="20" alt="YouTube"></a> <a href="https://www.linkedin.com/in/carlos-kidman/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/en.png" width="20" alt="EN"> |
| James Bach | <a href="https://x.com/jamesmarcusbach"><img src="assets/twitter.png" width="20" alt="X"></a> <a href="https://www.linkedin.com/in/james-bach-6188a811/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/en.png" width="20" alt="EN"> |
| John Ferguson | <a href="https://www.linkedin.com/in/john-ferguson-smart/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/en.png" width="20" alt="EN"> |
| Under-Test | <a href="https://x.com/undertest_es"><img src="assets/twitter.png" width="20" alt="X"></a> <a href="https://www.youtube.com/channel/UCRmodhs9u-WAk98URjaCo1w/videos"><img src="assets/youtube.png" width="20" alt="YouTube"></a> <a href="https://www.linkedin.com/company/under-test/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/es.png" width="20" alt="ES"> |
| Quassure | <a href="https://x.com/QuassureUY"><img src="assets/twitter.png" width="20" alt="X"></a> <a href="https://www.linkedin.com/company/quassure/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/es.png" width="20" alt="ES"> |
| Ministry of Testing (MoT) | <a href="https://x.com/ministryoftest"><img src="assets/twitter.png" width="20" alt="X"></a> <a href="https://www.youtube.com/c/MinistryofTesting"><img src="assets/youtube.png" width="20" alt="YouTube"></a> <a href="https://www.linkedin.com/company/ministry-of-testing/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/en.png" width="20" alt="EN"> |
| TestingAR | <a href="https://x.com/TestingARMeetup"><img src="assets/twitter.png" width="20" alt="X"></a> <a href="https://www.youtube.com/c/TestingARMeetup/videos"><img src="assets/youtube.png" width="20" alt="YouTube"></a> | <img src="assets/es.png" width="20" alt="ES"> |
| TestingChannel | <a href="https://x.com/testingchannel_"><img src="assets/twitter.png" width="20" alt="X"></a> <a href="https://www.youtube.com/channel/UC5LNk2IIWBlDChd6XhbqVMQ/videos"><img src="assets/youtube.png" width="20" alt="YouTube"></a> <a href="https://www.twitch.tv/testingchannelTV">Twitch</a> | <img src="assets/es.png" width="20" alt="ES"> |
| Abstracta | <a href="https://x.com/AbstractaUS"><img src="assets/twitter.png" width="20" alt="X"></a> <a href="https://www.youtube.com/c/AbstractaUS/videos"><img src="assets/youtube.png" width="20" alt="YouTube"></a> <a href="https://www.linkedin.com/company/abstracta/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/es.png" width="20" alt="ES"> |
| Northem Quality | <a href="https://x.com/northemquality"><img src="assets/twitter.png" width="20" alt="X"></a> <a href="https://www.youtube.com/channel/UCwZLYUjn3gVV83Q0rontKaw/videos"><img src="assets/youtube.png" width="20" alt="YouTube"></a> <a href="https://www.linkedin.com/company/northemquality/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/es.png" width="20" alt="ES"> |
| QA Minds | <a href="https://www.youtube.com/c/QAMINDS/videos"><img src="assets/youtube.png" width="20" alt="YouTube"></a> <a href="https://www.linkedin.com/company/qamindslab/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/es.png" width="20" alt="ES"> |
| ArgenTesting | <a href="https://www.youtube.com/c/Argentesting/videos"><img src="assets/youtube.png" width="20" alt="YouTube"></a> <a href="https://www.linkedin.com/company/argentesting/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/es.png" width="20" alt="ES"> |
| TestingUY | <a href="https://x.com/testingUY"><img src="assets/twitter.png" width="20" alt="X"></a> <a href="https://www.youtube.com/c/TestingUy/videos"><img src="assets/youtube.png" width="20" alt="YouTube"></a> <a href="https://www.linkedin.com/company/testinguy/"><img src="assets/linkedin.png" width="20" alt="LinkedIn"></a> | <img src="assets/es.png" width="20" alt="ES"> |
| Guillermo Marchebout | <a href="https://x.com/marchebout90"><img src="assets/twitter.png" width="20" alt="X"></a> <a href="https://www.youtube.com/channel/UCxeIAbR_YnUqB09qcApkofg"><img src="assets/youtube.png" width="20" alt="YouTube"></a> | <img src="assets/es.png" width="20" alt="ES"> |

---

<a name="blogs"></a>
## 📰 Blogs y newsletters

### Newsletters

| Newsletter | Frecuencia | Idioma |
| --- | --- | :-: |
| [Software Testing Weekly](https://softwaretestingweekly.com/) | Semanal (viernes) | <img src="assets/en.png" width="20" alt="EN"> |
| [Ministry of Testing Newsletter](https://www.ministryoftesting.com/newsletter) | Semanal | <img src="assets/en.png" width="20" alt="EN"> |
| [Software Testing Notes](https://softwaretestingnotes.com/) | Semanal | <img src="assets/en.png" width="20" alt="EN"> |

### Blogs

| Nombre | Idioma |
| --- | :-: |
| [Federico Toledo](https://www.federico-toledo.com/category/blog/) | <img src="assets/es.png" width="20" alt="ES"> |
| [Nadia Cavalleri](https://nadiacavalleri.com.ar/blog/) | <img src="assets/es.png" width="20" alt="ES"> |
| [Free Range Testers](https://www.freerangetesters.com/) | <img src="assets/es.png" width="20" alt="ES"> |
| [Testing Baires](https://testingbaires.com/) | <img src="assets/es.png" width="20" alt="ES"> |
| [Abstracta](https://cl.abstracta.us/blog/) | <img src="assets/es.png" width="20" alt="ES"> |
| [Una QA en apuros](https://unaqaenapuros.wordpress.com/) | <img src="assets/es.png" width="20" alt="ES"> |
| [JMeter en español](https://jmeterenespanol.org/blog/) | <img src="assets/es.png" width="20" alt="ES"> |
| [El mínimo viable](https://elminimoviable.es/) | <img src="assets/es.png" width="20" alt="ES"> |
| [Winston Castillo](https://blog.winstoncastillo.com/) | <img src="assets/es.png" width="20" alt="ES"> |
| [Olga Carreras (Usable y accesible)](https://olgacarreras.blogspot.com/) | <img src="assets/es.png" width="20" alt="ES"> |
| [Diario de QA](https://www.diariodeqa.com/) | <img src="assets/es.png" width="20" alt="ES"> |
| [Ministry of Testing](https://www.ministryoftesting.com/dojo) | <img src="assets/en.png" width="20" alt="EN"> |
| [TestGuild](https://testguild.com/) | <img src="assets/en.png" width="20" alt="EN"> |
| [Eran Kinsbruner (Medium)](https://ek121268.medium.com/) | <img src="assets/en.png" width="20" alt="EN"> |
| [Continuous Testing](https://continuoustesting.dev/) | <img src="assets/en.png" width="20" alt="EN"> |
| [Satisfice (James Bach)](https://www.satisfice.com/blog/) | <img src="assets/en.png" width="20" alt="EN"> |
| [Software Tester Blog](https://www.softwaretester.blog/) | <img src="assets/en.png" width="20" alt="EN"> |
| [Automation Panda](https://automationpanda.com/) | <img src="assets/en.png" width="20" alt="EN"> |
| [Guru99](https://www.guru99.com/software-testing.html) | <img src="assets/en.png" width="20" alt="EN"> |
| [Angie Jones](https://angiejones.tech/) | <img src="assets/en.png" width="20" alt="EN"> |
| [Applitools](https://applitools.com/blog/) | <img src="assets/en.png" width="20" alt="EN"> |
| [PractiTest QA Blog](https://qablog.practitest.com/) | <img src="assets/en.png" width="20" alt="EN"> |
| [Test & Code](https://testandcode.com/) | <img src="assets/en.png" width="20" alt="EN"> |
| [Global App Testing](https://www.globalapptesting.com/blog) | <img src="assets/en.png" width="20" alt="EN"> |
| [Naveen AutomationLabs](https://naveenautomationlabs.com/) | <img src="assets/en.png" width="20" alt="EN"> |
| [Learn Automation](https://learn-automation.com/) | <img src="assets/en.png" width="20" alt="EN"> |
| [Software Testing Material](https://www.softwaretestingmaterial.com/) | <img src="assets/en.png" width="20" alt="EN"> |
| [ToolsQA](https://toolsqa.com/) | <img src="assets/en.png" width="20" alt="EN"> |
| [LambdaTest](https://www.lambdatest.com/blog/) | <img src="assets/en.png" width="20" alt="EN"> |

---

<a name="podcasts"></a>
## 🎙️ Podcasts

| Nombre | Idioma |
| --- | :-: |
| [La Escuela del Testing](https://www.laescueladeltesting.com/podcast) | <img src="assets/es.png" width="20" alt="ES"> |
| [PerfBytes](https://www.spreaker.com/show/perfbytes-esp) | <img src="assets/es.png" width="20" alt="ES"> |
| [QAFE Talks](https://open.spotify.com/show/1SZSBczwlq7jqDYr1UQYmm) | <img src="assets/es.png" width="20" alt="ES"> |
| [Testers por el mundo](https://open.spotify.com/show/6iKsfKfotb73t7jYCpygst?si=1de643ceaec842a0&nd=1) | <img src="assets/es.png" width="20" alt="ES"> |
| [Ministry of Testing](https://www.ministryoftesting.com/dojo/podcasts) | <img src="assets/en.png" width="20" alt="EN"> |
| [Software Testing Podcast](https://www.softwaretestingpodcast.com/) | <img src="assets/en.png" width="20" alt="EN"> |
| [Quality Sense Podcast (Federico Toledo, Abstracta)](https://abstracta.us/software-testing-podcast) | <img src="assets/en.png" width="20" alt="EN"> |
| [TestGuild](https://testguild.com/podcasts/) | <img src="assets/en.png" width="20" alt="EN"> |
| [Testing Peers](https://testingpeers.com/) | <img src="assets/en.png" width="20" alt="EN"> |
| [AB Testing](https://open.spotify.com/show/1CrWfV0KNH9HevtsFut1iI) | <img src="assets/en.png" width="20" alt="EN"> |

---

<a name="comunidades"></a>
## 💬 Comunidades y eventos

### Slack

| Nombre | Idioma |
| --- | :-: |
| [UNDER-TEST](https://join.slack.com/t/under--test/shared_invite/zt-meihwyk0-hNDdioGXUvQewyJkzoJWlw) | <img src="assets/es.png" width="20" alt="ES"> |
| [UPEX](https://upexqa.slack.com/join/shared_invite/zt-w30bb0bm-cd2omEBFDD0sO9NY3BQ4tQ) | <img src="assets/es.png" width="20" alt="ES"> |
| [Ministry of Testing](https://www.ministryoftesting.com/slack_invite) | <img src="assets/en.png" width="20" alt="EN"> |
| [TAU](https://testautomationu.slack.com/signup#/domain-signup) | <img src="assets/en.png" width="20" alt="EN"> |

### Discord

| Nombre | Idioma |
| --- | :-: |
| [Test Automation - Charly Automatiza](https://discord.com/invite/wwM9GwxmRZ) | <img src="assets/es.png" width="20" alt="ES"> |
| [Free Range Testers](https://discord.gg/FQm7kuzqrj) | <img src="assets/es.png" width="20" alt="ES"> |

### Foros y eventos

| Comunidad | Qué es | Idioma |
| --- | --- | :-: |
| [The Club (Ministry of Testing)](https://club.ministryoftesting.com/) | El foro de testing más activo en inglés | <img src="assets/en.png" width="20" alt="EN"> |
| [TestingUy](https://www.testinguy.org/) | Conferencia anual de testing en Uruguay, una de las más grandes de Latinoamérica | <img src="assets/es.png" width="20" alt="ES"> |
| [Agile Testing Days](https://agiletestingdays.com/) | Conferencia anual en Alemania, presencial y online | <img src="assets/en.png" width="20" alt="EN"> |

---

<a name="talks"></a>
## 🎤 Talks y webinars

| Nombre | Idioma |
| --- | :-: |
| [Test Talks](https://vimeo.com/showcase/5479902) | <img src="assets/es.png" width="20" alt="ES"> |
| [Mendoza Testing Day](https://www.youtube.com/channel/UCBoEIY6cBx3g4uCvJchoDYA/videos) | <img src="assets/es.png" width="20" alt="ES"> |
| [Testing CR](https://www.youtube.com/channel/UC6STAETOFgTtd3i4FRbYsHw/videos) | <img src="assets/es.png" width="20" alt="ES"> |
| [QA-ctions](https://www.youtube.com/channel/UC5NOWNyEu-OczYrGWQ0i8nw/videos) | <img src="assets/es.png" width="20" alt="ES"> |
| [Open Lecture by James Bach on Software Testing](https://www.youtube.com/watch?v=ILkT_HV9DVU) | <img src="assets/en.png" width="20" alt="EN"> |
| [Let's test with James Bach: Episode 7 - Slack Notifications](https://www.youtube.com/watch?v=87Wle_VLyJ8) | <img src="assets/en.png" width="20" alt="EN"> |
| [Introduction to Rapid Software Testing Course - James Bach](https://www.youtube.com/watch?v=xaqagFHNF3A) | <img src="assets/en.png" width="20" alt="EN"> |

---

<a name="contribuir"></a>
## 🤝 Contribuir

¡Las contribuciones son siempre bienvenidas! Todos los que llegan a este repo tienen algo para aportar.

1. Leé la [guía para contribuir](CONTRIBUTING.md): explica el formato y los criterios para sumar un recurso.
2. Si no querés hacer un PR, [proponé un recurso](https://github.com/Nicolopez603/recursos-testing/issues/new?template=nuevo-recurso.yml) o [reportá un link roto](https://github.com/Nicolopez603/recursos-testing/issues/new?template=link-roto.yml) con un formulario.
3. Cada Pull Request corre un chequeo automático de links ([lychee](https://lychee.cli.rs/)). Si falla, el detalle está en la pestaña *Checks*.

### Expresiones de gratitud 🎁

- Contale a otros sobre este proyecto 📢
- Invitale un café ☕ o un mate 🧉 a alguien del equipo
- Agradecé públicamente 🤓

---

<p align="center">
  Hecho con ❤️ por <b>Nico López</b> · <a href="https://x.com/nicomlopez">X</a> · <a href="https://www.linkedin.com/in/nicolas-lopez-qa/">LinkedIn</a>
</p>
