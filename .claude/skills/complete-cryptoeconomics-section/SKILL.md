---
name: complete-cryptoeconomics-section
description: Inicia, completa o amplía un apartado de knowledge-base/cryptoeconomics-a-practical-introduction.md a partir de un documento origen, quedándose solo con lo que trata el apartado y con el estilo de introducción práctica del documento. Usar cuando se pida completar, ampliar o actualizar un apartado de la introducción práctica a la criptoeconomía con una fuente.
---

# Completar un apartado de la introducción práctica a la criptoeconomía

El usuario indica dos cosas:

- El apartado destino de `knowledge-base/cryptoeconomics-a-practical-introduction.md`, que puede estar vacío, a medias o ya escrito.
- El documento origen, que puede ser largo y tener mucho contenido que no interesa.

El objetivo es que el apartado destino recoja lo que el origen cuenta sobre su tema, con el estilo del documento.

Invocar esta skill autoriza a leer el documento destino completo y el documento origen indicado.

## Etapas

### 1. Entender el apartado destino

Lee el documento destino completo, no solo el apartado. Fija tres cosas:

- El tema del apartado, a partir de su título, de lo que ya tiene escrito y del comentario `[//todo: ...]` si lo hay, que marca su alcance.
- Lo que ya cuentan los demás apartados, para no repetirlo. Si un concepto ya se explica en otro apartado, se menciona sin volver a explicarlo.
- El estilo, a partir de los apartados ya escritos (ver "Estilo").

### 2. Filtrar el origen

Lee el origen completo, por partes si es largo, y antes de filtrar evalúa de qué trata: cuál es su objeto y si de verdad intenta explicar el tema del apartado o, al menos, la criptoeconomía. Si su objeto es otro y el tema solo aparece nombrado de pasada, sin explicarlo, dilo en una línea y para. El tema lo marca el comentario `[//todo: ...]` antes que el título, y no vale forzar el origen buscando frases sueltas que encajen.

Si el origen sí trata el tema, quédate solo con lo que trata el tema del apartado y descarta el resto: introducciones, publicidad, casos particulares sin interés general, fórmulas, cifras, detalles de implementación y tecnicismos que no aportan vocabulario.

Lo que sirve del origen:

- Conceptos y términos del tema, con lo esencial de su explicación.
- Clasificaciones o tipos que ayuden a ordenar el tema.
- Ejemplos conocidos que ayuden a reconocer el concepto.

### 3. Comparar con lo que ya hay

Separa lo encontrado en tres grupos:

- Nuevo: conceptos que el apartado no tiene.
- A mejorar: conceptos que el apartado ya tiene, pero el origen explica mejor, corrige o completa.
- Ya cubierto: no se toca.

Lo que el apartado tiene y el origen no menciona se queda como está.

### 4. Proponer antes de escribir

Antes de editar, propone al usuario en pocas líneas qué conceptos entran como nuevos y qué se mejora, y espera su aprobación. Si el origen no trata el tema del apartado, dilo en una línea y para.

### 5. Redactar

Edita el apartado con la herramienta de edición, un cambio por cada edición, para que el usuario apruebe o rechace cada uno. Si rechaza uno, sigue con el siguiente.

Conserva lo que el usuario ya ha escrito y su voz. Integra lo nuevo en el hilo del apartado, no lo añadas como un bloque aparte al final.

El comentario `[//todo: ...]` se deja donde está salvo que el usuario diga lo contrario.

### 6. Revisar erratas y veracidad

Lee el apartado completo, no solo lo que se ha añadido, y revísalo como un experto en criptoeconomía:

- Erratas que vienen del origen: nombres, siglas o términos mal escritos o mal usados.
- Veracidad: que cada afirmación sea correcta al 100%, que no haya datos desactualizados y que ninguna simplificación diga algo falso.

Propón las correcciones en pocas líneas, cada una con la frase actual y la propuesta, y espera la aprobación. Después aplícalas con la herramienta de edición, un cambio por edición.

### 7. Revisar la lectura

Después de tantos cambios, vuelve a leer el apartado completo como lo leería alguien que llega por primera vez. Busca:

- Falta de coherencia: saltos de idea, conceptos que se usan antes de explicarse o repeticiones con otros apartados.
- Partes sobreexplicadas o sobrecargadas: párrafos con demasiados conceptos seguidos o explicaciones más largas de lo que la idea necesita.
- Frases difíciles de leer, demasiado largas o con demasiadas subordinadas.

Propón los cambios en pocas líneas y espera la aprobación. Después aplícalos con la herramienta de edición, un cambio por edición.

## Estilo

El documento es una introducción práctica. Su idea es que el lector gane vocabulario y entienda qué es cada cosa, sin entrar en cómo funciona por dentro.

- Narrativo y descriptivo, en párrafos que se encadenan. Nada de listas ni tablas dentro del apartado.
- Sin miedo a definir: cada término nuevo lleva una explicación corta y sencilla en la misma frase o en la siguiente.
- Sin detalle: ni fórmulas, ni cifras que no sean necesarias, ni mecanismos internos, ni casuística.
- Una comparación con algo cotidiano cuando ayude a entender la idea principal del apartado, no en cada concepto.
- Ejemplos reales y conocidos (proyectos, tokens, leyes) nombrados de pasada para que el lector los reconozca.
- Los términos en inglés se mantienen como los usa el sector, y las siglas se desarrollan entre paréntesis con su traducción la primera vez.
- Los términos parecidos o que se confunden se explican juntos, diciendo en qué se diferencian.
- Si el apartado anuncia algo que se ve en otro apartado, se dice con una frase sencilla.
- Frases ciertas y simples: no inventes causas, consecuencias ni datos que el origen no diga.
- Nada del origen como tal: ni "según la fuente", ni el nombre del documento origen, ni comentarios sobre lo que trae o le falta.

Sigue además las normas de Markdown de [AGENTS.md](../../../AGENTS.md).
