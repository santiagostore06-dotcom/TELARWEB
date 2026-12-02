---
title: ¿Sirven las respuestas de 40 a 60 palabras para que la IA te cite?
description: La regla de las 40 a 60 palabras se repite en guías de GEO, pero ningún estudio la respalda. Esto es lo que sí muestra la evidencia sobre las citas de IA.
date: 2026-12-02
pilar: geo
---

> **Respuesta corta:** La cifra de 40 a 60 palabras no tiene respaldo experimental: ninguna empresa de IA la publica y las revisiones de la evidencia no encuentran un estudio que la sostenga. Lo que sí ayuda es responder al inicio de cada sección con frases que se entiendan solas, con la entidad y la fuente dentro de la misma frase.

## De dónde sale la regla de las 40 a 60 palabras

La regla dice así: debajo de cada encabezado en forma de pregunta, escribe un bloque de 40 a 60 palabras que responda la pregunta sin ayuda del resto del texto. Varias guías de GEO y AEO la repiten como si fuera un requisito técnico.

No lo es. Ninguna empresa de IA publica un límite de palabras para las citas. Google lo dice de otra forma: no tiene una extensión preferida y recomienda no escribir para una cifra concreta. [Google Search Central](https://developers.google.com/search/docs/fundamentals/creating-helpful-content) incluye esa advertencia entre las señales de contenido creado para buscadores y no para personas.

La regla tiene una intuición correcta detrás. Google explica que los fragmentos se crean automáticamente a partir del contenido de la página y que están pensados para mostrar la parte que mejor responde a cada búsqueda; por eso una misma página puede mostrar fragmentos distintos según la consulta. [Google Search Central](https://developers.google.com/search/docs/appearance/snippet) Si el fragmento se elige por cómo responde a la consulta, un pasaje que depende del párrafo anterior es peor candidato que uno que se explica solo.

Pero de ahí no se sigue una cifra. Que un fragmento corto sea fácil de extraer no significa que el corte óptimo esté entre 40 y 60 palabras. Si apenas empiezas, la guía de [qué es GEO y cómo lograr que los chatbots citen tu sitio](/blog/que-es-geo-chatgpt-cite-tu-sitio/) explica el marco completo.

## Qué dicen los datos

### Google: no hay optimización especial

Google afirma que no hay requisitos adicionales para aparecer en AI Overviews o AI Mode, ni optimizaciones especiales. La página debe estar indexada y ser elegible para mostrar un fragmento. Tampoco hace falta crear archivos nuevos ni marcado especial. [Google Search Central](https://developers.google.com/search/docs/appearance/ai-features)

Eso no vuelve inútil la estructura. Vuelve inútil vender la estructura como un truco que garantiza citas. Google también aclara que cumplir los requisitos no asegura que rastree, indexe o muestre la página.

### El análisis de 18.012 citas de ChatGPT

Uno de los análisis más difundidos viene de Kevin Indig, que estudió 18.012 citas verificadas de ChatGPT y las cruzó con la posición del texto en la página. [Search Engine Land](https://searchengineland.com/chatgpt-citations-content-study-469483)

| Dónde estaba la frase citada | Porcentaje de citas |
|---|---|
| Primer 30 % de la página | 44,2 % |
| Parte media (30-70 %) | 31,1 % |
| Último 30 % | 24,7 % |

A nivel de párrafo, el patrón cambia: el 53 % de las citas salió de la parte media del párrafo, el 24,5 % de la primera frase y el 22,5 % de la última. [Search Engine Land](https://searchengineland.com/chatgpt-citations-content-study-469483)

Dos conclusiones prácticas:

1. Ayuda poner lo importante arriba, pero más de la mitad de las citas vino de más abajo.
2. La primera frase del párrafo no es la única que se cita. El resto también cuenta.

El mismo análisis encontró que el 78,4 % de las citas vinculadas a preguntas salió de encabezados, y que el texto citado tenía muchas más entidades nombradas: 20,6 % de nombres propios, frente a 5-8 % en texto típico. [Search Engine Land](https://searchengineland.com/chatgpt-citations-content-study-469483)

Cuidado con estos números. Son correlaciones de un analista, en un solo motor, con un método que está detrás de un muro de pago. No prueban causalidad ni se pueden trasladar tal cual a Perplexity, Claude o Gemini.

### El experimento que sí midió cambios

El trabajo académico más conocido sobre GEO es de Aggarwal y otros, presentado en KDD 2024. Reescribieron fuentes de distintas maneras y midieron cuánto aumentaba su visibilidad en respuestas generadas. En su propio banco de pruebas, GEO-bench, reportan hasta 40 % más visibilidad. [arXiv](https://arxiv.org/abs/2311.09735)

Es un dato útil y limitado a la vez. Útil porque muestra que el contenido se puede mejorar para estos sistemas. Limitado porque es un banco de pruebas con consultas y fuentes preparadas, no una promesa para tu blog. Los propios autores dicen que la eficacia de las estrategias varía según el dominio.

### La fuente que contradice su propio negocio

Stay Citable es una agencia que vende servicios para conseguir citas de IA. En un artículo de 2026 revisa la evidencia y concluye que ninguna empresa ni estudio fija un límite de palabras. [Stay Citable](https://www.staycitable.com/blog/content-ai-quotes-verbatim)

Que una agencia publique eso va contra su interés comercial, y por eso vale la pena leerlo. También señala que las cifras que circulan cambian según la guía: respuestas de 40 a 80 palabras, frases citables de 15 a 50 y tarjetas de respuesta de 60 a 80. Si la regla fuera técnica, no habría tantas versiones.

## Qué hacer en la práctica

1. **Abre cada sección con la respuesta.** Escribe una o dos frases que contesten el encabezado sin necesidad de contexto. No cuentes palabras; comprueba que el bloque se entienda si lo pegas solo en un documento en blanco.
2. **Nombra el sujeto en cada frase.** Cambia los pronombres por el nombre de la herramienta, la empresa o la persona. El análisis de Indig asocia las citas con una alta densidad de entidades.
3. **Pon la cifra y la fuente en la misma frase.** Si una frase se cita sola, el número viaja con su origen. Una cifra sin fuente es fácil de repetir mal.
4. **Usa encabezados con la pregunta real.** El 78,4 % de las citas ligadas a preguntas salió de encabezados. Un H2 que dice Precios informa menos que uno que dice ¿Cuánto cuesta?
5. **Cuida el resto del párrafo.** Más de la mitad de las citas salió de la parte media. No rellenes después de la respuesta: añade el ejemplo, el límite o la excepción.
6. **Mide con preguntas fijas.** Elige 20 o 30 consultas reales y revísalas cada mes en los motores que te importan. Anota si te citan y qué frase usaron. Sin línea base no sabes si el cambio sirvió. [Cómo medir citas en ChatGPT, Claude y Perplexity](/blog/medir-citas-chatgpt-claude-perplexity-hoja-calculo/)

## Lo que no está demostrado

- **Que 40 a 60 palabras sea el corte óptimo.** No hay estudio que fije esa cifra. Google dice que no tiene una extensión preferida.
- **Que la primera frase sea siempre la citada.** El 53 % de las citas del análisis de Indig salió de la parte media del párrafo.
- **Que la estructura garantice una cita.** Google repite que la indexación y la aparición no están garantizadas, aunque la página cumpla los requisitos.
- **Que un archivo llms.txt o un marcado especial resuelva el problema.** Google dice que no hace falta crear archivos legibles por máquina ni marcado nuevo para sus funciones de IA. [Robots.txt y llms.txt: qué sirve de verdad](/blog/robots-txt-llms-txt-que-sirve/)
- **Que escribir para la IA sea distinto de escribir bien.** Las guías de Google siguen pidiendo contenido útil, original y hecho por personas con experiencia real en el tema. La estructura ayuda; el relleno no.

## Preguntas frecuentes

### ¿Cuántas palabras debe tener una respuesta para que la IA la cite?

Ninguna cifra está probada. Lo que la evidencia apoya es que la respuesta aparezca pronto y que cada frase se entienda sola. Un bloque de 40 a 60 palabras es una convención cómoda, no un requisito técnico.

### ¿Basta con poner la respuesta en el primer párrafo?

Ayuda, pero no basta. En el análisis de 18.012 citas de ChatGPT, el 44,2 % salió del primer 30 % de la página y el 53 % de la parte media de los párrafos. La respuesta temprana importa; el resto del texto también.

### ¿Los encabezados en forma de pregunta mejoran las citas?

Se asocian con más citas: el 78,4 % de las citas ligadas a preguntas salió de encabezados en el análisis de Indig. Es una correlación, no una garantía. Aun así, ordena el texto y facilita que un lector encuentre lo que busca.

### ¿Sirve publicar un llms.txt o datos estructurados para esto?

Google dice que no necesita archivos nuevos ni marcado especial para mostrar tu página en AI Overviews o AI Mode. Los datos estructurados siguen siendo útiles para que tu página sea entendible, pero no son un atajo para conseguir citas. [Datos estructurados para blogs](/blog/datos-estructurados-blog-article-faqpage-que-leen-buscadores/)

### ¿Cómo sé si mi formato funciona?

Con una medición repetible: un conjunto fijo de preguntas, los mismos motores y una hoja donde anotes si te citan y qué frase usaron. Compara antes y después. Si no puedes medir, no puedes atribuir la mejora al formato.

## Fuentes

- [AI features and your website (Google Search Central)](https://developers.google.com/search/docs/appearance/ai-features)
- [Control your snippets in search results (Google Search Central)](https://developers.google.com/search/docs/appearance/snippet)
- [Creating helpful, reliable, people-first content (Google Search Central)](https://developers.google.com/search/docs/fundamentals/creating-helpful-content)
- [44% of ChatGPT citations come from the first third of content: Study (Search Engine Land)](https://searchengineland.com/chatgpt-citations-content-study-469483)
- [GEO: Generative Engine Optimization (arXiv, KDD 2024)](https://arxiv.org/abs/2311.09735)
- [How to Write Content That AI Assistants Quote and Cite (Stay Citable)](https://www.staycitable.com/blog/content-ai-quotes-verbatim)
