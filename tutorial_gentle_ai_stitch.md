---
title: "Creé una LANDING con IA en VIVO: Google Stitch + Gentle AI Stack"
author: Gentleman Programming
url: https://www.youtube.com/watch?v=wm9OlVMQnbs
date_saved: 2026-04-01
tags:
  - development
  - ai
  - astro
  - tutorial
  - automation
---

# Resumen de la Sesión
En este video, Alan (Gentleman Programming) demuestra la potencia de su **Gentle AI Stack** para construir, validar y desplegar una landing page profesional desde cero. Utiliza una metodología de agentes y subagentes bajo el proceso **SDD (Software Design Description)** para minimizar errores y optimizar el contexto de la IA.

## Puntos Clave
* **Diseño basado en Identidad:** Uso de Claude para definir un estilo visual propio (Dark mode, magenta, tipografía limpia) y Google Stitch para generar el prototipo inicial.
* **Stack Tecnológico:** Construcción sobre **Astro 5** buscando el máximo rendimiento (Lighthouse > 98) y un enfoque de "Zero Islands" (mínimo JS).
* **Metodología SDD:** Implementación por fases (Exploración, Propuesta, Especificación, Diseño, Implementación, Verificación y Archivado).
* **Agentes en Background:** Los subagentes realizan el trabajo pesado de codificación, manteniendo el hilo del chat principal limpio y con bajo consumo de tokens.
* **Despliegue Real:** Configuración de un VPS en HostGator mediante SSH asistido por IA para subir los archivos finales de producción.

---

# Transcripción Completa

**[00:00:00]** "Abuela, salió video de Gentleman." Buenas gente, ¿cuánta más? Hello, hello, hello. Bienvenidos a otro videíño de Gentleman Programming.

**[00:00:08]** En el día de hoy vamos a estar viendo una cosa impresionante. Escúchame una cosa, mira, yo dije: "¿Qué puedo hacer de contenido?" Y la verdad que tengo ganas de hacer algo que es para mí.

**[00:00:19]** Como ustedes ya saben, yo tengo todo mi stack súper impresionante de IA que es el **Gentle AI**, bien. Que, de paso se los digo, muchas gracias a todos por el apoyo, por todo. Pero nos está faltando algo: una landing, bien, para poder justamente mostrarlo, que la gente lo pueda descubrir rápido.

**[00:00:29]** Entonces, ¿sabes lo que vamos a hacer? Vamos a utilizar un set de herramientas. Primero de todo, vamos a utilizar lo que se llama **Google Stitch**, bien. Es una cosa de locos, ya lo van a ver. Con esto vamos a crear nuestra landing y también, obviamente, vamos a estar utilizando —ojo con esto— una VPS para poder montarlo, ¿sí?

**[00:00:54]** Y aparte de eso, también vamos a hacerlo con mi stack de IA. Entonces vamos a comenzar el juego. Claro que sí. Yo ya tengo algo más o menos creado, se los voy a mostrar. Pero primero, ¿cómo puedo yo identificar qué landing es para mí? Bueno, yo tengo una ventaja dentro del mundillo de todo lo de contenido: yo utilizo ya herramientas de IA.

**[00:01:14]** Y hay una que me conoce muy bien y te la voy a mostrar. La herramienta... cochino, mira, yo utilizo mucho lo que es **Claude**, bien. Amo Claude. Pero tiene una ventaja este Claude que ustedes están viendo: es el que yo uso personalmente. Entonces directamente yo le dije: "¿Cuál es mi estilo para una web? ¿Qué crees tú?".

**[00:01:33]** Y directamente con esto, mira, ya me lo puedo imaginar bastante bien: "Por tu marca ya habla sola, Alan. Tu estilo para una web es básicamente lo que ya venías construyendo con GM Programming: es dark, limpio y con personalidad".

**[00:01:44]** Entonces ahí empieza: "Con la base oscura, utiliza el magenta, obviamente tiene una tipografía bold serif bien limpia, etcétera, etcétera".

**[00:01:55]** Entonces le dije directamente: "Dame una prompt". Bien detallado. ¿Cuál es el problema? Me lo empezó a hacer, me lo hizo lindo la verdad, pero no para lo que yo quería. Porque se iba demasiado. Me dijo de todo, bien, de todo. Si yo entro acá, por ejemplo, a lo que es la prompt, van a ver que me da hasta las tecnologías, cómo va a ser el copy de todo esto, la estética... todo eso está fantástico.

**[00:02:11]** Pero se fue, porque empezó a hablarme ya de cosas de contacto, mi stack personal, charlas y conferencias... o sea, se está pasando. Me conoce demasiado bien esto.

**[00:02:24]** Entonces, ¿qué pasó después? Le dije: "No, no, no, hermano. Quiero que me lo digas para **Gentle AI Stack**". ¿Sabes cuál te digo? Me dice: "Sí, obvio, es tal cosa". ¿Por qué? Porque tiene memoria Claude, bien.

**[00:02:38]** Entonces, ya sabiendo de qué es lo que yo estoy hablando, le dije: "Mira, quiero hacer una página, ¿no?, quiero hacer una landing con aparte una parte de documentaciones. Tiene que quedar claro qué cosa para lo que es el visitante". Todo directamente para mí.

**[00:02:51]** ¿Qué pasó? Me empezó a hacer la web. Digo: "No, no, no, equivocado. Yo quiero una prompt". Ahí sí que la tenemos. Me hizo una prompt, bien, acá la tenemos. Vamos a averiguarla y la vamos a ver un poco más distinto.

**[00:03:06]** Me dijo las tecnologías —no le vamos a dar mucha pelota a esto— pero lo que sí me importa es el tono del copy, bien. Me dijo también la estética de referencia, la filosofía de la UX. Lo que NO: "Nada de parallax, nada de fondos grises claros, nada de tipografía serif, nada de cosas raras". Principio de diseño: espacio muy generoso entre las secciones, divisores sutiles. Me dio ya un diseño lindo, sexy.

**[00:03:31]** Me dio también qué cosas vamos a tener dentro de la documentación misma. En resumen: un poco de todo porque ya me conoce, ¿sí? Ya tiene un diseño inicial muy "yo", que me encanta.

**[00:03:44]** ¿En qué terminó todo? Pum. En que fuimos directamente a **Google Stitch**. Le dijimos: "Mira, hermosura, yo tengo esta prompt". Sí. Y con esta prompt me hizo, primero de todo, un design system con todos mis colores y demás, y luego me hizo una landing buenísima.

**[00:04:00]** En resumen, acá lo vemos, todo lo que me fue resultando y demás. Pero vamos a hacer una cosita más. ¡Claro que sí! Le saqué una foto. ¿Y saben cómo se saca una foto en Stitch? Muy fácil. Venís a lo que vos quieras ver, porque la verdad que miren, podemos verlo así: se ve bastante bien, sí. Se ve muy lindo. Está bastante, bastante bien, no te voy a mentir.

**[00:04:26]** Usas patterns... todo fantástico, me encanta. Pero faltan cosas. ¿Por qué? Porque yo no lo digo, lo dice la IA. Vine acá, lo copié como un PNG directamente, sí, ahí lo tenemos, pum, copias PNG. Me fui directamente a Claude otra vez y le digo: "¿Qué te parece?".

**[00:04:40]** Entonces se lo pasé: "¿Qué te parece?". Y directamente dije: "La verdad está muy bien, pero le faltan cosas. Bien, lo que ajustaría es la sección de problem con dos...". Empezó a decirme cosas para arreglar.

**[00:04:53]** Y entonces con esto fui de vuelta, gente, y ahora sí que sí tenemos la versión final. Una cosa buena que tiene Google Stitch es que, aparte de generarte lo que es la web, te genera también un prototipo para poder revisarlo. Vamos a darle, así lo podemos ver. Y ahí lo tenemos: nos ha hecho el primer prototype con todo, ¿sí? Así es como se vería nuestra web ahora.

**[00:05:20]** Está bastante bien la verdad, ¿eh? Está bastante lindo, con todas sus cositas, sencillito. Me gusta, quiero que sea así, sencillo. Para una primera aproximación se ve increíblemente bien. ¡Miren todo, ¿eh?! Está espectacular.

**[00:05:37]** Entonces, ¿qué vamos a hacer ahora? Atentis. Vamos a hacer varias cosas. Primero, podemos editarlo obviamente; me gusta así como está, me encanta, no quiero tocar nada, estoy contento. Pero vamos a volver a la partecita de atrás y algo que podríamos hacer es seleccionar la versión buena.

**[00:06:00]** Digamos acá lo tenemos, este es el "final polish" que ya tiene todo. Vamos a hacer una cosa: clic derecho de vuelta, lo podemos copiar como código directamente o como un PNG. Probamos las dos cosas, ¿les parece? Vamos a hacerlo.

**[00:06:15]** Ya lo tenemos. Acá estamos en **Cloud Code**. Dentro de Cloud Code estoy dentro de una carpeta llamada "Gentle AI Landing" y directamente vamos a ver esto cómo funciona. "Hola, te comento: quiero crear una landing. Vamos a hacerla súper eficiente, gustosa y linda. Obviamente vamos a utilizar **Astro**".

**[00:06:43]** Entonces vamos a pasar la imagen para el diseño y voy a copiar la prompt que usamos para el diseño. Y ahora vamos a hacer unas palabritas mágicas. Utilicemos **SDD**. Quiero que lo haga con todo mi proceso de SDD. Todo esto es gratis para ustedes.

**[00:07:12]** Le damos un buen enter y vamos a ver qué pasa. Bien, buenísimo, loco. Me encanta tu nivel de detalle del prompt. Esto va a quedar espectacular. "Haz la acción correcta". Pum, pum, pum. Y empieza con SDD. Va a empezar todo el proceso directamente en **Engram**. Se va a fijar que esté todo y empieza. Ya está: proyecto nuevo, ¿sí?, contexto previo. "Arranco flujo de SDD con la fase de exploración".

**[00:07:31]** ¿Por qué dice esto? Porque buscó en su cerebro (Engram) todo lo que tiene que ver con esta landing y no existe. Es la primera vez que lo vamos a hacer. Paso número uno: va a utilizar la primera parte del SDD, que es directamente explorar el stack. Ver qué es lo que se puede hacer con lo que tenemos. Como está vacío, empezamos de cero.

**[00:07:54]** Entonces ahí lo tenemos. Tenemos el stack tecnológico que es **Astro 5**, **Codegen 4** con integraciones. Estrategia de componentes que es estático puro versus **Islands approach**. Estructuras de archivos, deploy target.

**[00:08:07]** Te aviso cuando termine la exploración y pasamos directamente a la propuesta. ¿Por qué? Porque yo tengo puesto que siempre trate de hacer subagentes. Nunca el orquestador va a trabajar sobre el código. Quiero que sea prácticamente el que mantenga mi conversación y los subagentes hagan todo, bien. Además de eso, es asíncrono, por lo cual todo lo que está ejecutándose es por detrás.

**[00:08:28]** Vamos a esperar que termine y os cuento qué onda. ¿Y qué me permite esto? Rápidamente poder seguir hablando con la IA si yo quisiera. Si yo quiero ver qué es lo que está haciendo la gente, hacemos Control + O y ahí lo tenemos, ¿sí? Tenemos toda la información de todo lo que se va trabajando.

**[00:08:56]** Exploración completa. Stack recomendado con todo el framework: CSS, fonts, todo. Lo más importante: cero Islands necesario, todo es estático. No tenemos que utilizar JS mezclado nada, se puede usar de una.

**[00:09:16]** Entonces, preguntas que me va a hacer (esto es importante). Mi agente va a hacer las cosas siempre basándose en un contexto. Entonces: "¿Qué queréis hacer? ¿Single page o multi-page?". Vamos a hacer: 1. Single page. 2. Subscriber count: "¿Qué podríamos hacer? ¿En vivo vía API?". Vamos en vivo vía API. 3. Formulario de contacto: "Solo links directos". 4. "¿Tenés assets listos?". Nada, te los paso luego. "¿Dominio y Hosting?". Sí, pero eso lo hacemos luego.

**[00:10:05]** Pumba. Le damos un buen enter y con "de tuti", gente. Y ahora arranca la fase de propuesta. En la propuesta va a identificar qué es lo que hay que hacer, bien, literalmente. Ahí lo tenemos, pumba. Le damos un buen enter y ahí lo tenemos.

**[00:10:30]** ¿Qué es lo que hace esto? Va a leer el tema de la skill para la propuesta, ahí lo tenemos. Le da información sobre el contexto, va también descubrir información dentro de Engram y le va a dar con todo. Acá está el progreso. Empieza a buscar en Engram. Por eso ha buscado esa observación. Con Control + O tenemos literalmente todo, todo, todo.

**[00:11:14]** Ya está lanzada la propuesta en el background y cuando termine vamos a ver qué pasó. Listo, tenemos la propuesta. Entonces ya empieza la "Gentleman Landing" a tener un poquitito más de sentido. Nos dice el approach, cuánto JS vamos a tener y el riesgo: bajo-medio.

**[00:11:33]** Seis fases de implementación: empezamos con la fundación de todo para poder inicializar el proyecto. Componentes de UI, Hero, Philosophy... Secciones principales "above the fold". Después tenemos el Open Source con YouTube. Después tenemos las charlas, setup, contacto y demás.

**[00:11:47]** Ahora, con todo esto, empieza el tema de las especificaciones técnicas y el diseño técnico. Esto se hace en paralelo. En la parte de Spec va a crear las especificaciones que tiene que seguir el agente para poder realizar la implementación. Y el Design es prácticamente cómo se va a realizar la parte técnica de todo esto.

**[00:12:22]** La parte importante es que después va a implementar las tareas, ¿sí? Esas tareas se originan luego de hacer estos dos. Ahí lo tenemos. Específicaciones, diseño técnico. Eso termina en: "Listo, creemos las tareas para la IA". Luego el agente implementa dichas tareas, luego las valida y si va todo bien, archivo al proyecto.

**[00:12:51]** Ahí acaba de terminar el tema de las especificaciones y está esperando el diseño técnico. Como dato importante, vean todo lo que estamos haciendo y solo ocupamos un 4% de contexto. ¡Nada! ¿Por qué? Porque todo corre en el background. Gracias a eso el orquestador queda limpio para siempre mantener el hilo de la conversación.

**[00:13:11]** Han terminado y ya vamos a ver cómo empieza la parte de tarea. Las especificaciones son ocho componentes de UI con cinco interfaces de TypeScript, nueve secciones con requisitos. Accesibilidad Lighthouse con más de 98 y menos de 5 KB de JS. ¡Espectacular!

**[00:13:34]** Diseño: más de 30 archivos planificados. Tailwind v4 con CSS-first... cero Islands. Resumen un poquitito de todo, bien. Entonces, tres detalles: 1. Dominio: "¿Qué URL le vamos a poner?". Vamos con "Condetuti" por ahora. 2. Channel ID de YouTube. 3. Sponsor Section: "La sacamos".

**[00:14:21]** Ahí ha terminado todo el tema de las tareas. También ha hecho la fundación, lo que compone las secciones, el polish... listo. ¡Éxitos! Y empezamos con la implementación. Seguimos con 4%, ¿eh? Y ahí tenemos nuestra agente corriendo por detrás. Dato importante: si no queréis hacer el famoso Control + B, también podéis hacer `/btw` (By the way) para hablar con la IA mientras trabaja.

**[00:15:11]** Está ejecutando justamente la parte "SDD Apply". Es un subagente porque yo lo programé así. Entonces acá tenemos de vuelta todas las bases del proyecto: dónde tiene que buscar información en Engram, decisiones que se hayan tomado como lo del domain, el YouTube channel y demás. Así que va muy, muy bien esto.

**[00:15:47]** Ahí está creando la parte de configuraciones. Está escribiendo el `.env.example`, está haciendo cositas. Acá tendríamos que poner nuestra API Key de YouTube. Ya está escribiendo todo, mira. Dice "el Favicon", está haciendo magia real.

**[00:16:01]** Mientras esto está trabajando, ¿qué les parece si vemos dónde vamos a hostear todo esto? Todo esto lo vamos a estar hosteando en **HostGator**, bien. Te voy a dejar el link en la descripción para que tengas un descuentazo.

**[00:16:21]** ¿Qué nos permite todo esto? Primero, nos va a permitir tener un lugar en el cual podemos subir la información. De esta manera podemos asignar un dominio y podemos también ejecutar todo hermosamente desde el cloud.

**[00:16:42]** Puede ser que ya haya terminado, eh, porque acá está directamente actualizando Engram. Literalmente ha terminado. Cada vez que un subagente termina, actualiza la información para decir el nuevo estado y guarda todo lo que hizo. Se dio cuenta que con la versión 5 no es, es la 6 la última de T4. La ha metido con Bit directamente porque es el approach más moderno.

**[00:17:17]** Ha hecho CSS variables para fonts... mejor developer experience. Ya tenemos la fase dos y la fase tres: 17 archivos nuevos, toda la armada, ocho componentes atómicos, header con hamburger menu, scroll spy, siete secciones completas. Ahora va a hacer un "build check" para verificar que compila. Y en paralelo ya la fase cuatro: polish.

**[00:17:55]** Vamos a pulir para tener buen SEO, el tema de scroll animations y performance. Build exitoso, cero errores. ¡Fantástico! Ahora sí se lanza la fase número cuatro. Dato interesante: 1479 cambios y solo 5% de contexto. ¿Ves lo que te digo?

**[00:18:21]** ¡Listo! Las cuatro fases están completas. La landing está armada. Ahí está guardando todo en Engram. Datos importantes: fixes del polish. Ha puesto el lenguaje en español, Twitter metatags corregidos, el original side name agregado, scroll reveals con stagger en cards, Hero con CSS entrance animation, accesibilidad también metida.

**[00:19:16]** Vamos a ver qué onda, ¿les parece? Pero antes que eso: "Sigamos con las otras fases de SDD". Vamos a que termine todo el proceso. Y ahora sí va a lanzar el **Verify** para validar que toda la implementación cumpla con las especificaciones. Si va todo bien, ya archiva todo y dice: "Terminamos".

**[00:19:40]** Está revisando cada requisito del Spec y Design contra la implementación real. Chequea datos, componentes, secciones, design system, SEO, accesibilidad y build. Terminó la verificación. Build limpio, todo funcional. Issue críticos: faltan assets (esperado), pero tenemos warnings: section titles sin ID, CSS un poco mayor al Spec, border diferente y algunas mejoras de accesibilidad.

**[00:20:32]** Entonces: "Vamos a arreglarlo". Listo, ya arreglado todos los warnings, ya están todos los fixes. Se viene ya el "SDD Finish". Crea un summary con todo lo que se hizo: propuesta versus lo que se entregó, decisiones tomadas, etcétera. Esto se va a guardar directamente en Engram para que la IA lo encuentre siempre.

**[00:21:07]** Lo vamos ya a probar. Lo vamos a meter otra vez en HostGator. El VPS de HostGator tiene root access y discos NVMe (vuelan). Muy poca latencia, espectacular. Ahí se está guardando todo. Ya me dice: "Che, probalo acá, locura, vos sabés lo que hacés".

**[00:21:54]** Hago un `npm run dev`, lo tenemos, está corriendo. ¡Y tengo miedo! Vamos con el LocalHost. Pa... y ahí lo tenemos. ¡Miren! Tenemos efectos, podemos scrollear... ahí está la parte de la filosofía, todo con su efectito glow. Muy bien, eh. "El código solo consecuencia de tener bien los conceptos". Me encanta.

**[00:22:38]** Vamos a Engram... espectacular, gente. Esto está bueno, está buenísimo, ¿eh? Le falta arreglar algunos links de GGA y AI Stack. Vamos a decirle que los cambie en cuestión de segundos. Mientras eso se arregla, vemos la aplicación porque está divina.

**[00:23:26]** Ya tenemos Gentle AI. ¡Espectacular! Qué bien gana esto. YouTube, Gentleman Programming, charlas y conferencias... fui a Cmotion, bueno, voy a ir a Cmotion. No está tan mal, ¿eh? Hay que arreglar unas cositas. El setup es exactamente mi máquina. Esto lo sacó de hablar. Apartado de audio, mis auris... espectacular. Mis herramientas, fantástico.

**[00:24:09]** Está bastante bien la verdad. Si toco me scrollea. O sea, esto es increíble para una primera versión. Hay unos links que tenemos que arreglar todavía, el tema de YouTube, meterle una API Key, pero bueno... bastante muy, muy bien. ¿Lo desplegamos?

**[00:24:35]** He arreglado el tema de los links. Ya tenemos ahora sí los videítos que van, espectacular. Le pasé: "Che, arréglame esto". Y vean qué rápido que se hizo todo. ¿Qué me faltaría arreglar? Una linda fotito sexy aquí. Ahí la tenemos espectacular.

**[00:25:08]** Vamos ahora sí a hostearlo. "Vamos a hostearlo en HostGator. Te digo el SSH que uso". Se lo acabo de pasar. Me dijo: "Mira, tírate este root que es... vamos a darle la contraseña". No pasa nada porque es una contraseña que la podés cambiar en cualquier momento. "Mis subs no más uno y coma". Buen enter y que vaya con "de tuti".

**[00:26:03]** Ahí lo tenemos: descubrió que es Apache Document Root, así que ya puede directamente subir los archivos de Astro. ¡Y vamos a deployarlo! Todo bien deployado. Ya tenemos acá la buena de la API, está en vivo. ¡Y ahí tenemos Gentleman Programming en la web, gente hermosa de mi corazón!

**[00:26:30]** A que fue fácil, ¿ves lo que es esto? Yo quería mostrar cómo utilizo Gentle AI, cómo podemos hacer cosas espectaculares de una manera muy rápida pensando, utilizando herramientas y viendo las formas correctas de hacer las cosas.

**[00:27:00]** Me da una base espectacular para comenzar y sobre todo que podemos esto hostearlo con HostGator. Les dejo el link en la descripción, es una cosa de locos.

**[00:27:11]** Así que gente, muchas gracias por todo. Decile esto hasta tu abuela. Suscribite, dale un buen like, dejame un comentario y nos vemos en el siguiente videíño. Nos vemos. ¡Oh!
