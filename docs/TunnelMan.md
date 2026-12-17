# TunnelMan · Technical guide

## 1. Project guide

This guide describes the C++ fork used for Kamil’s demo. TunnelMan began as a UCLA COM SCI 32 assignment. The course supplied a framework. This fork credits Jaehyeong Lee for game logic and Sittiphat’s repository for the asset package. These notes reconstruct the rules from the source.

Start with one question. What happens when you dig out the last piece of earth beneath a rock? Follow sections 5–7, then test your prediction in the game.

## 2. Goal and controls

Collect every oil barrel to finish a level. Watch Oil Left, health and lives. A new player starts with 100 health, five units of water, one sonar charge and no gold. The game starts with three lives.

Use the arrows or WASD to turn, move and dig. Space uses water, T drops gold and Z uses sonar. On desktop, Tab also drops gold, F steps through updates, R resumes, Esc gives up a life and Q quits. In the browser, Esc pauses. Touch controls are available there.

## 3. Building the oil field

GameConstants.h defines a 64 × 64 grid. Coordinates are column first, then row. The player starts at (30, 60) facing right. StudentWorld::init_Earths leaves the surface and central shaft open. A character occupies a 4 × 4 footprint.

For level L, use the smaller of L + 2 and 21 for oil. Round L / 2 down. Add two for boulders, capped at nine. Subtract that half-level from five for buried gold, with a minimum of two. At level 1 this gives three barrels, two boulders and five nuggets.

## 4. One game update

A tick is one pass through the game rules. StudentWorld::move updates the display and checks for an empty oil list first. A living player acts, then the water squirts and gold update. A dead player costs a life and ends that pass.

The remaining order is water pools, boulders, sonar kits, oil and protesters. An object marked dead can remain in its list until the next removal pass. This can delay the end of the level until after the last pickup.

## 5. Boulders and support

StudentWorld::isEarthBelow checks the four cells directly under the rock. **One remaining block of earth is enough to hold it up.** Digging under one corner alone does not start the countdown.

For a rock at (20, 30), inspect columns 20 through 23 in row 29. Leave column 23 intact and advance the game. The rock should stay in place.

## 6. The 30-tick rule

**When the last support disappears,** the boulder enters its falling state. It must **wait 30 ticks** before it can move. Once the timer reaches zero, check for collisions. **If the path is clear, move down one row.** Repeat the collision check on each following tick.

Actor.cpp sets the timer to 30 in the Boulder constructor. Boulder::doSomething detects missing earth. StudentWorld::move_Boulders checks the flag before calling that method, so the first decrement happens on the next update.

Call the moment support disappears tick 0. At tick 29 the timer is 1. At tick 30 it reaches 0. In clear space the rock moves from (20, 30) to (20, 29). The browser requests ten ticks per second, so this wait takes about three seconds during normal play.

## 7. Collisions and removal

Boulder::doSomething plays the falling sound once. Hitting an active protester sends it toward the exit and awards 500 points. Contact with the player marks both player and rock dead. Earth or another rock stops the boulder and marks it for removal.

StudentWorld::move_Boulders deletes a dead rock and continues with the iterator returned by erase. Test two adjacent dead entries. Both should disappear without skipping the second or reading a freed object.

## 8. Hidden oil and sonar

BarrelOil::doSomething uses two distance checks. At distance four the barrel appears. At distance three or less the player collects it, earns 1,000 points and hears the pickup sound. The same update can reveal and collect a barrel.

StudentWorld::activateSonars reveals oil and gold within a radius of 12. Using sonar consumes one charge. It leaves the items in place. A sonar pickup adds two charges and 75 points. A water pool adds five units and 100 points.

## 9. Gold and protesters

Golds::doSomething distinguishes buried gold from gold dropped by the player. Collecting buried gold gives one nugget and 10 points. Dropping a nugget lets a nearby protester take it.

A regular protester accepts the bribe and heads for the exit for 25 points. A hardcore protester pauses instead and awards 50 points. Its pause lasts the larger of 50 and 100 − 10 × level ticks. At level 2 that is 80 ticks.

## 10. Finding a way out

Protester::doSomething checks waiting time and departure state before normal movement. A nearby active protester can shout when its cooldown expires. A shout costs 20 health. Clear horizontal or vertical sight changes the movement decision.

Protester::FindExitPath uses breadth-first search. A queue explores nearby reachable positions before more distant ones. Trace a short tunnel with a dead end. Check that the chosen route goes around the obstacle and leads to the exit.

## 11. Build and verification

On Linux install CMake, a C++ compiler, freeglut and GLU. Run cmake -B build, then cmake --build build. From build run ./TunnelMan. This Linux build is silent. On Windows open TunnelMan.vcxproj and select Debug and Win32. See README.md for optional sound dependencies.

On the web branch open TunnelMan.html in a modern browser with WebAssembly enabled. Append #es for Spanish. Press Play to enable audio. Check pause, both volume controls, the last barrel, losing a life and restarting. Compare the counters before and after each action.

---

# TunnelMan · Guía técnica

## 1. Guía del proyecto

Esta guía describe la versión de C++ que Kamil usó para la demostración. TunnelMan nació como tarea de COM SCI 32 en UCLA. El curso proporcionó la base. Esta versión acredita a Jaehyeong Lee por la lógica y al repositorio de Sittiphat por los recursos. Las reglas se reconstruyeron a partir del código.

Empieza con una pregunta. ¿Qué pasa al quitar el último bloque de tierra bajo una roca? Lee las secciones 5 a 7 y comprueba tu respuesta en el juego.

## 2. Objetivo y controles

Recoge todos los barriles para completar el nivel. Vigila el petróleo restante, la salud y las vidas. Empiezas con 100 de salud, cinco unidades de agua, una carga de sonar y sin oro. Tienes tres vidas al empezar la partida.

Usa las flechas o WASD para girar, avanzar y cavar. Espacio usa agua, T deja oro y Z activa el sonar. En escritorio, Tab también deja oro, F avanza paso a paso, R reanuda, Esc sacrifica una vida y Q sale. En el navegador, Esc pausa y hay controles táctiles.

## 3. Construir el campo

GameConstants.h define una cuadrícula de 64 × 64. Las coordenadas indican columna y luego fila. El jugador comienza en (30, 60) mirando a la derecha. StudentWorld::init_Earths deja libres la superficie y el pozo central. Cada personaje ocupa 4 × 4 casillas.

Para el nivel L, el petróleo es el menor entre L + 2 y 21. Redondea L / 2 hacia abajo. Suma dos para las rocas, hasta nueve. Resta esa mitad de cinco para el oro enterrado, con un mínimo de dos. El nivel 1 tiene tres barriles, dos rocas y cinco pepitas.

## 4. Una actualización

Un ciclo es una ejecución de las reglas del juego. StudentWorld::move actualiza el marcador y primero comprueba si quedan barriles. Si el jugador vive, actúa y luego se actualizan los chorros y el oro. Si murió, se descuenta una vida y termina el ciclo.

Después se actualizan los charcos, las rocas, el sonar, el petróleo y los manifestantes. Un objeto marcado como muerto puede permanecer en su lista hasta la siguiente limpieza. Por eso el nivel puede terminar después de recoger el último barril.

## 5. Rocas y soporte

StudentWorld::isEarthBelow revisa las cuatro casillas debajo de la roca. **Un solo bloque de tierra basta para sostenerla.** Cavar bajo una esquina no inicia la cuenta.

Para una roca en (20, 30), revisa las columnas 20 a 23 de la fila 29. Deja intacta la columna 23 y avanza el juego. La roca debe permanecer en su sitio.

## 6. La regla de los 30 ciclos

**Cuando desaparece el último apoyo,** la roca entra en estado de caída. Debe **esperar 30 ciclos** antes de moverse. Al llegar el contador a cero, comprueba las colisiones. **Si el camino está libre, baja una fila.** Repite la comprobación en cada ciclo siguiente.

Actor.cpp inicia el contador en 30 en el constructor de Boulder. Boulder::doSomething detecta la falta de tierra. StudentWorld::move_Boulders revisa el estado antes de llamar a ese método. El primer decremento ocurre en el siguiente ciclo.

El ciclo 0 es cuando desaparece el apoyo. En el ciclo 29 el contador vale 1. En el 30 llega a 0. Con espacio libre la roca pasa de (20, 30) a (20, 29). El navegador solicita diez ciclos por segundo. La espera dura unos tres segundos en condiciones normales.

## 7. Colisiones y eliminación

Boulder::doSomething reproduce una vez el sonido de caída. Golpear a un manifestante activo lo envía a la salida y suma 500 puntos. El contacto con el jugador marca a ambos como muertos. La tierra u otra roca detiene la caída y marca la roca para eliminarla.

StudentWorld::move_Boulders elimina una roca muerta y sigue con el iterador devuelto por erase. Prueba dos entradas muertas consecutivas. Ambas deben desaparecer sin saltar la segunda ni leer memoria liberada.

## 8. Petróleo oculto y sonar

BarrelOil::doSomething comprueba dos distancias. A cuatro unidades aparece el barril. A tres o menos el jugador lo recoge, gana 1.000 puntos y oye un sonido. El mismo ciclo puede revelar y recoger el barril.

StudentWorld::activateSonars revela petróleo y oro en un radio de 12. El sonar gasta una carga y deja los objetos en su lugar. Recoger un kit añade dos cargas y 75 puntos. Un charco añade cinco unidades de agua y 100 puntos.

## 9. Oro y manifestantes

Golds::doSomething distingue el oro enterrado del que deja el jugador. Recoger oro enterrado da una pepita y 10 puntos. Al dejar una pepita, un manifestante cercano puede tomarla.

Un manifestante normal acepta el soborno y va a la salida. Ganas 25 puntos. Uno avanzado se detiene y da 50 puntos. Su pausa dura el mayor entre 50 y 100 − 10 × nivel ciclos. En el nivel 2 son 80 ciclos.

## 10. Encontrar la salida

Protester::doSomething revisa la espera y el estado de salida antes del movimiento normal. Un manifestante activo cercano puede gritar al terminar su espera. Un grito resta 20 de salud. Tener visión horizontal o vertical despejada cambia la decisión de movimiento.

Protester::FindExitPath usa búsqueda en anchura. Una cola explora las posiciones accesibles cercanas antes de las lejanas. Dibuja un túnel corto con un callejón sin salida. Comprueba que la ruta rodee el obstáculo y llegue a la salida.

## 11. Compilación y pruebas

En Linux instala CMake, un compilador de C++, freeglut y GLU. Ejecuta cmake -B build y luego cmake --build build. Desde build ejecuta ./TunnelMan. Esta versión de Linux no tiene sonido. En Windows abre TunnelMan.vcxproj y selecciona Debug y Win32. Consulta README.md para el sonido opcional.

En la rama web abre TunnelMan.html en un navegador moderno con WebAssembly. Añade #es para español. Pulsa Jugar para activar el audio. Prueba la pausa, ambos controles de volumen, el último barril, perder una vida y reiniciar. Compara los contadores antes y después de cada acción.
