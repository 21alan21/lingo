# Lingua Field

App personal de aprendizaje de idiomas por contexto. Sin build ni backend: todo el código vive en un único `index.html` (HTML + CSS + JS) y los datos se guardan en el propio navegador.

## Archivos del paquete

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La app completa: interfaz, lógica, ejercicios, SRS e importador. |
| `sw.js` | Service worker. Guarda la app en caché para abrirla sin conexión. Cambia `VERSION` cuando modifiques `index.html`. |
| `manifest.webmanifest` | Nombre, colores e iconos para instalarla como app. |
| `icons/` | Iconos de la app (192, 512, maskable y apple-touch). |

`sw.js` y la instalación solo funcionan servidos por `http(s)`. Abierta directamente como archivo local, la app funciona igual pero sin modo offline ni instalación.

## Estructura de `index.html`

Los módulos van en este orden dentro del script:

- **Utils**: utilidades (escape de HTML, toasts, descargas).
- **Storage**: capa de almacenamiento. Usa IndexedDB, cargada en memoria al arrancar para que las lecturas sigan siendo síncronas. Si IndexedDB no está disponible, usa `localStorage`.
- **Data**: conceptos, lecciones, SRS, errores, estadísticas, exportación y backup.
- **JSONImporter**: validación e instalación de lecciones en JSON.
- **AI**: llamadas a Gemini (ver más abajo).
- **TTS**: voz con Web Speech API.
- **Sesiones y vistas**: ejercicios, repetición espaciada, páginas y manejo de eventos.

## Dónde se guardan los datos

IndexedDB `lingua-field`, almacén `kv`, con estas claves: `concepts`, `lessons`, `srs`, `mistakes`, `meta`, `settings` y `ai`. Los datos son propios de cada origen: el archivo local y una URL publicada son apps distintas, así que para pasar datos entre ellas usa **Settings → Export Everything** y **Restore from backup**.

La clave `ai` (API key de Gemini, modelo y contador de uso) **no entra en ningún backup ni exportación**.

## Ejercicios y corrección

| Tipo | Qué hace |
|---|---|
| Multiple choice | Elegir el fragmento que completa una frase |
| Fill in the blank | Escribir el fragmento que falta. Siempre lleva una pista: la `hint` del ejemplo o, si no tiene, el significado del concepto; además la `translation` de la frase si existe y el número de palabras esperado |
| Which sentence is correct | Elegir entre la frase correcta y una incorrecta (de `commonMistakes`) |
| Meaning choice | Elegir el significado de la expresión (usa `meaning`) |
| Expression choice | Elegir la expresión que corresponde a un significado o a un sinónimo (usa `meaning` y `synonyms`) |
| Listening | Oír una frase y elegir la expresión |
| Word order | Ordenar las palabras de una frase: tocándolas, arrastrándolas (del banco a cualquier posición, reordenando o devolviéndolas) o con el teclado |
| Error correction | Reescribir correctamente una frase con error |
| Dictation | Escribir lo que se oye |
| Free production | Escribir una frase propia (sin calificar; opcionalmente corregida con IA) |
| Read aloud | Leer una frase de ejemplo en voz alta; la IA transcribe y la app la compara con la frase (práctica, sin calificar; ver «Leer en voz alta») |

La dificultad la fija la escalera del nivel de la lección (qué peldaños usa) y, en los repasos, la escalera de dificultad descrita arriba. Reglas generales:

- **Dos ejercicios seguidos del mismo concepto no son del mismo tipo** cuando hay alternativa en ese nivel, también en los reintentos tras un fallo.
- **Cómo se eligen las opciones incorrectas.** Solo salen de conceptos del mismo idioma. Van primero los de `related` (los que de verdad se confunden con este), luego los del mismo tipo y después el resto. Nunca se usa como distractor un concepto listado en `synonyms` ni uno con el mismo `meaning`, porque sería también una respuesta válida.
- **En los huecos de una frase** se prefieren opciones con la misma forma gramatical que la respuesta (-ing, -ed o forma base) y con la misma mayúscula inicial. Así la forma no delata la respuesta: en "I keep ___ my appointment" no sirve que solo una opción termine en -ing. En los phrasal verbs integrados, la respuesta delatada por su forma bajó del 25 % al 11 % (la comprobación es solo para inglés).
- Los ejercicios de significado solo necesitan `meaning`: funcionan aunque el concepto no tenga ejemplos.
- Si no hay otros conceptos con los que formar las opciones, el ejercicio se sustituye por otro.

**Programación del repaso (SRS).** Reglas simples y sin autoevaluación: (1) en la *primera lección* los conceptos quedan como aprendidos pero sus resultados **no cuentan** para el SRS ni para las estadísticas; (2) el primer repaso es **al día siguiente** y es la primera evaluación real; (3) cada concepto se evalúa solo como **correcto o incorrecto**, sin pedirte «fácil/difícil»; (4) correcto → el intervalo anterior × 1.5, redondeado hacia arriba (1 → 2 → 3 → 5 → 8 → 12…); (5) incorrecto → vuelve a **1 día** (y el concepto sigue contando como aprendido); (6) tras cada repaso se programa el siguiente según ese resultado; (7) los repasos usan **recuperación activa** (teclear/producir: escribir la palabra desde la traducción, el audio o la definición, traducir, dictado, completar escribiendo, corregir) y empiezan por los ejercicios más simples, subiendo de dificultad con cada repaso aprobado (ver «Recetas por nivel»). Solo cuentan los **primeros intentos**; si la sesión tuvo ejercicios de recuperación, solo ellos deciden el resultado, y si no, deciden todos los calificados. Practicar un concepto que aún no toca no lo aleja si aciertas, pero sí lo reinicia a 1 día si fallas. Los intervalos se anclan al inicio del día, pero nunca quedan a menos de 12 horas de cuando estudiaste (estudiar a las 23:59 no te deja el repaso a las 00:00).

### Cuando fallas un ejercicio

- **Ves tu respuesta junto a la correcta.** En los ejercicios escritos (completar, dictado, corregir, ordenar), las palabras que difieren se marcan en rojo (tuyas) y en verde (correctas). En los de opciones se resalta la que elegiste y la correcta. Si hay otras respuestas válidas, también se muestran.
- **El mismo ejercicio vuelve más tarde, no de inmediato.** Al pulsar Continue (o Enter), se reinserta unos 3 pasos más adelante, con las opciones en otro orden, y se repite hasta que lo aciertas. Solo si no queda nada más en la sesión se repite al momento ("Try again").
- **Tras 2 fallos del mismo ejercicio aparece "Skip this one".** Saltar cuenta como fallo y se muestra la tarjeta del concepto como repaso. Así un ejercicio difícil nunca se convierte en un muro.
- **No se muestra cuántos intentos te llevó.** Acertar tras un fallo solo dice "Correct!".
- **Solo cuenta el primer intento.** Como un ejercicio fallado se repite hasta acertarlo, contar todos los intentos haría que todo pareciera acertado. Por eso solo el primer intento decide el resultado del repaso; la app no muestra porcentajes ni estadísticas (el resumen de la sesión solo dice cuántos conceptos practicaste).

### Teclado en los ejercicios

- **Opción múltiple** (también significado, expresión, frase correcta y escucha): cada opción muestra su número. Pulsa `1`-`9` para elegirla, o `↑`/`↓` para moverte y `Enter` para confirmar.
- **Después de responder**, `Enter` pasa al siguiente ejercicio (o lo reintroduce si fallaste), como antes.

### Ordenar palabras: teclado y arrastre

- **Tocar:** una palabra del banco pasa al final de la frase; una colocada vuelve al banco.
- **Arrastrar:** funciona con ratón y con el dedo. Suelta una palabra del banco en cualquier posición de la frase (una barra marca dónde caerá), reordena las ya colocadas o arrástralas de vuelta al banco.
- **Teclear las primeras letras (sin ratón):** escribe el comienzo de la siguiente palabra y se coloca sola en cuanto solo queda una palabra distinta que encaje. Si hay varias (`s` encaja con *She* y *several*), sigue escribiendo (`se` → *several*); las candidatas se resaltan y una línea bajo el banco te dice cuántas quedan. Palabras repetidas (*the*, *the*) cuentan como una. Las demás teclas:
  - `Espacio`: confirma una palabra que es el inicio de otra (`i` → *I*, aunque también exista *if*). También se confirma sola si la siguiente tecla no encaja con ninguna palabra (`would` + `h` coloca *would* y empieza *h…*).
  - `Retroceso`: borra la última letra; sin letras escritas, devuelve la última palabra al banco.
  - `Esc`: borra las letras escritas.
- **Moverte por las fichas:** Tab para llegar a una, Enter o espacio para colocarla o quitarla, y ← → para mover una ficha colocada.
- Al terminar, `Enter` corrige. La corrección ignora mayúsculas, puntuación y espacios de más.

### La escalera: qué ejercicios lleva una sesión

**Cada nivel tiene su propia escalera**, una para vocabulario y otra para gramática, de lo más fácil (entender) a lo más difícil (producir). Cada escalón es un **grupo de ejercicios** que entrenan lo mismo con una dificultad parecida. El concepto recibe uno de ellos y los ejercicios del grupo rotan entre conceptos. Si a un concepto le falta un dato para un ejercicio usa otro del grupo; si ninguno se puede, se salta el escalón (siempre recibe al menos dos ejercicios).

**Códigos:** cada ejercicio tiene un código `NIVEL-ESCALÓN-EJERCICIO`. `A2-4-3` es el nivel A2, su cuarto escalón, el tercer ejercicio de ese escalón (dentro del escalón van del más fácil al más difícil). Un mismo ejercicio puede estar en varios niveles. Settings → Lesson ladder muestra los códigos.

Principios: primero se entiende, luego se oye, se usa en contexto, se construye, se escribe y se produce; el apoyo (tu idioma, las opciones, el audio) baja con el nivel; unir no es un escalón (es un ejercicio de la lección entera, ver abajo); leer en voz alta es un escalón propio, «Hablar», justo antes de producir, que se salta si Speaking está en off (en «some» lo reciben 1 de cada 3 conceptos).

**Vocabulario**

| Nivel | Escalones (ejercicios por concepto, sin contar Hablar) |
|---|---|
| A1 (6) | 1 Entender · 2 Entender al revés · 3 Oírla · 4 Definición (en tu idioma) · 5 En contexto · 6 Escribir palabras · Hablar |
| A2 (6) | 1 Entender · 2 Oírla · 3 En contexto · 4 Construir · 5 Escribir palabras · Hablar · 6 Producir |
| B1 (6) | 1 En contexto · 2 Definiciones (en inglés) · 3 Construir · 4 Escribir palabras · 5 Oraciones · Hablar · 6 Producir |
| B2 (5) | 1 En contexto · 2 Definiciones · 3 Escribir palabras · 4 Oraciones · Hablar · 5 Producir |
| C1 (4) | 1 Definiciones · 2 Escribir palabras · 3 Oraciones · Hablar · 4 Producir |
| C2 (4) | 1 Escribir palabras · 2 Oraciones · Hablar · 3 Producir guiado · 4 Producir libre |

**Gramática** (un concepto por lección, así que un escalón de más cuesta un solo ejercicio)

| Nivel | Escalones |
|---|---|
| A1 (4) | Reconocer la forma · Construir la frase · Completar el hueco · Hablar · Frase propia |
| A2 (6) | Reconocer la forma · Construir la frase · Completar el hueco · Oraciones · Corregir el error · Hablar · Frase propia |
| B1 (6) | Reconocer la forma · Construir la frase · Completar el hueco · Oraciones · Corregir el error · Hablar · Producir |
| B2 (6) | Construir la frase · Completar el hueco · Oraciones · Corregir el error · Hablar · Producir guiado · Frase propia |
| C1 y C2 (5) | Completar el hueco · Oraciones · Corregir el error · Hablar · Producir guiado · Frase propia |

Qué ejercicios hay en cada escalón (en orden de dificultad):

| Escalón | Ejercicios |
|---|---|
| Entender | A1: palabra → opciones en tu idioma (A1-1) y, al revés, tu idioma → opciones en inglés (A1-2). A2: ambos sentidos + definición en tu idioma → palabra |
| Oírla | audio → significado · audio → palabra · (A2 en adelante) palabra → elegir la grabación correcta |
| Definiciones | A1 y A2: definición en tu idioma → palabra. B1 en adelante: definición en el idioma que aprendes → palabra |
| En contexto | hueco con opciones · hueco con audio (con la traducción como pista) · elegir la frase correcta |
| Construir | ordenar la frase desde tu idioma · dictado de palabra · ordenar por audio |
| Escribir palabras | A1: traducción → palabra · hueco escrito · dictado de palabra. A2 y B1: traducción → palabra · hueco escrito · definición → palabra · varios huecos. B2 en adelante: hueco escrito · definición → palabra · varios huecos. La definición va en tu idioma en A1 y A2 y en inglés después |
| Oraciones | corregir el error · dictado de frase · traducir la frase |
| Hablar | leer una frase en voz alta (práctica, no se califica) |
| Producir | reescribir · responder una pregunta · frase propia (C2: guiado = reescribir y responder; libre = frase propia) |
| Gramática: Reconocer la forma | hueco con opciones · hueco con audio · frase correcta |
| Gramática: Construir la frase | ordenar · ordenar por audio |
| Gramática: Completar el hueco | hueco escrito · varios huecos (solo si algún ejemplo trae `blank`/`blanks`; si no, entra otro del grupo) |
| Gramática: Oraciones | traducir · dictado de frase |
| Gramática: Corregir el error | corregir la frase (necesita `commonMistakes`) |
| Gramática: Producir | reescribir · responder · frase propia |

Los ejercicios de unir ya no pertenecen a un concepto: son **de la lección entera**. Hay uno por cada 3 conceptos de la lección, redondeando hacia arriba (mínimo 1; si aún no tienes lecciones anteriores con qué mezclar, uno por cada 6), repartidos hasta el final de la sesión, y cada uno junta hasta 6 conceptos: unos 3 de la lección (distintos en cada ejercicio, así ninguno se queda fuera) y 3 de lecciones anteriores que ya viste (solo si faltan se usan conceptos aún no vistos). Se tolera 2 errores, no cuenta para el calendario de repaso y no se repite si fallas. **Las lecciones de gramática** (la mitad o más de sus conceptos son patrones gramaticales) no los llevan, y los patrones gramaticales nunca se usan como pareja. En el resto de los peldaños de cada concepto no hay ejercicios de unir.

**Se controla en Settings → Lesson ladder**: una pestaña por nivel que muestra sus dos escaleras (vocabulario y gramática), «exercises per concept» (de 2 a 8, vale para vocabulario **y** gramática: si es menos se omiten peldaños de en medio y se conservan el primero y el último; si es más se añaden peldaños de la lista completa; la gramática nunca repite un peldaño, así que tiene como máximo 6) y «concepts per session». Un botón restablece cada nivel o todos.

**Repasos:** solo ejercicios **activos** (escribir o producir, nunca opción múltiple ni unir). El peldaño depende del intervalo del concepto y entre los dos ejercicios del peldaño se alterna según las veces que lo has repasado.

Orden dentro de la sesión: se hace primero el peldaño más bajo pendiente entre los conceptos ya presentados, así que la sesión sube de reconocer a producir. Las tarjetas de presentación siguen apareciendo de a poco (parejas con 2, 3, 4 ejercicios entre una pareja y otra).

#### Tipos de ejercicio disponibles

- **Opción múltiple (los 11)**: palabra nativa → opciones en inglés · palabra en inglés → opciones nativas · definición nativa → palabra en inglés · definición en inglés → opciones nativas · definición en inglés → palabra en inglés · elegir la oración correcta · completar el hueco con opciones · audio de la palabra → opciones en inglés · audio de la palabra → opciones nativas · palabra → elegir el audio correcto · hueco → elegir el audio correcto (cada opción es un botón 🔊: tocarlo reproduce la grabación y la **selecciona**; la respuesta solo se da al pulsar **Check** o Enter, así puedes volver a escuchar y cambiar de opción).
- **Ordenar**: frase nativa → ordenar las palabras en inglés · audio → ordenar las palabras.
- **Escritura guiada**: frase nativa → escribirla en inglés · dictado de frase · completar el hueco escribiendo · corregir el error.
- **Varios huecos**: una frase con 2 a 4 huecos (cajas en línea) que se escriben a la vez; hay que acertar todos. Usa el campo `blanks` del ejemplo (ver «Campos de cada concepto»); Enter pasa al siguiente hueco.
- **Escritura libre**: escribe una oración con la expresión (opcionalmente revisada por la IA).
- **Unir pares (5 variantes)**: palabra ↔ significado en tu idioma (ambos sentidos) · palabra ↔ audio · palabra ↔ definición en inglés. Toca uno a la izquierda y su pareja a la derecha (las filas de ambas columnas quedan alineadas; en «palabra ↔ audio» los audios van a la **izquierda**); cuenta como UN ejercicio (4 pares). Las parejas salen de palabras que **ya has visto**, primero las de la misma lección y luego las de otras; solo si no hay suficientes vistas se cambia por otro ejercicio. Se considera acertado con a lo más 1 error. Necesita al menos 2 conceptos más del mismo idioma; si no, se cambia por ordenar frases.
- **Escribir la palabra (3 variantes)**: desde la traducción · desde el audio · desde la definición en inglés (la palabra se tapa dentro de la definición). Solo para expresiones cortas y sin fórmulas ni paréntesis.
- **Responder una pregunta** y **reescribir una oración** (escritura libre): usan los campos nuevos `questions` y `rewrites`; la IA los genera al crear la lección y los puedes editar en el editor de conceptos. Si un concepto no los tiene, se cambia por «escribe una oración». Con la clave de Gemini puedes pedir la revisión ✨ de tu respuesta.

El apoyo en la lengua materna desaparece solo con el nivel: en A1 casi todo el reconocimiento usa español ⇄ inglés, y a partir de B2 todo es en inglés.

## Práctica libre
Home → **Free practice** abre un panel para practicar lo ya estudiado sin tocar el calendario de repasos.
- **Qué conceptos:** *Weak ones* (los que fallaste alguna vez o siguen con intervalo de 1–2 días) o *Everything I have studied*.
- **Qué ejercicios:** marcas los tipos que quieras (los mismos de las recetas, incluido Read aloud si tienes micrófono y API key). Los tipos que ninguno de tus conceptos puede generar aparecen deshabilitados. Tu elección se recuerda.
- **Cuántos:** 5, 10 (por defecto) o 20. Los tipos marcados se reparten por turnos y cada uno usa primero los conceptos con menos ejercicios en la sesión.
- **Es solo práctica:** no cambia intervalos, no registra errores en la lista de *Mistakes* y se puede repetir con **Practice again**. Un ejercicio fallado vuelve más tarde en la misma sesión, como siempre. Sí cuenta como actividad del día (racha) y puedes marcar «mi respuesta también es válida», que mejora el contenido.

## Estudio de una lección (por sesiones)

Una lección se estudia en **sesiones de N conceptos** (N depende del nivel, ver la receta; configurable por nivel en Settings → Lesson ladder), así que una lección grande no se convierte en una sesión interminable. Las tarjetas de presentación van **en parejas**, y tras cada pareja vienen sus ejercicios antes de ver más tarjetas: con 5 conceptos nuevos el orden es 2 tarjetas → 2 ejercicios → 2 tarjetas → 3 ejercicios → 1 tarjeta → el resto de los ejercicios (después 4 y se queda en 4; `ReviewSession.INTRO_GROUP`). Funciona igual con cualquier tamaño de tanda: con 10 son 5 parejas, siempre poco a poco. Los primeros ejercicios después de cada pareja cubren esos conceptos recién vistos y el resto de los huecos retoma los conceptos anteriores de la misma lección que han tenido menos práctica. Solo se presentan los conceptos de la tanda actual que aún no has visto.

- La app recuerda por dónde vas: la siguiente tanda toma los 5 primeros conceptos de la lección que aún no has estudiado, en el orden del archivo. Un concepto cuenta como estudiado cuando ha terminado sus ejercicios en una sesión.
- Si quedan menos de 5 nuevos, la tanda se completa con repasos (los más atrasados o débiles). Cada uno lleva un solo ejercicio, elegido con la escalera de dificultad según su intervalo.
- Cuando ya has estudiado toda la lección, el botón pasa a repasar los 5 más débiles.
- Al terminar una tanda, el resumen ofrece **Next batch** mientras queden conceptos nuevos.
- En el detalle de la lección ves el progreso (por ejemplo "5 of 12 studied · batch 2 of 3").
- **Reanudar:** si dejas una lección a medias, el avance se guarda en este dispositivo (no se sincroniza con Drive) antes de cada ejercicio. Al volver a pulsar el botón de esa lección aparece «Continue / Start over». Se descarta al terminar la sesión o pasados 30 días.
- **Orden de dificultad:** en una sesión, siempre toca primero el ejercicio pendiente más fácil de entre los conceptos ya presentados: reconocimiento (opción múltiple, unir, ordenar), luego escribir y al final producción libre. Solo las tarjetas nuevas rompen un poco la escalera, porque sus primeros ejercicios fáciles aparecen cuando se presentan. La práctica libre también sube de fácil a difícil.
- Los conceptos nuevos solo entran por las lecciones. Los repasos (botón del banner de Home) incluyen únicamente conceptos que ya estudiaste y que están pendientes.

## Pantalla de inicio

El inicio (**Home**) es la lista de lecciones:

- Arriba, un banner con los conceptos listos para repasar y el botón **Review →**, que arranca la sesión directamente (repasa solo lo ya estudiado y pendiente). Si no hay nada pendiente pero ya estudiaste algo, el botón es **Refresh a few →** y arranca un repaso corto y tranquilo. Junto a él, en cuanto hayas estudiado algo, está **Free practice** (ver abajo).
- **Explore Lessons**: todas las lecciones del idioma en orden, con numeración. Cada tarjeta indica su estado: *Completed* (botón **Review →**), *In Progress* con barra y "3 of 7 concepts studied" (**Resume →**) o sin empezar (**Start →**); la siguiente lección lleva la etiqueta *Up next*. Tocar la tarjeta abre el detalle de la lección.
- Al entrar, la pantalla se coloca en la **siguiente lección**: las anteriores quedan arriba y las que faltan, abajo.
- **Filter by topic** filtra por título, descripción, objetivos, etiquetas y por los conceptos de cada lección.
- Con más de un idioma aparecen botones para elegirlo (se recuerda el último). Las palabras que guardes desde el diccionario forman la tarjeta *My Concepts*, fuera del orden.
- Al final de la lista está el botón **Import Lesson (JSON)**.
- Navegación: **Home · Library · Settings**, en una barra inferior con iconos, igual en celular y en computadora (se oculta durante los ejercicios). La app usa una columna en teléfono y, en pantallas de 900 px o más, una página más ancha (hasta 1120 px) con lecciones y conceptos en dos columnas (Ajustes también se reparte en dos), (la barra inferior y los ejercicios se mantienen iguales). No hay lista de errores: el registro de errores se sigue guardando y alimenta los ejercicios de corregir, pero no tiene pantalla.

## Formato del archivo de lección (importar)

Un archivo `.json` con una lección y sus conceptos. Se importa desde el final de la pantalla de inicio: **Import Lesson (JSON)**.

```json
{
  "formatVersion": "1.0",
  "lesson": {
    "id": "lesson_airports",
    "title": "Airports",
    "language": "en-US",
    "level": "B2",
    "objectives": [
      "Pedir ayuda en el aeropuerto",
      "Usar check in / check out con naturalidad"
    ],
    "description": "Opcional: resumen de una línea para la tarjeta de la lección.",
    "explanation": "Opcional: texto que explica el tema. Si no lo incluyes, puedes generarlo con IA."
  },
  "concepts": [
    {
      "id": "concept_check_in",
      "type": "phrasal_verb",
      "expression": "check in",
      "meaning": "to register on arrival at a hotel or airport",
      "translation": "registrarse",
      "meaningNative": "opcional: la definición en tu idioma (la usan los ejercicios definición nativa ⇄ inglés)",
      "questions": [{"question": "opcional: pregunta abierta que se responde usando la expresión", "sample": "respuesta modelo"}],
      "rewrites": [{"original": "opcional: oración sin la expresión", "sample": "la misma oración usando la expresión"}],
      "level": "B2",
      "ipa": "/tʃek ɪn/",
      "etymology": "Opcional: de dónde viene la expresión.",
      "patterns": ["check in (at + place)"],
      "examples": [
        {
          "text": "We checked in two hours early.",
          "blank": "checked in",
          "answers": ["checked in"],
          "hint": "past tense of the phrasal verb",
          "translation": "Hicimos el registro dos horas antes.",
          "distractors": ["checked on", "checked up", "check in"]
        }
      ],
      "commonMistakes": [
        { "wrong": "We checked at the hotel.", "correct": "We checked in at the hotel." }
      ],
      "synonyms": [],
      "antonyms": ["check out"],
      "related": [],
      "tags": ["travel"]
    }
  ]
}
```

### Campos de `lesson`

| Campo | Obligatorio | Descripción |
|---|---|---|
| `id` | sí | Identificador único. Reimportar el mismo `id` actualiza la lección. |
| `title` | sí | Título. |
| `language` | sí | Código de idioma, por ejemplo `en-US`. |
| `level` | no | Nivel (B2, C1…). |
| `objectives` | no | Array de textos no vacíos con lo que el alumno podrá hacer. Se muestran en la lección y sirven de base para generar la explicación con IA. |
| `description` | no | Resumen corto (una línea) que se muestra en la tarjeta de la lección. |
| `explanation` | no | Texto que explica el tema de la lección (en gramática: qué es, cómo se forma, cuándo se usa…). Si falta, el botón **✨ Generar explicación con IA** lo crea a partir de los objetivos (y de los conceptos si no hay objetivos). Las líneas que empiezan por `## ` se muestran como títulos y las que empiezan por `- ` como viñetas. |
| `tags`, `prerequisites` | no | Arrays de textos. |

### Campos de cada concepto

- **Obligatorios**: `id` (único en el archivo), `type`, `expression`, `meaning`.
- **`type`**: `vocabulary`, `phrasal_verb`, `idiom`, `collocation`, `expression`, `grammar_pattern` o `sentence_pattern`.
- **Opcionales**: `level` (por defecto B2), `translation`, `meaningNative` (definición en tu idioma; sin ella no se usan los ejercicios «definición nativa → palabra»), `questions`, `rewrites`, `ipa`, `etymology`, `notes`, `patterns`, `examples`, `commonMistakes`, `synonyms`, `antonyms`, `related`, `tags`.
- **`examples`**: array de objetos. Cada uno lleva:

  | Campo | Obligatorio | Para qué sirve |
  |---|---|---|
  | `text` | sí | La frase completa. |
  | `blank` | sí | Fragmento de `text` (debe aparecer tal cual) que se oculta en los ejercicios de completar y de opción múltiple. |
  | `answers` | sí | Array con las respuestas válidas para el hueco. |
  | `hint` | no | Pista breve que se ve bajo el hueco en completar y en opción múltiple, por ejemplo "result in the past". Sirve para evitar respuestas ambiguas, sobre todo en gramática. No debe contener la respuesta. |
  | `translation` | no | Traducción de **esa** frase. Se muestra bajo cada ejemplo en la tarjeta y en el detalle, y en "ordenar palabras" como pista (si falta, se usa la `translation` del concepto, que en gramática suele ser una fórmula y no una frase). |
  | `blanks` | no | Para estructuras de varias partes ("If I **were** rich, I **would** travel"): lista, en orden, de 2 a 4 fragmentos de `text`; el primero es `blank`. Activa el ejercicio **Fill several gaps**: varios huecos en la misma frase, todos deben estar bien. En el editor, campo «More gaps». |
  | `distractors` | no | Opciones incorrectas plausibles para la opción múltiple de esa frase (ver abajo). |

  **Recomendado: 4 o más ejemplos por concepto.** Las frases se reparten sin repetirse dentro de una sesión mientras haya ejemplos sin usar; con menos de 3 se repetirán, y la importación te avisa.

  **Cómo escribir `distractors`.** Deben ser formas que fallen *en ese hueco*: el mismo tipo de pieza que la respuesta, pero incorrecta. Evita las que serían también correctas (en "If he spoke Japanese, he ___ the job", `would get` es una frase válida y no sirve). Con 2 o más, la opción múltiple usa solo las tuyas; con 0 o 1, se completan con opciones automáticas hasta tener 3. La importación rechaza un distractor que coincida con una respuesta correcta.
- **`commonMistakes`**: array de `{ wrong, correct }` (la frase incorrecta y su versión correcta, con la misma idea). Se usan en dos ejercicios: "¿Qué frase es correcta?" (la frase incorrecta es el distractor) y la corrección de errores escrita. Sin `commonMistakes`, el concepto no tendrá ninguno de los dos, y la importación te avisa.

### Qué pasa al reimportar

- Un concepto sin `language` hereda el de la lección.
- Si el archivo trae `description` o `explanation`, sustituye a la actual. Si no los trae, **se conserva el que ya tenía la lección** (por ejemplo, una explicación generada con IA).
- Los conceptos reimportados conservan su explicación generada con IA si el archivo no incluye una.
- Los `objectives` siempre se reemplazan por los del archivo.

### Errores de validación

La importación se rechaza, con un mensaje por problema, si falta `formatVersion`, `lesson`, `lesson.id`, `lesson.title` o `lesson.language`; si `concepts` está vacío; si un concepto no tiene `id`, `expression`, `meaning` o `type`, o repite un `id`; si `examples` no es un array; si `objectives` no es un array de textos no vacíos; si un ejemplo no es un objeto con `text`, un `blank` que aparezca en el `text` y un `answers` con textos; si `hint` o `translation` no son un texto; o si `distractors` no es un array de textos o contiene una respuesta correcta; y si `description` o `explanation` no son un texto.

## IA (Gemini)

Todo bajo demanda: nada se llama solo, ni al importar ni al abrir un ejercicio; cada llamada es un clic tuyo. Se configura en **Settings → AI (Gemini)**: API key, idioma de la explicación y modelo (por defecto el alias `gemini-flash-latest`, que no se retira con cada versión; puedes escribir cualquier otro id). Opcionalmente, en **Model per task** puedes elegir otro modelo para cada tipo de tarea: *escribir lecciones y explicaciones* (p. ej. Pro), *revisiones rápidas* (frase, «por qué», diccionario; p. ej. Flash-Lite) y *escuchar tu voz*. Un campo vacío usa el modelo general; si el modelo de una tarea deja de existir, la app lo vacía y usa el general. El botón **Detect models** consulta a la API qué modelos puede usar tu key; si el modelo guardado deja de existir, la app lo detecta y cambia sola a uno disponible.

- **Explicación de un concepto**: botón **✨ Explicar con IA** en el detalle del concepto y en las tarjetas de presentación y repaso. Genera la idea clave de uso, el registro (solo si no es neutral), la región (solo si es exclusiva de una zona), la etimología y hasta 2 errores típicos (estos dos últimos detrás de «Ver más»). Se guarda en `concept.explanation`.
- **Explicación de una lección**: botón **✨ Generar explicación con IA** en el detalle de la lección. Se guarda en `lesson.explanation` (el resumen corto `description` no se toca). Si la explicación venía de un archivo importado, pide confirmación antes de reemplazarla.
  - Si el tema de los objetivos es gramatical, la IA debe *enseñarlo*, no resumirlo: qué es, cómo se forma (con fórmulas y ejemplos), cuándo se usa y con qué se confunde, comparación con tu idioma y errores típicos. Son 200-350 palabras en secciones.
  - Si el resultado es demasiado corto o sin secciones, la app lo rechaza y vuelve a pedirlo una vez, indicando el motivo. Si sigue siendo superficial, muestra un error en lugar de guardarlo.
  - El formato del texto (`## ` para títulos, `- ` para viñetas) es el mismo si la escribes tú en el JSON.

- **✨ Check with AI** (producción libre): tras escribir tu frase, la IA dice si es correcta y si usa bien el concepto, te da la versión corregida (con las diferencias marcadas) y una explicación breve en tu idioma. Mientras no lo pidas, la producción sigue sin calificarse. Si la pides, funciona como cualquier otro ejercicio: el primer intento cuenta para el SRS; un fallo se anota una vez en *Mistakes* y el ejercicio vuelve más tarde (con *Skip* tras un par de fallos). Tu frase se envía como dato entre delimitadores, para que un texto dentro de ella no pueda dar instrucciones al modelo.
- **✨ Why was I wrong?**: aparece en todos los ejercicios con respuesta cerrada o escrita cuando fallas (en la producción libre, la explicación llega con *Check with AI*). Explica por qué tu respuesta no sirve, por qué la correcta sí, y la regla para recordarlo (máx. ~90 palabras). La explicación solo se guarda mientras ves esa pantalla. Además, la IA valora si tu respuesta podría ser una alternativa válida y, si lo cree, te lo avisa junto al botón de abajo.
- **✓ My answer is also valid**: en los ejercicios escritos (*fill blank*, *dictation*, *error correction* y *word order*) puedes añadir tu respuesta como válida. Pide confirmación y, al aceptar, la guarda para siempre en el ejemplo (o en el error común) como `accepted`, por tipo de ejercicio, y re-puntúa ese intento como acierto: el SRS y *Mistakes* olvidan el fallo falso. Si ya habías fallado ese ejercicio antes, solo cambia este intento. No se ofrece en las respuestas cerradas, porque ahí no hay otra respuesta posible. Las `accepted` se exportan con el contenido, se admiten en el JSON (`"accepted": {"fill_blank": ["..."]}`) y se conservan al reimportar la lección.
- Ambos botones solo aparecen si hay API key (sin ella, la producción muestra un aviso). Si la respuesta tarda y ya pasaste al siguiente ejercicio, se descarta. Cada uso es una llamada de Flash (unos cientos de tokens).

- **📖 Diccionario (toca una palabra)**: consultar nunca se penaliza ni cuenta en los errores o el repaso, y está disponible **en cualquier momento**, antes y después de responder, en todos los tipos de ejercicio.
  - Los enunciados (huecos, opción múltiple, corregir, significado, producción) tienen las palabras tocables directamente. También las del significado y los ejemplos en las tarjetas de presentación y repaso y en el detalle del concepto, y la frase completa tras responder.
  - El botón **📖 Dictionary** de cada ejercicio activa el *modo diccionario*: las palabras de las **opciones** y del **banco de palabras** pasan a ser consultables (elegir y construir quedan en pausa mientras está activo, para no confundir un toque con una respuesta) y aparece una caja para **buscar cualquier palabra o expresión** (útil con audio, dictado o cuando no hay texto). Lo que ya habías escrito se conserva. Se mantiene activo de un ejercicio al siguiente hasta pulsar **Done**.
  - El popover muestra: lema y categoría, traducción **según esa frase** (en la búsqueda manual, sin frase), otras acepciones, definición corta, formas (conjugaciones, plural, comparativos…), si forma parte de un phrasal verb o modismo, y una nota. Antes de llamar a la IA se mira tu biblioteca: si la palabra ya es un concepto, lo ves de inmediato. Cada consulta es una llamada de Flash y se guarda para siempre (clave `dict`, hasta 1500 entradas; no entra en los backups), así que repetirla es gratis y funciona sin conexión. **＋ Save as concept** la guarda como concepto de vocabulario en *My Concepts* (con la frase como ejemplo cuando la hay). Se cierra con Esc, tocando fuera o al continuar. Solo ratón o toque (las palabras no entran en el orden del Tab).

La petición sale directamente del navegador hacia la API de Gemini, y Settings muestra un contador de llamadas y tokens usados.

### Leer en voz alta
Ejercicio de habla (familia Speaking). Necesita micrófono y tu API key, y lo controlas en **Settings → Speaking exercises**: *Off*, *Some* (por defecto) o *All*; con *Off* no sale en ningún lado.
- **En lecciones y práctica libre** sale al final de los ejercicios de un concepto (1 de cada 3 conceptos con *Some*) y **no se califica**, como el resto de la primera pasada.
- **En repasos** (casilla «Also in reviews», activada por defecto) sale en 1 de cada 3 repasos de un concepto con *Some*, en todos con *All*. **Si lo lees bien (80 % o más), cuenta como repaso correcto.** Si no, **nunca cuenta como error**: ves la transcripción, las palabras que no coincidieron y un consejo, puedes **intentarlo otra vez** las veces que quieras, y si prefieres puedes pasar a un ejercicio escrito del mismo concepto, que sí se califica.
1. Ves una frase de ejemplo; puedes escucharla, grabarte (hasta 15 s) y pulsar **Check my reading**.
2. El audio se envía a Gemini (modelo de la tarea «escuchar tu voz») **sin la frase objetivo**, para que transcriba lo que dijiste y no lo que esperaba oír. Devuelve solo la transcripción literal (se muestra como «Transcript (model)»). No se comenta nada sobre pausas, vacilaciones ni ritmo: quien aprende un idioma las tiene y no cuentan.
3. La comparación con la frase la hace la app (se da por buena si coincide al menos el 80 %, lo importante es que se te entienda): marca las palabras que no coinciden (caracteres, en japonés/chino) y muestra «X de N».
4. **El consejo parte del sonido, no de lo que "dijiste".** La transcripción es lo que el modelo *oyó*, así que si pone «will» donde la frase tiene «would», la app dice «sonó como *will*», no «dijiste *will*»: tú intentabas decir *would* y el sonido se acercó a la otra palabra. Cuando hay diferencias, se hace una consulta corta de texto (tarea «quick checks») que explica en tu idioma qué sonido decide la diferencia (la *d* final, una letra muda, una vocal), qué suelen hacer con él los hispanohablantes y qué hacer la próxima vez. Aparece bajo «Sound» unos segundos después; si falla, solo se omite. No se envía audio en esa consulta, solo la frase, la transcripción y las diferencias.
Límites a tener en cuenta: es una guía, no una nota. Detecta palabras omitidas o cambiadas, no evalúa fonemas ni acento, y la transcripción puede equivocarse. **En lecciones no cambia el calendario ni registra errores; en repasos solo suma cuando lo lees bien y nunca resta**, y nunca es el único ejercicio de un concepto. El audio viaja a Google; según sus términos, el nivel gratuito de la API puede usar los datos para mejorar sus productos. La grabación solo vive en memoria. En Safari (iPhone) la grabación se convierte a WAV en el navegador antes de enviarla; ese camino no se ha probado en un dispositivo real.

## Crear contenido con IA

Ambas funciones usan tu API key de Gemini, hacen **una llamada por clic** y no guardan nada hasta que tú confirmas.

- **＋ New lesson** (Home): te deja elegir entre *With AI* y *Manual*. *Manual* pide título, nivel, idioma y descripción, crea la lección vacía y te lleva a su página, donde añades conceptos con ⋯ → *Add a concept*.
- **✨ Con IA** (opción de New lesson): escribes un tema (p. ej. "frases para una entrevista de trabajo"), eliges idioma, nivel (A2–C2) y número de conceptos (5–8). Gemini genera una lección completa (objetivos, conceptos, 4 ejemplos con distractores, errores comunes). Ves una vista previa y eliges *Add lesson*, *Regenerate* o *Edit topic*. Se evitan conceptos que ya tienes y se descartan los incompletos o con huecos que no aparecen en la frase; si la primera respuesta no sirve, hay un reintento automático con el motivo. La explicación larga de la lección se genera después con el botón ✨ de siempre.
- **✨ From a sentence** (cabecera de Library): pegas una frase o texto que viste o escuchaste; Gemini propone hasta 5 expresiones que valga la pena aprender (la primera frase de ejemplo es la tuya). Marcas cuáles guardar y van a **My Concepts** con la etiqueta `captured`. Las que ya tienes aparecen deshabilitadas.
- Lo que escribes se manda entre `<<< >>>` como datos, nunca como instrucciones.

## Editar y borrar

**Orden de la lección:** una sesión toma los conceptos nuevos en el orden exacto de la lección, sean gramática o vocabulario. Las lecciones del curso y las creadas con IA ya ponen la gramática primero.

**Navegación en Home:** el banner de repaso se queda fijo arriba mientras haces scroll por las lecciones, pero solo cuando hay conceptos por repasar (si no, se desplaza con la página), y un botón redondo «volver arriba» aparece abajo a la derecha (en cualquier pantalla larga) cuando has bajado un buen tramo.

**Borrar varias lecciones a la vez:** en *Modules* (Home → Manage modules…) cada lección tiene una casilla y cada módulo una casilla para marcar todas sus lecciones. Con alguna marcada aparece una barra con «Delete selected». El diálogo permite borrar también sus conceptos (nunca los que use una lección que conservas) y descargar antes un JSON de respaldo.

- **Lección** (botones en la página de la lección): **✎ Edit lesson** (título, nivel, idioma, descripción, objetivos, explicación, etiquetas y orden de los conceptos), **＋ Add concept** (formulario completo para un concepto nuevo dentro de esa lección) y **🗑 Delete** (con casillas: borrar también sus conceptos con su progreso y errores —solo los que ninguna otra lección usa— y descargar antes la lección en JSON).
- **Concepto** (ficha en Library): **✎ Edit** con un formulario por campo (expresión, tipo, nivel, idioma, significado, traducción, definición en tu idioma, IPA, patrones, sinónimos, notas, etimología, etiquetas, ejemplos con hueco/respuestas aceptadas/traducción/pista/opciones incorrectas y errores comunes) y **🗑 Delete**. Se valida que el hueco aparezca en la frase y que ninguna opción incorrecta sea también correcta. Si no cambias la frase, las respuestas que marcaste como válidas se conservan; si cambias el significado, se descarta la explicación de IA guardada (ya no coincide).

## Audio automático
Para escuchar las palabras tanto como se pueda, la voz se activa sola (Ajustes → **Play audio automatically**, activado por defecto):
- en los ejercicios de **escucha, dictado, «escribe lo que oyes»** y **ordenar desde audio**: suena al abrirse el ejercicio;
- al aparecer una **ficha** de presentación o de repaso: se dice la expresión y, después, su primer ejemplo;
- en **unir pares**: al tocar una palabra escrita en el idioma que aprendes (las traducciones y definiciones no suenan);
- en **ordenar palabras**: al colocar cada palabra (tocando, arrastrando o con el teclado);
- **después de responder** (bien o mal): se dice la respuesta correcta y nada más; en huecos, traducción y ordenar, la frase completa; si la respuesta es una palabra o una expresión, solo esa palabra. En producción libre («responder», «reescribir») no se dice nada. Al abrirse un ejercicio **solo suena lo que es el ejercicio** (escucha, dictado, ordenar por audio): nada que dé la respuesta. En los ejercicios con opciones que son grabaciones hay que tocar cada una. Si el sonido de acierto/error está activado, la voz espera unos 0,4 s para no taparse con él.
Los botones 🔊 siguen funcionando aunque lo desactives. El audio automático solo funciona en navegadores con síntesis de voz.

## Library
- Muestra **un idioma a la vez** (los botones de idioma son los mismos de Home y recuerdan tu elección). Buscar y filtrar solo afecta a ese idioma.
- Las etiquetas viven en un filtro plegado («Filter by tag», con el número de etiquetas, de más a menos usadas). Se ocultan las que solo repiten el nivel (`a1`, `b2`…) y las tarjetas ya no las muestran.
- Las fichas de palabra, de lección y de presentación comparten un mismo diseño: tipo · nivel, expresión, significado y botones redondos iguales (🔊 escuchar, 🎤 grabarte, ▶ oírte). Editar/borrar están en la barra superior de la página.
- En japonés y chino las lecturas (furigana/pinyin) van centradas sobre su kanji y las palabras no llevan subrayado punteado.

## Buscar conceptos

La búsqueda está en **Library** (expresiones, significados y etiquetas). Ya no hay un buscador en la barra superior: desde cualquier pantalla, menos durante un ejercicio, la tecla **/** te lleva a Library con el cursor en la caja de búsqueda.

## Reiniciar el progreso

Para volver a ver cómo se comporta una lección desde cero:

- **Una lección**: en su página, botón **↺ Reset progress** (aparece cuando ya has estudiado algo de ella).
- **Todas**: en **Settings → Backup → Start over**.

Antes de reiniciar se abre una confirmación con dos casillas, ambas marcadas por defecto: *Also clear the mistakes logged for these concepts* y *Download a progress backup first* (descarga `lingua-field-progress-backup.json`, que se restaura con "Restore from backup"). Reiniciar deja los conceptos como "nunca estudiados": programación del repaso y tarjetas de presentación. **No toca** las lecciones, los conceptos, las explicaciones de IA, las respuestas que marcaste como válidas, el diccionario ni los ajustes. Las estadísticas globales (sesiones y tiempo de estudio) tampoco cambian. Si un concepto está en varias lecciones, se reinicia en todas, porque el progreso es del concepto. Una sesión en curso se descarta.

## Exportar

- **Export Everything**: contenido, progreso y configuración (sin la API key).
- **Export Content**: lecciones y conceptos.
- **Restore from backup** (Settings): comprueba que el archivo sea un backup (uno de contenido, `lessons`/`concepts` como lista, se rechaza y te manda a *Import Lesson*), te dice qué va a reemplazar y pide confirmación antes de tocar nada. Acepta tanto *Export Everything* como *Export Progress*.

### Sincronización con Google Drive
En **Settings → Google Drive** pegas tu OAuth Client ID (aplicación web, con el dominio de la app como origen autorizado) y pulsas **Conectar**. La app guarda una copia privada en la carpeta oculta de la app en tu Drive (contenido, progreso y ajustes; nunca la API key de Gemini) y la actualiza sola unos segundos después de cada cambio. Los cambios que solo tocan el contador de la IA o el diccionario no disparan subidas, porque no forman parte de la copia.
- **Fusión en vez de reemplazo.** Antes de subir, y al volver a la ventana, la app comprueba si otro dispositivo guardó algo nuevo en Drive. Si es así, descarga esa copia y la **une** con la de este dispositivo; después sube el resultado. Ya no pregunta ni sobrescribe: ningún lado pierde datos.
  - Conceptos, lecciones, módulos y errores registrados se unen (lo que solo existe en un lado se conserva).
  - Para cada concepto gana el lado que lo **repasó más recientemente** (su intervalo, fallos y repeticiones y, si el concepto existe en ambos, también su contenido). Si ninguno lo ha repasado, se queda el de este dispositivo.
  - Los ajustes no se mezclan: cada dispositivo conserva los suyos. Contadores como sesiones y tiempo de estudio toman el mayor de los dos.
  - **Borrados.** Al borrar una lección, un concepto o un módulo se anota en un registro (dentro de los datos, así viaja a Drive). Al sincronizar, lo borrado en un dispositivo se borra también en los demás y no vuelve a aparecer. Si más tarde vuelves a crear o importar algo con el mismo id, esa versión nueva gana. Las anotaciones se limpian solas a los 180 días; un dispositivo que pase más tiempo sin conectarse podría traer de vuelta algo borrado.
  - Ojo: un borrado se propaga a todos tus dispositivos, incluso si en otro habías repasado ese concepto después. Antes de borrar contenido que quizá quieras recuperar, marca la casilla de respaldo del diálogo o usa «Export everything».
  - «Reiniciar progreso» no entra en el registro: si el otro dispositivo repasó ese concepto después del reinicio, gana su progreso.
- El permiso de Google dura cerca de una hora. La app lo renueva sola antes de subir; si Google necesita que intervengas, avisa en el texto de estado y deja de subir hasta que pulses **Conectar** otra vez. Tus cambios siguen guardados en el dispositivo.
- Al reconectar se aplica la misma fusión; no hay preguntas.

### Furigana y pinyin (japonés / chino)
Las lecturas se guardan en formato Anki: `食[た]べる`, `你[nǐ]好[hǎo]` (campo `ruby` en el concepto y en cada ejemplo; al quitar los corchetes debe quedar exactamente el texto). Se muestran sobre el texto en lecciones, ejercicios y fichas; se activan/desactivan en Ajustes. La IA las genera al crear lecciones japonesas/chinas; para lo que ya tienes, usa «✨ Add readings» en la lección o en el concepto (una llamada por clic, hasta 10 conceptos). También puedes escribirlas en el editor. Sin lectura guardada no hay furigana (la app es offline y no trae diccionario), pero los kanji ya conocidos se reutilizan en textos nuevos.

**Respuestas escritas en japonés/chino.** Se comparan sin espacios ni signos de puntuación (`、 。 ！ ？`…), con katakana = hiragana y, si la lección tiene furigana/pinyin, **kanji = su lectura**: `食べる`, `たべる`, `タベル` y `食 べ る` valen igual. Para que acepte kana en lugar de kanji hace falta que el concepto tenga lectura (usa «✨ Add readings»); si no, puedes usar «aceptar mi respuesta» al fallar.

### Módulos
Las lecciones viven en módulos (carpetas con orden propio). En Home → «📂 Modules» puedes crear, renombrar, borrar y ordenar módulos con ↑↓, ordenar las lecciones dentro de cada uno y moverlas a otro módulo con el selector. Home sigue ese orden (y numera las lecciones en esa secuencia). Lo que ya tenías queda en el módulo «General» (no se puede borrar; al borrar otro módulo sus lecciones pasan ahí). Al importar una lección, puedes añadir el campo opcional `"module": "Nombre"` para que se coloque en ese módulo (se crea si no existe). Los módulos se guardan en el respaldo.

### Cursos: agrupar módulos, ocultar y archivar

En **Modules** cada idioma tiene su botón *New course*. Un curso agrupa módulos; dentro de cada módulo eliges su curso con el selector *Course*. Cada curso tiene un estado:

- **Active**: se ve en Home y sus palabras se repasan.
- **Hidden from Home**: no aparece en Home, pero sus palabras siguen saliendo en los repasos.
- **Archived**: no aparece en Home y sus palabras quedan fuera de repasos, práctica libre y contadores. No se borra nada; al volver a *Active* todo sigue como estaba. Si un concepto también está en una lección de un curso activo, se sigue repasando.

Borrar un curso no borra sus módulos ni lecciones, solo los deja sin agrupar. Los cursos se sincronizan con Drive (con lápidas, como los módulos) y la exportación de módulos incluye el nombre del curso. El plan de **Cursos (plan → lecciones)** crea solo su curso con el nombre del plan y mete en él sus módulos de unidad.

### Modo oscuro

En **Settings → Appearance** eliges *Same as device* (sigue el modo del sistema), *Light* o *Dark*. La elección se guarda solo en ese dispositivo (localStorage, clave `lf-theme`), no se sincroniza con Drive. Los colores son variables CSS (`--paper`, `--ink`, `--surface`…) redefinidas para el tema oscuro en `index.html`.

### Límites de repaso
En Settings → *Reviews* eliges cuántos conceptos entran en cada tanda de repaso (por defecto 20) y el máximo diario (por defecto 60). El contador cuenta los conceptos vencidos que terminas de repasar en el día. Al llegar al máximo, Home lo dice y el botón pasa a *Review more*, que sigue repasando sin el tope diario (siempre por tandas).

### Cursos avanzados: vocabulario libre
Con `"freeVocabulary": true` en el blueprint, la IA ya no limita los ejemplos al vocabulario de lecciones anteriores: los escribe en inglés natural y más largo, y reutiliza las estructuras ya enseñadas. Úsalo en cursos B2 o superiores; en los de nivel básico déjalo apagado.

### Varios cursos a la vez

Cada blueprint se identifica por su idioma y su `id` (campo opcional del JSON) o, si no lo trae, por su `name`. Al cargar un archivo:

- Si coincide con un curso ya cargado, **lo actualiza** (por ejemplo, para traer los objetivos nuevos).
- Si es distinto, **se agrega** junto a los demás con ids de lección propios (`crs_<curso>_u01l1`), así que no pisa nada aunque las unidades y lecciones se llamen igual.

En la pantalla Curso aparece un selector con tus cursos y su avance. "Quitar este plan" solo quita el plan activo; las lecciones ya escritas se quedan. El plan único de versiones anteriores se migra solo y conserva sus ids.

### Grafías regionales (US/UK)

Cuando una palabra tiene otra grafía válida en otra variante del idioma (*advisor / adviser*, *color / colour*), **la IA lo anota al crear la lección**, en el campo `spellingVariants` del concepto: una lista de objetos con la grafía de cada región, por ejemplo `[{"US":"advisor","UK":"adviser"}]` (vacía casi siempre). La app no trae ninguna lista propia: solo respeta lo que trae la lección. Con ese campo, al calificar una respuesta escrita (y al leer en voz alta) **cualquiera de las dos grafías cuenta como correcta**. Si importas una lección a mano, puedes añadirlo tú al concepto. En lecciones ya creadas no existe el campo; ahí sigue funcionando el botón «My answer is also valid».

Cuando la explicación de la IA ve que tu respuesta solo difiere en una grafía o uso regional, dice que **ambas son válidas y cuál se usa en cada región** (por ejemplo «advisor es la grafía americana y adviser la británica»), sin decir que una sea mejor o más precisa.

### Objetivo en el blueprint del curso
Cada lección del blueprint puede llevar `"objective"` (una frase en tu idioma). Se guarda como el objetivo de la lección, se le pasa a la IA al escribir los conceptos y es lo que usa la explicación de la lección. Las lecciones ya generadas no cambian: edita su objetivo desde ⋯ → *Edit lesson* o bórralas y regenéralas.

### Idioma de la interfaz
En **Settings → Appearance → Interface language** eliges **English** o **Español**. Por defecto sigue el idioma del dispositivo y se guarda solo en ese dispositivo. Cambia los menús, botones, avisos y mensajes de la app; **no traduce tu contenido** (lecciones, conceptos, ejercicios, explicaciones generadas por la IA) y los textos técnicos poco frecuentes (errores de sincronización o de validación de archivos) pueden seguir en su idioma original. Los textos están en un diccionario `I18N_PAIRS` al inicio del script; para traducir algo que falte, se añade ahí una pareja `["inglés", "español"]` (`{}` equivale a cualquier texto y `{n}` a un número).

### Cuadro de escritura único y explicaciones en bloque

- Todos los ejercicios de escribir (completar el hueco escribiendo, traducir, dictado, corregir, escritura libre) usan el mismo cuadro de texto. En los guiados, Enter envía y Shift+Enter hace salto de línea; en la escritura libre, Enter hace salto de línea.
- En el detalle de una lección, **Generar todas las explicaciones (N)** genera la explicación de la lección y la de cada concepto que aún no la tenga, una tras otra. Si falla (por ejemplo, límite de uso), se detiene y al pulsar de nuevo continúa donde quedó. Quedan guardadas y se leen sin internet.

### Taller (escritura y conversaciones)

Pestaña **Workshop** en la barra inferior, entre Library y Settings (ruta `#/write`). Eliges un tema, escribes de 100 a 250 palabras y la corrección llega al final.

- **Temas:** lista fija en inglés por nivel (A2, B1, B2, C1; personal, historia, formal) con «Give me 3 more». Puedes añadir los tuyos y pedir ideas a la IA (se guardan como tus temas, marcados «AI»). En otros idiomas solo hay temas propios e ideas de la IA.
- **Corrección (una llamada a Gemini):** resumen, hasta 3 prioridades, y por frase: tu texto con los fallos marcados, arreglo mínimo y versión natural. Cada fallo trae categoría, explicación en tu idioma y regla. Un fallo cuyo fragmento no está en tu frase se descarta.
- **«My version is also valid»** descarta un fallo y deja de contarlo.
- **«Save as concept»** (por corrección) crea un concepto en My Concepts con tu frase errónea como error común.
- **My texts / My patterns:** historial y recuento de fallos por categoría.
- **Privacidad:** los textos y borradores se guardan solo en este dispositivo (clave `writing`, fuera de backups y de Drive). Al pedir corrección, el texto se envía a Google (Gemini).

**Conversaciones con misiones** (pestaña *Talk* del taller):

- Una misión es un personaje, una situación y **2 objetivos**. Hablas hasta 8 turnos; la IA responde en personaje, sin corregir ni enseñar. Termina al cumplir los dos objetivos, al llegar al límite o cuando pulsas «End and get feedback».
- **Origen:** lista fija en inglés por nivel (A2 a C1, con «Give me 3 more»), misiones que genera la IA, y **desde un módulo**: la IA crea una misión donde puedes usar expresiones de ese módulo y al final te dice cuáles usaste.
- **Entrada:** texto o voz por turno. La voz se graba (máx. 15 s), se transcribe con Gemini y el texto queda en la caja para que lo edites antes de enviar. El audio va a Google, igual que en los ejercicios de habla.
- La IA lee su respuesta en voz alta si «Play audio automatically» está activo; el botón del altavoz la repite.
- **Feedback al final** (una llamada): resumen, si cumpliste cada objetivo, prioridades y tus frases corregidas, con el mismo «My version is also valid» y «Save as concept». Las conversaciones aparecen en My texts y cuentan en My patterns.
- Una conversación sin terminar se retoma desde Talk. Se guarda solo en este dispositivo.

### Calidad y seguridad de las lecciones
- **Vista previa al importar:** antes de instalar un JSON ves cuántos conceptos son nuevos y cuáles **reemplazarían** los tuyos (con qué cambia: expresión, significado, traducción, ejemplos). Por defecto se instala **como copia** (ids nuevos, lo tuyo intacto). Máximo 400 conceptos por lección y 3 MB por archivo.
- **Revisión automática (sin IA, sin internet):** avisa de HTML/enlaces/caracteres ocultos, textos enormes, significados vacíos o repetidos, ejemplos que no usan la expresión, sistema de escritura que no corresponde al idioma, duplicados, «mistakes» con wrong = correct. Disponible en la vista previa y en cada lección con «🔍 Check quality».
- **Revisión con IA (opcional):** en «🔍 Check quality» → «✨ Review with AI» (una llamada, hasta 20 conceptos) señala significados/traducciones dudosos y frases poco naturales, con botón para editar. Es una segunda opinión: Gemini también puede equivocarse.
- **Origen:** las lecciones muestran la etiqueta «✨ AI» o «Imported» (el archivo no puede darse a sí mismo otro origen). Nada de esto puede comprobar que el contenido sea *verdadero*: si un archivo es de alguien en quien no confías, échale un vistazo.

En Home, el botón **Modules** (junto al filtro) abre un menú: *Collapse all*, *Expand all* y *Manage modules…*. Cada módulo tiene un encabezado con línea de acento y una flecha para contraerlo (el estado se recuerda); contraído muestra «N lessons • k of N done».

### Módulos por idioma e importación múltiple
- Cada idioma tiene **sus propios módulos** (con su «General» propio). Una lección solo puede estar en módulos de su idioma; al mover módulos con ↑↓ se saltan los de otros idiomas. Lo que ya tenías se reparte solo por idioma.
- **Importar varias cosas a la vez:** en *Import Lesson (JSON)* puedes elegir **varios archivos** (hasta 20), y cada archivo puede ser: una lección `{lesson, concepts}`, una lista de lecciones `[...]`, un módulo `{"module":"Nombre","lessons":[...]}`, **varios módulos** `{"modules":[{"name":"A","lessons":[...]},{"name":"B","lessons":[...]}]}` o el export plano `{lessons, concepts}`. Se muestra una sola vista previa con todas las lecciones (máx. 60) y se instalan juntas, cada una en su módulo (se crean si no existen).
- **Exportar módulos:** en la pantalla *Modules*, ⬇ en cada módulo o «Export all». El archivo tiene el formato de arriba, así que se puede volver a importar o compartir.
- **En la vista previa de importación** cada lección tiene su selector de **módulo** (el del archivo, uno existente de ese idioma, «General» o «＋ New module…» para escribir un nombre nuevo) y una **✕** para quitarla de la importación si te equivocaste de archivo; solo se instalan las que quedan.
- **Lecciones creadas con IA:** en la vista previa (antes de «Add lesson») también eliges el módulo (General, uno existente de ese idioma o uno nuevo).



## Idiomas independientes
Cada idioma se trabaja por separado: los repasos (diario, rápido, débiles, errores, escucha, producción), la práctica libre y los contadores de Home solo usan conceptos del **idioma activo** (el que eliges en Home). La voz también es por idioma: Settings → Voice → eliges el idioma a configurar y guardas voz, velocidad y tono para él; solo se usan voces de ese idioma.

## Detalles de los ejercicios
- **Responder una pregunta** (`answer_question`): se evalúa que la respuesta sea coherente, natural y gramatical; ya no se exige usar la expresión del concepto.
- **Cuadros de texto largos** (traducir, dictado, «escribe la frase», corregir): son áreas que crecen con el texto. Enter envía; Shift+Enter no hace nada.
- **Ordenar con audio:** la frase completa tiene prioridad; tocar una palabra mientras suena la frase no la corta.
- Las definiciones se muestran en su propia línea, debajo de la instrucción.

## «Mi respuesta también es válida» en escribir la palabra

En «traducción → escribe la palabra», si una respuesta distinta es válida (p. ej. *hello* para «hola» cuando el concepto es *hi*), el botón «Mi respuesta también es válida» la guarda en el concepto y cuenta como correcta desde entonces. Funciona igual que en los otros ejercicios escritos, y «¿Por qué me equivoqué?» sugiere cuándo puede serlo.

## Gramática (`grammar_pattern`)
Los conceptos de tipo `grammar_pattern` no se trabajan como el vocabulario. No hay que marcar nada: la app mira qué campos tiene el concepto.
- **Ejercicios que reciben:** elegir la frase correcta y corregir el error (necesitan `commonMistakes`), decirlo de otra forma con el patrón (`rewrites`: la `original` debe ser una oración correcta sin el patrón, nunca un error; si coincide con un error de `commonMistakes` se ignora), responder usando el patrón (`questions`) y escribir una frase propia (siempre posible). Unir pares solo si el concepto es un elemento simple (hasta 3 palabras, sin fórmulas con `+`), como un pronombre, y tiene `translation`. No reciben definiciones, dictado de la palabra, huecos del propio patrón ni unir definiciones.
- **Cantidad:** de 4 a 5 ejercicios por concepto según el nivel (la escalera de gramática de arriba), del más fácil al más difícil; sube o baja con «exercises per concept». En repasos sube con el intervalo: completar el hueco o corregir → traducir → reescribir/responder → frase propia. Corregir el error nunca es el primer ejercicio.
- **Lecciones con gramática:** son las que contienen algún `grammar_pattern`; no hay campo ni casilla. Al crear una lección con IA, el tema decide: si trata de gramática, la IA incluye 1–3 patrones al principio y los ejemplos de todos los demás conceptos tienen que usar esos patrones (en algunos, el hueco es la parte gramatical). Si el tema es solo vocabulario, no incluye gramática. Un patrón generado debe traer al menos un error común y una pregunta o reescritura; si no, se reintenta.
- **Campos en el JSON.** Un `grammar_pattern` usa una forma reducida; todo lo demás sobra:
```json
{
  "id": "g_present_perfect", "type": "grammar_pattern", "level": "B1",
  "expression": "have / has + past participle",
  "meaning": "Used for finished actions that matter now. Contrast: past simple for a finished time.",
  "meaningNative": "Se usa para acciones terminadas que importan ahora…",
  "translation": "",
  "examples": [ { "text": "She has already eaten.", "translation": "Ella ya comió." } ],
  "commonMistakes": [ { "wrong": "I have saw it.", "correct": "I have seen it." } ],
  "questions": [ { "question": "What have you done today?", "sample": "I have worked a lot." } ],
  "rewrites": [ { "original": "I lost my keys and can't find them.", "sample": "I have lost my keys." } ],
  "tags": ["tenses"]
}
```
  En los ejemplos del patrón solo hacen falta `text` y `translation` (si pones `blank` y `answers`, se validan como siempre pero no se usan). No hacen falta `hint`, `distractors`, `patterns`, `synonyms`, `antonyms`, `related`, `ruby`. `translation` del concepto solo si es un elemento simple (pronombre, artículo) que quieras unir. Las listas son opcionales, pero cada una habilita un ejercicio: sin `commonMistakes` no hay «elegir la correcta» ni «corregir el error»; sin `questions` no hay «responder»; sin `rewrites` no hay «reescribir». El editor de conceptos también acepta ejemplos sin hueco cuando el tipo es `grammar_pattern`.

## Lecciones grandes con IA
El selector de conceptos llega a 30. Hasta 10 conceptos es una sola llamada a Gemini. Con más, la lección se escribe en partes de unos 8: la primera fija el título, los objetivos y los patrones de gramática; cada parte siguiente recibe la lista de lo ya escrito (para no repetir) y los patrones (para que sus ejemplos los usen). Si una parte posterior falla tras reintentar, se conserva lo ya generado y la vista previa avisa de cuántos conceptos faltan. Cada parte tarda lo que una generación normal.

## Cursos (plan → lecciones)

*Emparejado de items:* si la IA acorta o alarga una expresión (p. ej. «used to» para «I used to…»), se toma el concepto más parecido que quede libre; solo falla si el item de verdad no se escribió.
Pantalla `#/course` (botón «Course» en Home). Un curso es un archivo JSON con unidades → lecciones → lista cerrada de conceptos (palabras, expresiones, phrasal verbs, idioms) y los patrones de gramática que introduce cada lección. Formato: `{ "name", "language", "units":[{ "id":"u01", "title", "level", "focus", "lessons":[{ "id":"u01l1", "title", "grammar":["I am / you are"], "concepts":[{ "expression", "type", "sense" }] }] }] }`.
- **Cargar:** el plano se guarda solo en este dispositivo (no se sincroniza). Lo que cuenta como «hecho» es que la lección exista en la biblioteca, así que el progreso sí viaja con Drive y sobrevive a volver a cargar el plano.
- **Generar:** «Generate next lesson», «Next 5», «All remaining» o el botón de cada lección. Es una cola de una lección por vez (3 s entre llamadas) que se puede detener y reanudar; si hay un error (límite de uso, red) se detiene y el botón sigue desde ahí. «Regenerate» reescribe una lección.
- **Cada lección se genera con una lista cerrada:** la IA escribe exactamente esos conceptos, en ese orden, con ejemplos que solo usan palabras de la lección y de las lecciones anteriores y solo las estructuras ya enseñadas. Los patrones de gramática salen como conceptos `grammar_pattern` y los ejemplos de la lección giran alrededor de ellos. Si la IA omite más del 20 % de los conceptos, se reintenta una vez y después se detiene con el aviso.
- **Orden:** cada unidad es un módulo («01 · Hello, I am…») y las lecciones se ordenan según el plano aunque las generes en otro orden. Los IDs son estables (`crs_…`), así que regenerar no duplica nada.
- **Lecciones incompletas:** en la pantalla Course, una lección escrita a la que le faltan conceptos del plano muestra «Missing n: …» en rojo y un botón **Complete** que pide a la IA solo los que faltan y los añade sin tocar el resto. Arriba hay «Complete n incomplete lessons» para hacerlo con todas. (Si borras a mano un concepto de una lección del curso, también aparecerá como faltante.)
