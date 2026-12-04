# Cómo contribuir

¡Gracias por querer sumar! Esta lista vive gracias a la comunidad. Esta guía explica qué entra, con qué formato y cómo proponerlo.

## Formas de contribuir

| Si querés... | Hacé esto |
| --- | --- |
| Proponer un recurso sin tocar código | Abrí un issue con el formulario [Nuevo recurso](https://github.com/Nicolopez603/recursos-testing/issues/new?template=nuevo-recurso.yml) |
| Avisar de un link roto o desactualizado | Abrí un issue con el formulario [Link roto](https://github.com/Nicolopez603/recursos-testing/issues/new?template=link-roto.yml) |
| Agregar o corregir algo vos mismo | Hacé un Pull Request (pasos abajo) |

## Qué recursos entran

Un recurso entra si cumple **todo** esto:

- ✅ **Es útil para aprender o trabajar en testing/QA.** No alcanza con que sea de tecnología en general.
- ✅ **Está vivo y mantenido.** Nada de herramientas abandonadas ni sitios caídos.
- ✅ **Es gratuito o tiene una parte gratuita relevante.** Los libros pagos son la excepción.
- ✅ **No es spam ni autopromoción sin contenido.** Compartir tu blog está perfecto si tiene contenido propio y de calidad.
- ✅ **No está repetido.** Buscá en el README antes de agregar.

## Formato

Cada sección usa **tablas** con columnas fijas. Copiá el formato de las filas vecinas.

- Usá el **nombre real** del recurso como texto del link, no la URL (`[Playwright](https://playwright.dev/)`, no `[playwright.dev](...)`).
- La descripción va en **una línea**, en español, y explica **para qué sirve**, no qué es.
- Marcá el idioma con las banderas que ya usa el README:
  - Español: `<img src="assets/es.png" width="20" alt="ES">`
  - Inglés: `<img src="assets/en.png" width="20" alt="EN">`
- Links siempre con `https://` y sin parámetros de tracking ni códigos de afiliado (`?tag=`, `utm_...`).
- Si agregás una sección nueva, sumala también a la tabla de **Contenido**.

## Pasos para un Pull Request

1. Hacé un fork del repo.
2. Creá una rama: `git checkout -b agrega-recurso-x`.
3. Hacé el cambio en `README.md` (o en `GLOSARIO.md`).
4. Abrí el Pull Request completando la plantilla.

## Chequeo automático de links

Cada PR corre [lychee](https://lychee.cli.rs/), que verifica que **todos** los links respondan. Si falla:

1. Entrá a la pestaña **Checks** del PR y abrí el job *Chequeo de links*.
2. Buscá las líneas con `[ERROR]`, `[404]` o `[TIMEOUT]`.
3. Corregí el link. Si es un *timeout* de un sitio que sí funciona, comentalo en el PR y se vuelve a correr.

Algunos sitios (LinkedIn, X, Amazon) bloquean a los bots. Están excluidos en [`lychee.toml`](lychee.toml), así que esos links se revisan a mano.

Además, el chequeo corre **todos los lunes** sobre la rama principal y abre un issue si algún link se rompió.
