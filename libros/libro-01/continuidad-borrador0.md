# Continuidad — Borrador 0, Libro 1 (nuevo)

Pase del 2026-12-23. Lectura completa y en orden de los 32 capítulos y el epílogo, contra `concepto-saga.md` (§3–7), la biblia, la arquitectura y las tres notas de tanda. Sin commits: todo lo aplicado está en el árbol de trabajo y se ve con `git diff`.

**Resumen.** 73 correcciones de dato aplicadas en 25 capítulos, más 3 palabras en `02-arquitectura.md`. 12 problemas quedan sin tocar (sección 2). No hay restos de «Pairy» ni otro Hapu. No aparece vocabulario budista prohibido ni la palabra «semana». Ningún prohibido se nombra antes del cap. 31.

**Una corrección pide ratificación del editor-jefe: el reloj entre la Parte II y la III** (sección 1, bloque A). Es la única que cambia un título de capítulo.

---

## 1. Correcciones aplicadas

### A. El reloj Parte II → Parte III (27 correcciones)

El manuscrito llevaba dos relojes. Uno decía «dos años» desde la muerte de Kelia (título del 21, estribillo de 21 a 27, Hori 15, Ay 63). El otro decía «cinco años» desde la recepción (quince veces en 22–29), «cuatro años» desde la princesa, Naya 22, el príncipe 9, y «diecisiete años» de reinado en boca de Ay. Con una crecida entre I y II, los dos no caben: 1 + 2 no da 5, ni Naya pasa de 19 a 22 en dos crecidas.

Gana el reloj de la biblia: Parte II en el año 13–14, Parte III en el 17, Naya 18 → 19 → 22 → 24. Eso son **tres crecidas** entre la muerte de Kelia y la del rey. Se cambió la familia «dos años» y las edades que dependían de ella. La familia «cinco años» queda como está (son unos cuatro años y medio).

| Cap. | Decía | Dice |
|---|---|---|
| 21 | título «Dos años» | «Tres años» |
| 21 | «con dos años de cocina» | «con tres años de cocina» |
| 21 | Hori «tenía quince años» | «dieciséis» |
| 21 | «después de dos años: la lista» | «después de tres años» |
| 21 | «Hacía dos años, ahí había un alto» | «Hacía tres años» |
| 22 | «Hacía dos años que nadie le mandaba» | «tres años» |
| 22 | «hacía dos años que las veía» | «tres años» |
| 22 | «mirando el techo, dos años» | «tres años» |
| 22 | «había buscado dos años» | «tres años» |
| 22 | Ay, «sesenta y tres años» | «sesenta y cuatro» |
| 23 | «Durante dos años le había puesto incienso» | «tres años» |
| 23 | «Como hacía dos años» | «tres años» |
| 23 | «llevaba dos años alzando el puño» | «tres años» |
| 24 | «Hace dos crecidas» (Kelia) | «Hace tres crecidas» |
| 24 | «él lleva dos años contando» | «tres años» |
| 24 | «lleva catorce cosechas esperando» | «diecisiete» (14 en el cap. 15, más tres) |
| 25 | «Había pasado dos años enseñando» | «tres años» |
| 26 | el grito «hacía cuatro años, por una princesa» | «hacía más de tres años» |
| 27 | «Dos años de renglones» | «Tres años» |
| 27 | «Se han ido yendo. Dos años.» | «Tres años.» |
| 27 | «en mi sala, hace dos años» | «hace tres años» |
| 27 | «Hace dos años te lo dije» | «Hace tres años» |
| 27 | «Dos años, una vez cada luna» | «Tres años» |
| 27 | «Tú vas a tener noventa y tres» | «noventa y cuatro» |
| 30 | «Y dos más por culpa tuya» | «Y tres más» |
| 31 | Hori «tenía diecisiete años» | «dieciocho» |
| 32 | Ay, «Sesenta y cinco años» | «Sesenta y seis» |

No se tocó «A la segunda crecida después de su padre, Naya dejó de contar los tiestos» (21): con tres crecidas pasadas, casa con «dejé de contarlos hace una crecida» (24).

Propagado a `02-arquitectura.md`: título del 21, «durante tres años» en el final, «desde hace tres años» en el 27.

**Si el editor-jefe prefiere el otro reloj**, se revierte este bloque y hay que cambiar en su lugar: «cinco años» (15 veces), «ocho inviernos», los «doce años» de Mahu, Naya 22, el príncipe 9 y 11, la muerte a los 24 y el encabezado «El año diecisiete». Rompe la biblia y la Regla E; no lo recomiendo.

### B. Cronología y cuentas (11)

| Cap. | Decía | Dice | Por qué |
|---|---|---|---|
| 4 | «Hacía ocho meses que Naya no cruzaba esa puerta» | «tres meses» | Kiya vio las cajas «cuando llegaron los bultos de Tebas» (24). Los bultos llegaron hace menos de cuatro meses (Tutmose, 5; Hapu «últimamente», 6). Con ocho meses, Kiya habría visto la bóveda antes de que existiera |
| 9 | «donde ocho meses atrás había estado» | «tres meses atrás» | Mismo dato |
| 23 | la cuerda cortada, «poco antes de la recepción» | «unos meses antes» | Casa con lo anterior |
| 18 | el poema, dicho «esa mañana» | «la víspera» | Mahu vuelve a la casa la noche siguiente a la muerte, no la misma |
| 18 | Ineni, «por primera vez en doce años» | «ocho años» | En 22 y 26, tres años y medio después, Ineni sigue llevando «doce años» |
| 19 | «Pasó el noveno y no se levanta» | «Pasó el noveno hace una luna y no se levanta» | Hori enfermó en el 12; entre ese día y este pasan unos 35 días |
| 20 | «Lo dije hace un año y lo sostengo» | «hace unas lunas» | La frase a Najt es del cierre del 11, unas diez semanas antes |
| 21 | «Antes del alba fue al templo pequeño» | «Diez días después, antes del alba, fue…» | Meryt dice «voy mañana al norte» y esa misma tarde «había ido hacía nueve días» |
| 23 | el tiesto del mozo, «diez días antes» | «una luna antes» | La caja de serrín se encarga después de hallarlo y cuesta veinte días de carpintero |
| 26 | «Miró a los trece que venían detrás» | «doce» | Ruru ya se fue a la aldea |
| 26 | «quedaban trece hombres con bastón» | «doce» | Lo mismo |

### C. Quién sabe qué y punto de vista (4)

| Cap. | Decía | Dice | Por qué |
|---|---|---|---|
| 17 | «del escriba de la tos» (cabeza de Naya) | «del escriba del tesoro» | La tos de Userhat solo la conoce Mahu, por Tutmose |
| 26 | «Fue rápido, como había dicho su amo que se ocupaba siempre.» | «Fue rápido.» | La frase de Ay es del 20, a solas con Naya. Mahu no la oyó |
| 31 | «con la cara de los nueve del sótano» | «de los que rezan en un sótano» | Naya nunca vio a los nueve; los vio Mahu |
| 18 | «Tiene nueve viejas y un panadero» | «Tiene nueve: unas viejas y un panadero» | Eran nueve en total, cinco mujeres y cuatro hombres (8) |

### D. Datos fijos y geografía (7)

| Cap. | Decía | Dice | Por qué |
|---|---|---|---|
| 4 | «La tomó del codo, como todas las mañanas» | sin «como todas las mañanas» | Naya se adelanta sola cada mañana (2, 3 y hoja de voz) |
| 7 | «entrar a la Casa detrás de su padre contando los pasos» | «entrar a la Casa contando los pasos» | Mismo dato |
| 27 | «Se había rapado la cabeza para el duelo» | «Tenía otra vez la pelusa gris en la cabeza, para el duelo» | En 14 y 20 el duelo es no raparse |
| 28 | «con la cabeza rapada, a la derecha de la cama» | «con la cabeza sin rapar» | Lo mismo |
| 30 | «a la derecha, rapado, sin faltar a una» | «con la pelusa del duelo» | Lo mismo |
| 28 | Kiya, «a un tiro de piedra de su casa» | «dentro de las mismas estelas» | Ella estaba al norte del palacio del norte; la casa de Ay está al sur |
| 31 | la nube en los ojos de Kelia, «durante dos años» | «tres años» | Dos años ciego en el año 12, y vivió uno más |

### E. Tratamiento (2)

| Cap. | Decía | Dice | Por qué |
|---|---|---|---|
| 4 | Kelia a Tutu: «Dame… y te la doy» | «Deme… y se la doy» | Kelia trata de usted a Mahu y a Ay; Tutu es su jefe |
| 22 | Mahu al rey: «la piedra de tu casa» | «de su casa» | Mahu trata de usted a Ay; al rey no puede tutearlo |

Regla que queda: Naya habla de usted a Mahu, Ipu, la reina, Kiya, Pawah, el del Disco y el Oculto. A Ay, de usted hasta el cap. 19 y de tú desde el cap. 20, a propósito. A Šauška, de tú en la lengua vieja.

### F. Anacronismos (22)

| Cap. | Decía | Dice | Por qué |
|---|---|---|---|
| 5 | «Con un hierro» | «Con una azuela» | Hierro. El rito se hace con azuela |
| 8 | «con un hierro, para que hablen» | «con una azuela» | Ídem |
| 8 | «y un hierro, y un orden» | «y una azuela» | Ídem |
| 4 | «escriben como gallinas» | «como patos» | No hay gallinas en el Egipto del siglo XIV a.C. |
| 6 | «con una gallina» | «con un pato» | Ídem |
| 6 | «La gallina después» | «El pato después» | Ídem |
| 14 | «como una gallina en un palo» | «como una paloma» | Ídem |
| 22 | «ladrones de gallinas» | «de patos» | Ídem |
| 23 | «como copia una gallina» | «un pato» | Ídem |
| 27 | «copiada por una gallina» | «por un pato» | Ídem |
| 22 | «hasta que cantó el primer gallo» | «el primer pájaro» | Ídem |
| 22 | «desde el gallo» | «desde el primer pájaro» | Ídem |
| 6 | «como si te debiera dinero» | «grano» | No hay moneda |
| 9 | «sonó como una campana» | «como un cuenco de bronce» | Campanas |
| 11 | «dónde pone la noria» | «el cigoñal» | La noria es muy posterior; el cigoñal sí es de la época |
| 25 | «del color de una ciruela» | «de un higo» | Fruta dudosa en la época |
| 26 | «varas de fresno» | «de acacia» | El fresno no se da en Egipto |
| 1 | «con todas sus letras» | «sus sílabas» | Naya piensa en signos y sílabas, no en letras |
| 3 | «no eran letras de Egipto» | «signos de Egipto» | Ídem |
| 4 | «No eran letras. Eran rayas de contar» | «No era escritura.» | Ídem |
| 31 | «Entero, con sus letras.» | «con sus signos.» | Ídem |
| 31 | «entrando en aquellas letras» | «aquellos renglones» | Ídem |

La «gallina» del epílogo se queda: es 1887.

---

## 2. Problemas no corregidos, por gravedad

Piden reescribir una escena o una decisión de canon.

**1. Mahu ve y oye al dios de la barda (22, 26, 30).** La regla es que solo Naya ve. Pero Mahu ve «un gavilán» en la barda del corral (22), oye que «algo sacudió las alas» (26), y Naya le confirma «Había» (30) y le dice a Ay que el alto está ahí «del tamaño de un gavilán» (27). O es un pájaro de verdad, y entonces es una coincidencia gratuita, o es el dios, y Mahu percibe lo invisible. Además, por las cuentas del propio texto el gavilán del 22 aparece unos dos días antes de que Meryt lleve el tiesto al norte (21).
*Propuesta:* decidir que los altos mudados pueden posarse en un animal vivo, decirlo una vez en boca del Oculto (19) y subirlo a la biblia. Si no se quiere esa regla, quitar el gavilán del 22 y dejar solo el aleteo del 26. En los dos casos, mover la cuenta de hoyos del 22 a después del viaje de Meryt.

**2. La compresión del final (31–32).** En una sola estación: Pawah escribe en el año 3 de la reina, «ya no había reina», el rey niño sale de la ciudad con dos coronas y Naya muere antes de la crecida. La nota de la Parte III ya lo marca. Choca con la Regla E si el investigador confirma que entre el año 3 de Neferneferuatón y la salida de la corte median años.
*Propuesta:* esperar el cotejo. Si no cabe, el 32 se abre uno o dos años después y Naya muere a los 25 o 26; habría que tocar la biblia.

**3. La estación de la recepción (1, 11).** El cap. 1 es de calor que mata y el 11 pone la crecida después, es decir, recepción en primavera o verano. La fecha documentada cae en invierno. El asirio insolado depende de ese calor.
*Propuesta:* al investigador, junto con EA 16. Si la fecha manda, la escena necesita otra causa para la caída o una línea sobre un día de calor fuera de tiempo.

**4. La caja de serrín no entra en ninguna cuenta (21, 23, 27, 28, 32).** Desde el 21 hay veintinueve cajas en la bóveda. Ay «apuntó» la nueva y la tablilla sigue con veintiocho renglones (23); Naya dice «veintiocho» (27); quedan «veintisiete» tras salir la del león (28) y veintisiete carros (32).
*Propuesta:* una frase en el 23 («mandó sacar la de serrín esa misma noche») o en el 28.

**5. El llavero del río (24, 28).** Ay cuenta «cuatro hombres y un intérprete» (28): son los tres del barro, Kelia y uno más, que solo puede ser el hombre de las llaves al que Kiya sobornó (24). Si lo mató Ay, sabía que alguien había bajado; pero en el 23 se cuenta que la reina quitó a Kiya de en medio por su cuenta y nunca piensa en el llavero.
*Propuesta:* una línea en el 23 en que Ay recuerda al llavero y que murió sin decir a quién le abrió. O dejar «tres hombres y un intérprete» en el 28 y que al llavero lo haya callado la reina.

**6. Hori enfermo y nadie pregunta (12–19).** Con la corrección del 19 las fechas cuadran, pero entre el tercer día de fiebre (12) y el tiesto (19) pasan cinco semanas en que Naya no piensa en él ni Meryt trae noticias.
*Propuesta:* una línea en el 14 o en el 17: pasó el noveno, sigue en la enramada.

**7. Naya conoce la teoría de Ay (17).** Descarta «el título del Oculto» como lectura de los signos. Esa teoría Ay se la dijo solo a Mahu (5), y las notas dicen que Naya no supo de esa conversación.
*Propuesta:* que Mahu se la mencione en el 4 o el 8, o quitar esas cuatro palabras del 17.

**8. «Me lo contó un hombre que pagó una vez» (31).** Es el recado de Mahu por su mujer (3, 13). Mahu nunca se lo cuenta a Naya en página.
*Propuesta:* media línea en la despedida del 30.

**9. El pelo de Ay (21, 23).** Si no raparse es señal de duelo, «la nuca gris» (21) y «la cabeza gris» (23) lo ponen de duelo antes de que muera el rey. En el 32 va «rapado».
*Propuesta:* «la nuca rapada» y «la cabeza» a secas, o decidir que Ay lleva pelo corto y quitar la pelusa como señal en 14 y 20.

**10. La reina sabe dónde está el rollo (24).** Dice que Ay guarda el rollo de Userhat «en su casa». El lector lo sabe por el 23; ella no tiene por dónde.
*Propuesta:* «y que alguien se llevó de su repisa».

**11. El niño de la raya de sol (32).** Con dos años «se arrastra» hasta donde da el sol. A esa edad camina.
*Propuesta:* «se va» o «camina».

**12. Montar a caballo (5, 19, 20).** Ay «dejó de montar tres meses», el mozo tiene piernas «de los que montan desde chicos», el príncipe va montado en un potro. En la época el caballo es de tiro; la monta existe pero es rara.
*Propuesta:* al investigador. Si cae, se cambia por el carro en las tres.

**Pendientes que no son del manuscrito.** La biblia no recoge casi nada de lo fijado en las tres notas (edades, la bóveda, los tiestos, el destino de cada alto, Pawah, el niño). Las notas de la Parte III conservan el calendario viejo de «dos crecidas». Conviene un volcado a `01-biblia/` antes del pase editorial. Falta también que el arquitecto decida las vidas intermedias de Ay.

---

## 3. Cronología limpia

### Antes del libro

| Cuándo | Qué |
|---|---|
| c. 2300 a.C. | Ur. Lugal-Ane toma la ciudad; ella le corrige la cuña; él la echa; ella escribe la pieza. Él muere a los 38, en un patio |
| Año 5 del rey | Fundación de Ajetatón. Mahu, jefe de los medyay desde entonces |
| Unos 13 años antes del libro | Llega la comitiva de Mitanni: Kiya, Kelia, Naya con cinco años. Ese año llega la Señora de Nínive |
| Año 9 | Nebamón llega del sur |
| Dos años antes | Kelia pierde la vista; Naya escribe por él. Ay lo nota y calla |
| Cuatro meses antes | Userhat encarga la madera a Tutmose. Llegan los cuarenta bultos; doce al horno, veintiocho a la bóveda |
| Tres meses antes | Kiya baja, corta la cuerda de la caja del león, se lo grita a la reina. La reina la esconde. El llavero aparece en el río. Ay halla la cuerda cortada |

### Parte I — año 12, seis días

| Día | Qué | Cap. |
|---|---|---|
| 1 | Recepción. El asirio cae. Hapu bajo la mesa. Naya corrige el signo; Mahu la ve. El asirio muere a medianoche | 1, 3 |
| 1–2, noche | La mano escribe sola en la azotea | 2 |
| 2 | Alba: carrera; Naya ve a los hambrientos y al del Disco; Mahu en su casa. Senbi en los carrizos. La Casa, Tutu, la línea de Sargón. Tarde: Maru-Atón, el tiesto de 40/12 | 2, 3, 4 |
| 3 | Tutmose, Meryra, Ay; Mahu da el nombre de Naya. Tarde: aviso de la cervecería. Anochecer: la aldea, Ipu, la Grande; se llevan a Hori con su tiesto | 5, 6 |
| 4 | Madrugada: la muerte de las nueve vigas; el poema hasta el hoyo. Mañana: casa de Ay, el príncipe, el escalón. Mahu ve el registro. Tarde: matan a Userhat. Noche: redada; 23 amuletos; Nebamón preso | 7, 8 |
| 5 | Alba: Userhat hallado; «debajo del sol». Pentu ve a Kelia. Noche: Maru-Atón, la tablilla de Kiya, los guardias | 8, 9 |
| 6 | Antes del alba: la reina deshace la tablilla. Mañana: la ventana, los collares; el del Disco le habla | 10 |

### Entre I y II — una crecida

Se abre la nave con testigos: veintiocho bultos de leña. Nebamón sigue preso. Naya da clase cada tres días y pide a Ay por Hori. Henut recoge sus informes.

### Parte II — paso del año 13 al 14, unos tres meses

Día 0 = la tarde en que Naya ve a Hori enfermo.

| Día | Qué | Cap. |
|---|---|---|
| unos −30 | Ay en la cuadra; «al padre, sí» | 11 |
| unos −25 | Atracan los barcos; el primer marinero muere. En veinte días la peste está en toda la ciudad | 12 |
| 0 | Hori, tercer día de fiebre. Noche: parto de Renut; la Grande tapa el redondel | 12 |
| 1 | Meketatón tiene fiebre desde anoche | 12 |
| 7 | Muere Meketatón | 13 |
| 10 | Décima mañana sin carro: el rey baja a pie. Orden doble. Redada en la aldea; Mahu guarda la Tueris | 13 |
| 13 | La Grande vuelve, a la jarra. Naya habla con el del Disco | 14 |
| 16 | Clase. Ay le ofrece bajar | 14 |
| unos 18 | La bóveda. Šauška dice el nombre. Naya cae con la peste | 15 |
| 18–29 | Once días de fiebre en casa de Ay. Día cuarto: dice «Lugal-Ane». Día sexto: Kelia le cuenta a Ay que sabe el poema. El príncipe en la pila: «Está tibia» | 15, 16 |
| 30 | Alba: Naya vuelve a casa. Mediodía: el poema entero. Tarde: Najt mata a Kelia; sello con la cuña puesta | 16, 17, 18 |
| 31 | Mahu ve el sello del abanico. Orden del visir. Noche: Naya le cuenta; Mahu suelta a Nebamón | 18 |
| 33 | Entierro de Kelia. Naya se queda en la aldea | 19 |
| unos 36 | Noche: el Oculto. Alba: primer tiesto, para Hori | 19 |
| unos 40 | Hori se sienta. Siete tiestos más. El mozo en la puerta de Naya | 19 |
| unos 41 | Ay saca a Hori del norte | 20 |
| unos 43 | Clase. Ay confiesa y ofrece. Hori en la finca | 20 |

### Entre II y III — tres crecidas

Los tiestos se copian solos. Cada luna, tasación en la bóveda: las cajas se vacían y Naya dice «habitada». A la segunda crecida deja de contar. La reina firma junto al rey desde la última cosecha.

### Parte III — año 17, antes de la crecida

T = el día de la tasación de la caja nueva.

| Día | Qué | Cap. |
|---|---|---|
| T−27 | Ay le quita un tiesto a un mozo; encarga la caja de serrín | 23 |
| T−11 | Mahu cuenta 1,412 hoyos | 22 |
| T−10 | Alba: Mahu le habla al rey. Va con Ipu por las barcas. Noche: «el de Lejos» | 22, 21 |
| T−9 | Meryt lleva el tiesto al norte | 21 |
| T | Alba: el del Disco ya no huele. Clase. Tasación: 28 renglones, una sola presencia. La caja nueva | 21 |
| T+3 | Ay y el serrín; la reina; el general. El rey no pudo subir al carro. «Tráiganme al niño». Atardecer: el rey cae del altar. Noche: la casa del norte, Kiya, las tres peticiones | 23, 24 |
| T+4 a T+8 | Agonía. El príncipe retenido en la casa del sur. T+8, noche: Najt se lleva a Hori | 25 |
| T+9 | Sexto amanecer: las luces dejan al del Disco. Mediodía: Naya en la nave. Noche: muere el rey. Corral abierto, 1,841 niños, veintinueve barcas. Mahu mata a Najt y deja el bastón. La bóveda; los guardias se llevan la caja del león | 25, 26, 27, 28 |
| T+10 | Alba: «Nos vemos». Muere el del Disco en la pila. Nace el niño en casa de Ipu | 28, 29 |
| T+19 | Kiya y la Señora, al norte. Mahu río arriba con la Tueris; los 23 amuletos, a Nebamón. Empieza a subir el río | 30 |

Los capítulos 21 y 22 no van en orden estricto: la cuenta de hoyos es anterior a la tasación. Las notas de la Parte III ponen el 24 «días después» del 23; el texto pide que sean el mismo día, o el príncipe sale dos veces del palacio.

### Después

| Cuándo | Qué | Cap. |
|---|---|---|
| Dos crecidas después, año 3 de la reina | Tebas. Naya enseña la forma; Hori raya. Pawah escribe en la tumba. El Oculto vuelve, viejo | 31 |
| Poco después, antes de la crecida | Ya no hay reina. Naya baja a Ajetatón, escribe el cuaderno con el barro del tapón de su padre y lo deja en el nicho de Mitanni. Pasa la corte: el rey niño, Ay, veintisiete carros. Vuelve a Tebas y muere a los 24. El río sube once días después | 32 |
| 1887 | Una mujer saca las tablillas. La costra se deshace | Epílogo |

### Dónde acaba cada cosa

| Objeto | Recorrido | Final |
|---|---|---|
| Sello de Hapu | trapo de Mahu (3) | sin cierre |
| Sellos de Senbi y Userhat | con Mahu | sin cierre |
| Tapón de Kelia, con la cuña puesta | estuche de Naya (19) | deshecho y vuelto página del cuaderno (32) |
| Tiesto de Senbi, 40/12 | con Mahu (4) | sin cierre |
| Rollo de Userhat | repisa vacía (8) | cofre de Ay (23, 28) |
| 23 amuletos | bolsa de Mahu (8–26) | a Nebamón (30); al pie de la pared de Pawah (31) |
| Tueris de barro | nicho de Ipu; bolsa de Mahu desde el 13 | se va con Mahu (30) |
| Terrón del carnero | sótano (8, 19) | Tebas, en la cervecería (31); al patio barrido (32) |
| Tiesto «Ho-ri» y tiesto «Oculto. Mira. Hori.» | puño de Hori | con Hori |
| Tablilla de Kiya | bajo la losa (9) | deshecha por la reina (10) |
| Caja del león | bóveda, cuerda cortada | con Kiya, al norte (28, 30) |
| Las otras 27 cajas | bóveda | con Ay, en carros (32) |
| Bastón de Mahu | clavo (18) | clavado en la arena (26, 30) |
| Tiesto «La luz sobre el agua. Gracias. Naya.» | — | fondo de la pila del templo pequeño (29, 32) |
| Ejercicio de Sargón | estuche | nicho de Mitanni; llega a 1887 |
