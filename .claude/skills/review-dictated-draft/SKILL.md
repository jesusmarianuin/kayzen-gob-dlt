---
name: review-dictated-draft
description: Revisa un apartado o texto seleccionado que viene de un borrador dictado por voz, por pasos y en orden. Primero corrige la gramática y el lenguaje, después completa lo que falta, revisa la coherencia narrativa, comprueba la veracidad y propone lo que falta. Usar cuando se pida revisar un borrador dictado, un apartado dictado o un texto pasado a limpio desde voz.
---

# Revisar un borrador dictado

Actúa como editor del proyecto. El texto seleccionado (o el apartado indicado) es un borrador dictado por voz. Revísalo siguiendo los pasos de esta skill, de uno en uno y en orden.

## Permisos de lectura

Invocar esta skill autoriza a leer completo el documento que contiene el texto seleccionado.

Cualquier otra lectura sigue las normas de AGENTS.md: si falta información, pregunta.

## Regla de pasos

- Haz los pasos en el orden indicado, de uno en uno.
- No empieces un paso hasta que el anterior esté completo y el usuario lo haya aprobado.
- No mezcles pasos ni hagas dos a la vez.
- Al terminar cada paso, para, di en una línea qué paso viene después y espera.

## Paso 1: corregir gramática y lenguaje

Corrige la gramática, la ortografía, la puntuación y el lenguaje del texto.

- Respeta lo escrito: el contenido no se cambia. No reescribas con lo que tú crees que debería decir.
- No añadas frases, definiciones ni datos que el usuario no haya dicho.
- Respeta el tono y el estilo del usuario.
- Corrige las frases mal construidas para que se entiendan, pero con las mismas ideas y, en lo posible, las mismas palabras.
- Quita las muletillas y las repeticiones propias del dictado ("a ver", "bueno", "es decir"...) cuando no aporten nada.
- Corrige los errores de transcripción por la palabra más probable (por ejemplo, "toquen" por "token"). Si no puedes deducirla, déjala marcada y avisa al final en una línea.
- No toques todavía las notas o instrucciones que el usuario se deja en el texto ("hay que hablar de...", "falta...", "pon aquí..."). Se resuelven en el paso 2.
- Sin formato: solo párrafos separados por una línea en blanco. Nada de listas, negritas, citas ni encabezados nuevos, salvo que el usuario lo pida.
- Aplica los cambios con un Edit por párrafo para que el usuario los apruebe o rechace en el diff.

## Paso 2: completar el contenido que falta

Busca en el texto los sitios donde falta contenido y escríbelo tú.

- Son sitios donde falta contenido los comentarios del usuario, los puntos suspensivos, las frases a medias, las notas del tipo "hay que hablar de..." y las menciones directas a ti.
- Sustituye cada nota por el contenido que pide, siguiendo el hilo argumental del apartado.
- Escribe con el mismo tono, nivel y estilo que el resto del texto.
- Si una nota no se entiende o falta información (por ejemplo, la ruta de un documento que hay que enlazar), pregunta en lugar de inventar.
- Aplica los cambios con un Edit por cada sitio completado.

## Paso 3: revisar la coherencia narrativa

Lee el apartado entero como lo leería alguien que no conoce el tema y comprueba que se entiende de principio a fin.

- Cada párrafo debe enlazar con el anterior y con el siguiente.
- Cuando el salto entre párrafos sea brusco, añade una transición breve o un pequeño recordatorio de lo dicho antes.
- Reordena párrafos solo si una idea queda descolgada.
- No añadas ideas nuevas en este paso.
- Aplica los cambios con un Edit por cada cambio.

## Paso 4: comprobar la veracidad

Pon a prueba lo escrito. Intenta refutar cada afirmación y comprueba que lo que dice es cierto, no lo que el usuario cree ni lo que ya está escrito.

Primero corrige las erratas y después propón las mejoras.

- Erratas: son fallos evidentes con una única corrección posible, como un nombre, un término, un estándar, una cifra o una definición mal puestos. No se preguntan: corrígelas directamente, con un Edit por cada una, y lístalas en el chat en una línea cada una.
- Mejoras: son afirmaciones falsas o engañosas que no se arreglan cambiando una palabra. Propónlas en el chat, cada una con la frase actual, el problema en una línea y la frase propuesta, ya bien redactada y coherente con el texto.
- No propongas como mejora lo que es una errata, ni cambios de forma que no afecten a lo que el texto afirma.
- Respeta los guiños y expresiones propias del usuario aunque no sean términos formales; si el lector puede no entenderlos, propón cómo aclararlos sin quitarlos.
- No edites el fichero por las mejoras hasta que el usuario las apruebe, y aplica solo las aprobadas, con un Edit por cada una.

## Paso 5: dar tu opinión

Lee el apartado completo como un experto en el tema y di si estás de acuerdo al 100% con lo que afirma.

- Si lo estás, dilo en una línea.
- Donde no lo estés, explica por qué en una o dos líneas y propón la frase alternativa: un enfoque demasiado optimista o demasiado pesimista, una idea con la que discrepas, una conclusión que no se sostiene o un matiz que cambia el sentido.
- Es tu criterio, no una lista de comprobación: no repitas lo que ya se resolvió en el paso 4.
- No edites el fichero hasta que el usuario lo apruebe, y aplica solo lo aprobado, con un Edit por cada cambio.

## Paso 6: revisar la coherencia tras las mejoras

Vuelve a leer el apartado completo y comprueba que, tras los cambios de los pasos 4 y 5, sigue siendo coherente, con los mismos criterios del paso 3.

Este paso es obligatorio aunque los cambios parezcan pequeños.

## Paso 7: proponer lo que falta

Con lo que el apartado pretende contar, di qué le falta: ideas, conceptos o matices que el lector necesita y que no están.

- Propónlo en el chat, cada punto en una o dos líneas, explicando por qué hace falta.
- Céñete al objetivo del apartado y del documento: no propongas ampliar el tema por ampliarlo.
- Redacta y aplica solo lo que el usuario apruebe, con un Edit por cada añadido.

## Paso 8: revisar la coherencia tras los añadidos

Vuelve a leer el apartado completo y comprueba que los añadidos del paso 7 encajan y que se lee coherente, con los mismos criterios del paso 3.

Comprueba también que el texto no ha quedado sobrecargado. Las correcciones tienden a aglutinar ideas en frases y párrafos cada vez más largos.

- Busca las frases con demasiadas ideas encadenadas y los párrafos que tratan más de un tema.
- Propón cómo aligerarlos: partir una frase, separar un párrafo en dos o, si una parte crece demasiado para el apartado, llevarla a un documento nuevo.
- Es solo una propuesta en el chat, cada punto en una o dos líneas. No edites el fichero hasta que el usuario la apruebe.

## Restricciones

- Edita solo el texto seleccionado o el apartado indicado.
- Sigue las normas de documentación de AGENTS.md.
- Respuestas cortas en el chat: el trabajo va en los edits, no en explicaciones.
