---
update_product: atlas
lang: es
version: "Atlas 1.3"
date: 2026-11-26
permalink: /es/atlas/updates/1-3/
title: "Atlas 1.3: ¿Podemos Soldar Esta Obra? Comprobación de Proyecto, Dibujos de Uniones y Más | Elenchon Atlas"
heading: "Atlas 1.3: ¿podemos soldar esta obra?"
description: "Atlas 1.3 trae la Comprobación de proyecto: enumere las uniones que necesita una obra y vea qué WPQR y qué WPS cubren cada una, y qué soldadores están homologados para soldarla. Además, dibujos de uniones en la WPS, un mapa de cobertura, un código QR en la tarjeta del soldador, y operadores de soldeo y personal de END."
summary: "Comprobación de proyecto: las uniones que necesita una obra, comprobadas contra los WPQR y las homologaciones de soldadores que ya guarda en Atlas. Además, dibujos de uniones en la WPS, un mapa de cobertura, un código QR en la tarjeta del soldador, y operadores de soldeo y personal de END."
image: "/static/DelterisCrest.webp"
chip: "Novedad en Atlas 1.3: Comprobación de proyecto, ¿podemos soldar esta obra?"
en_url: "/atlas/updates/1-3/"
pt_url: "/pt/atlas/updates/1-3/"
es_url: "/es/atlas/updates/1-3/"
---
<div class="update-lead">
    <p>Cuando llega una obra nueva, alguien tiene que responder a una pregunta antes que nada: ¿podemos soldar esto? En qué WPQR se apoya cada unión, si hay una WPS para ella y quién en el taller tiene una homologación vigente para soldarla. Hasta ahora, esa respuesta salía de una hoja de cálculo, un archivador y la memoria de alguien.</p>
    <p>Atlas 1.3 la responde a partir de lo que ya guarda en Atlas. Enumere las uniones que necesita una obra y cada una se comprueba contra sus WPQR y las homologaciones de sus soldadores mientras escribe, con un dibujo de la unión y un informe que puede entregar a quien lo necesite.</p>
</div>

<ul class="update-highlights">
    <li><a href="#comprobacion"><span class="hl-title">Comprobación de proyecto</span>Las uniones que necesita una obra, y para qué está cubierto.</a></li>
    <li><a href="#mapa"><span class="hl-title">Mapa de cobertura</span>Todo lo que cubren sus WPQR, o sus soldadores, con los huecos marcados.</a></li>
    <li><a href="#dibujos"><span class="hl-title">Dibujos de uniones</span>Hechos a partir de los valores que introduce, en la WPS y en su formulario impreso.</a></li>
    <li><a href="#en-equipo"><span class="hl-title">Editar una WPS en equipo</span>Vea quién más está en ella, sígala o únase, sin pisarse nunca.</a></li>
    <li><a href="#qr"><span class="hl-title">Código QR en la tarjeta</span>Escanee una tarjeta y vea las homologaciones de esa persona tal como están hoy.</a></li>
    <li><a href="#operadores"><span class="hl-title">Operadores y personal de END</span>En el mismo panel, con los mismos avisos.</a></li>
</ul>

## Comprobación de proyecto {#comprobacion}

La **Comprobación de proyecto** es una nueva sección de Atlas, junto a la Biblioteca y las Cualificaciones. Tiene tres partes: Proyectos, el Planificador de uniones y el Mapa de cobertura.

### Proyectos

Un proyecto es la lista de uniones que necesita una obra: las doce uniones de un recipiente a presión, por ejemplo. Para cada unión introduce lo que leería en el plano: a tope o en ángulo, chapa o tubo, el material base y su grupo, el espesor, el diámetro exterior, la posición, y una fila por proceso con sus pasadas (raíz, relleno, peinado), el material de aportación y el depósito. El gas, el precalentamiento, la temperatura entre pasadas y el TTPS también están, para cuando quiera comprobarlos. Las unidades son milímetros o pulgadas, unión a unión.

Cada unión recibe una de cinco respuestas:

- **Listo:** un WPQR la cubre, y al menos un soldador tiene una homologación vigente para ella.
- **Cubierto, nadie homologado:** un WPQR la cubre, pero la homologación vigente de ningún soldador la cubre.
- **Revisar:** algo necesita el juicio de una persona, y Atlas dice qué.
- **No cubierto:** ninguno de sus WPQR la cubre.
- **Sin datos:** todavía no hay suficiente introducido para comprobarla.

Abra una unión para ver por qué: qué WPQR cubre cada proceso y qué WPS se apoyan en esos WPQR, los soldadores homologados para ella con sus fechas de *válido hasta* y de la próxima confirmación y, cuando no hay ninguno, los soldadores más cercanos y lo que le falta a cada uno.

**Un equipo puede soldarla.** Una unión de dos procesos a menudo se reparte: un soldador hace la raíz en TIG y otro el relleno en MAG. Cuando ningún soldador tiene los dos, Atlas comprueba cada parte por separado y muestra quién puede soldarla: *141 raíz: Tiago · 135 relleno: Marco*. La unión queda Lista cuando cada parte tiene a alguien.

### Planificador de uniones

El **Planificador de uniones** sirve para probar una unión antes de que haya obra: la consulta de un cliente, una unión que está valorando. La respuesta se actualiza mientras escribe. Guarde las que merezcan la pena en su **Preselección**, que nadie más ve, y páselas a un proyecto cuando llegue la obra.

### El informe del proyecto

**Exportar** imprime el proyecto en PDF o Excel: una tabla con todas las uniones, su resultado, los WPQR y el número de soldadores homologados, y después una sección por unión con lo introducido, su dibujo, el WPQR y la WPS en los que se apoya y los soldadores que pueden soldarla. Las uniones idénticas comparten una sola sección, así que una obra de 40 uniones ocupa unas 20 páginas, no 41. El informe sale en español, inglés o portugués, con las etiquetas opcionalmente también en un segundo idioma al lado, para un cliente extranjero.

### Valores justo al borde de un límite

Un valor convertido desde pulgadas puede quedar una fracción por encima de un límite: 3/8 in son 9,525 mm, frente a un límite de 9,5 mm. Hay dos formas reconocidas de comparar un valor con un límite (ASTM E29): exactamente, o redondeado a la última cifra del límite. Cuando no coinciden, Atlas muestra las dos y le deja la decisión a usted: **Aceptar con redondeo E29** o **Mantener como fuera**, registrado en la unión con su nombre. También puede aceptarlas todas de una vez en un proyecto. Un administrador puede hacer que se acepten automáticamente, en **Configuración → Comprobación de proyecto**. Un valor escrito en milímetros siempre se compara exactamente, tal como se escribió.

## Mapa de cobertura {#mapa}

El **Mapa de cobertura** hace la misma pregunta desde el otro lado: no "¿podemos soldar esta unión?", sino "¿qué podemos soldar en total, y dónde están los huecos?".

Elija **Procedimientos (WPQR)** o **Soldadores**, luego un proceso, a tope o en ángulo, chapa o tubo y, si quiere, un grupo de material o una posición. El mapa cruza el espesor con el diámetro exterior (tubo) o con la posición (chapa) y da un color a cada celda: sin cobertura, cubierto una vez, cubierto más de una vez, o lo decide una persona. Haga clic en una celda para ver qué la cubre o, en un hueco, el WPQR más cercano y lo que queda fuera. Las franjas se cortan en los límites que indica su propia biblioteca, y las franjas que no cambian nada se unen, para que el mapa siga siendo legible. Puede exportarlo en Excel o PDF.

## Dibujos de uniones {#dibujos}

Atlas ahora dibuja uniones: un dibujo limpio hecho a partir de los valores que introduce, actualizado mientras escribe. Es el mismo dibujo en la Comprobación de proyecto, en una WPS y en su formulario impreso.

- **Dos formas de editar.** Arrastre los tiradores sobre el dibujo, o pase a la pestaña **Valores** y escriba los números. Elija la parte que quiere editar (el bisel, una chapa, el respaldo) en una lista o haciendo clic en ella.
- **Pasadas tal como las suelda.** Raíz, relleno y peinado definidos pasada a pasada, y soldaduras por los dos lados (exterior e interior, en tubo), cada una con sus pasadas.
- **Solo se acota lo que ha introducido.** Una cota que no ha dado no aparece, así que el dibujo nunca muestra un número que usted no eligió.
- **Milímetros o pulgadas**, dibujo a dibujo.

**En la WPS.** Una WPS redactada en Atlas lleva el dibujo de su unión, hecho a partir de sus propios valores, e **Imprimir formulario** lo imprime en el recuadro del croquis. Los dibujos que reutiliza se guardan en **Biblioteca → Uniones**, que muestra las WPS en las que se usa cada uno.

**Una WPS a partir de un dibujo.** **Nueva WPS** ahora puede empezar por la unión: dibújela, o elija una de las suyas, y el tipo de unión, el espesor, la posición, el respaldo y las pasadas quedan rellenados. Es el camino inverso a importar una WPS.

## Editar una WPS en equipo {#en-equipo}

Cuando alguien está editando una WPS, la Biblioteca lo muestra, con su nombre, o *Varias personas editando* cuando hay más de una. Ábrala y puede **Ver en directo**, siguiendo cada cambio a medida que se hace, incluido un dibujo que se está arrastrando, o **Unirse** y editar con ellos.

Nadie pisa el trabajo de nadie sin saberlo. Si alguien guarda mientras usted edita, Atlas le dice quién, y usted elige: sobrescribir su versión, o seguir editando a partir de ella. Los cambios sin guardar que alguien dejó esperan a que esa persona los retome o los descarte.

## Un código QR en la tarjeta del soldador {#qr}

La tarjeta del soldador impresa lleva ahora un código QR. Una tarjeta solo es cierta el día en que se imprimió; el código muestra lo que es cierto hoy. Escanéelo con cualquier móvil y se abre una página sencilla, de solo lectura, con exactamente lo que muestra la tarjeta (nombre, número de trabajador, empresa, cada homologación con su norma, referencia del certificado, rango y fechas) y el estado de cada una en este momento. Nada más: ni otras personas, ni archivos, ni forma de entrar en Atlas.

- **Quién puede abrirla lo decide usted**, en **Configuración → Panel de cualificaciones → Código QR en la tarjeta**: una página de estado pública (la opción por defecto, para un encargado o el inspector de un cliente con la tarjeta en la mano), requiere sesión (el código abre a la persona en Atlas, solo para sus usuarios), o desactivado (no se imprime ningún código).
- **¿Una tarjeta perdida?** **Nuevo código QR**, en la página de la persona, sustituye su código, y todas las tarjetas impresas antes dejan de abrirse.
- La página de la persona, el panel de cualificaciones y la página que hay detrás del código caben en la pantalla de un móvil, así que la pregunta "¿quién está homologado para esta WPS?" puede responderse junto a la pieza.

## Operadores de soldeo y personal de END {#operadores}

Las cualificaciones ya no son solo para soldadores. Un registro puede estar ahora **cualificado como** soldador, **operador de soldeo** (ISO 14732, ASME IX QW-361) o **personal END** (ISO 9712, ASNT SNT-TC-1A, ANSI/ASNT CP-189, con método, nivel y sector). Están en el mismo panel, con los mismos avisos de caducidad y de confirmación, y la ronda de confirmación conoce el intervalo de cada uno: seis meses para soldadores y operadores, una verificación anual para END.

Atlas también separa soldadores y operadores donde importa: el certificado de un soldador cuenta para el soldeo manual y parcialmente mecanizado, el de un operador para el totalmente mecanizado y el automático. Las uniones de la Comprobación de proyecto tienen un **Tipo de proceso** para ello, igual que una WPS.

## Quién puede soldar: más cerca de la norma

La comprobación de los soldadores contra una WPS o una unión sigue ahora la ISO 9606 más de cerca:

- **Procesos que se cubren entre sí** en la ISO 9606-1: el 135 y el 138 se cubren mutuamente, igual que el 121 y el 125, y el 141, el 143 o el 145 cubren el 141, el 142, el 143 y el 145 (el 142 solo se cubre a sí mismo). El resultado dice a través de qué homologación está cubierto un proceso.
- **Chapa y tubo.** Un ensayo en chapa cubre tubo de gran diámetro y tubo en rotación, y un ensayo en tubo cubre chapa, donde la norma lo permite.
- **Espesor depositado, por proceso.** Las soldaduras a tope se juzgan por lo que deposita cada proceso, tal como las acota la ISO 9606-1. Las filas de un mismo proceso se suman; cuando el depósito de todos los demás procesos está introducido, el que falta se calcula. No se supone nada donde podría ocultar un hueco: en una unión de dos espesores, o de varios procesos sin nada introducido, Atlas pregunta en lugar de adivinar.
- **Las soldaduras en ángulo** se juzgan por el espesor del material, no por un depósito ni por un rango de diámetros.
- **El grupo del material base** es una nota discreta, no un límite (la homologación se acota por el material de aportación), salvo en el soldeo sin material de aportación.
- **El aluminio (ISO 9606-2)** tiene sus propias reglas, y los grupos de materiales de aluminio, cobre, níquel, titanio y circonio ahora se leen y se comparan.
- **Los certificados que se contradicen**, como solo chapa pero con un rango de diámetros de tubo, aparecen como Revisar, con lo que hay que corregir, en lugar de un rojo sin explicación.

## Cambios menores

- **Formulario de WPS en su idioma.** El formulario de WPS propio de Atlas se imprime en español, inglés o portugués, con un segundo idioma opcional en letra pequeña bajo cada etiqueta, para un cliente o inspector extranjero. Los valores quedan tal como se escribieron. Se configura en **Configuración → Formulario de WPS**.
- **Secuencia de soldeo al importar.** En las soldaduras por los dos lados, la secuencia de soldeo se lee del campo del formulario, de una línea de secuencia junto al croquis, o de la numeración de las pasadas. Cuando esas fuentes no coinciden, se señala para revisarla en lugar de elegir una.
- **El texto de los recuadros del croquis** de una WPS importada sirve ahora como clave de búsqueda en la Biblioteca.
- **Introducción de rangos de WPQR más rápida.** Los WPQR sin rango de cualificación se reúnen en una sola cola: **Introducir rangos**, y luego **Guardar y siguiente** hasta el final. **Copiar rango de** un WPQR parecido marca cada campo copiado hasta que lo compruebe contra este certificado, y las comprobaciones que dependen de un campo sin comprobar lo indican.
- **Decimales conservados tal como se escribieron** en los rangos de los WPQR, los rangos de los certificados de soldador, los límites de aporte térmico y la calculadora de aporte térmico. 9,50 sigue siendo 9,50.
- Todo lo nuevo está en español, inglés y portugués.

## Conviene saber

- **La Comprobación de proyecto vale lo que vale su biblioteca.** Compara con los rangos de los WPQR y las homologaciones de soldadores tal como se introdujeron en Atlas. Un WPQR sin rango no se comprueba, y la unión lo indica; la cola de **Introducir rangos** es la forma más rápida de rellenarlos.
- **Atlas comprueba, usted decide.** La Comprobación de proyecto y el mapa de cobertura comparan lo que ha introducido; no deducen rangos a partir de las normas ni certifican conformidad. Los WPQR y los certificados siguen siendo la referencia, y la decisión sigue en manos de la persona responsable.
- **El dibujo es una imagen de lo que ha introducido.** El bisel, la separación y las soldaduras que dibuja no se comprueban contra nada.
- **La página pública de la tarjeta muestra lo que muestra el papel.** Si prefiere que nadie de fuera de su empresa pueda abrirla, cambie el código QR a requiere sesión o desactivado antes de imprimir las tarjetas.
- **°F en el editor de rangos de WPQR** todavía no se lee: una temperatura escrita en °F se señala, nunca se adivina. Por ahora, introdúzcala en °C.

## Lo que viene

Seguiremos haciendo lo que hemos hecho aquí: encontrar dónde Atlas todavía le cuesta tiempo y quitárselo. Si algo en Atlas le hace perder tiempo, [díganoslo](/es/atlas-free-trial.html); va directamente a la lista.

Atlas 1.3 ya está disponible para todos los clientes de Atlas, sin coste adicional.

El equipo de Delteris
