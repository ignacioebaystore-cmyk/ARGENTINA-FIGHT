ARGENTINA FIGHTERS            /   01                                                 A U D I TO R Í A D E D I S E Ñ O Y M O TO R




¿Qué cambia cuando elegís
otro luchador?




Diagnóstico del combate
La elección cambia el alcance, la forma de entrar y la posición después del golpe.
Cambia mucho menos la decisión que toma el jugador entre el segundo y el cuarto
impacto. Ahí se concentra la sensación de repetición.



             26                               9                        15.600                                 0
    luchadores evaluados               patrones de U e I           duelos del proyecto               cambios en el juego



El caso más claro es la guardia. Contra Bregman, bloquear una palma puede provocar
un barrido. Contra Massa, sostener la guardia invita a un agarre. Contra Carrió,
importa dónde vas a estar cuando termine el aviso. Esas diferencias justifican el piloto.




13 de diciembre de 2026 / Evaluación independiente de las etapas de implementación                                          01
ARGENTINA FIGHTERS             /    01                                                 GUÍA DE LECTURA




Mapa del informe
Secciones
03 · Qué se verificó y cómo                       04 · De una pulsación al impacto

05 · Distancia, defensa y castigo                 06 · Por qué dos golpes se parecen

07 · Dónde está la identidad                      08 · Un botón, dos duraciones

35 · Parecidos que sí importan                    36 · La serie cuenta más de una cosa

37 · Cuándo vuelve a entrar la defensa            38 · Lo que se entiende al mirar

39 · El espectáculo y la decisión                 40 · Una CPU capaz, con prioridades fijas

41 · Subir la dificultad cambia la elección       42 · Un resultado de IA por luchador

43 · Qué aprende el jugador                       44 · Qué limita más la experiencia

45 · El operativo cambia con el lado              46 · Qué comprobar en las etapas siguientes

47 · Tres maneras de ganar el intercambio         48 · Dónde se decide cada comportamiento

49 · Cómo interpretar las cifras


Fichas de luchador y especial
09 · Javier Milei                                 10 · Cristina Fernández

11 · Mauricio Macri                               12 · Patricia Bullrich

13 · Vendedor de medias                           14 · Vendedor de paltas y artesanías

15 · Policía de la Ciudad                         16 · Axel Kicillof

17 · Karina Milei                                 18 · Alberto Fernández

19 · Luis Caputo                                  20 · Myriam Bregman

21 · Jorge Macri                                  22 · Victoria Villarruel

23 · Sandra Pettovello                            24 · Manuel Adorni

25 · Sergio Massa                                 26 · Juan Grabois

27 · Horacio Rodríguez Larreta                    28 · Máximo Kirchner

29 · Guillermo Moreno                             30 · Martín Lousteau

31 · Martín Menem                                 32 · Elisa Carrió

33 · Lilia Lemoine                                34 · Santiago Caputo

Seleccioná una sección o un nombre para ir a su página. El encabezado de cada página vuelve al
índice.




                                                                                                    02
ARGENTINA FIGHTERS               /   01                                                               A / E S TA D O A C T U A L




Qué se verificó y cómo
La referencia es el proyecto completo entregado después de los saltos cruzados y las continuaciones. Su
carpeta dist coincide archivo por archivo con la revisión local 4087d056. Se ejecutó una copia aislada a
partir del ZIP. No se compiló ni se publicó otra versión.


Cuatro fuentes de evidencia
 Origen                 Alcance                                             Qué permite afirmar

 Código                 Módulos ES de dist/js, pruebas y                    Reglas, dependencias y condiciones. El
                        recursos del ZIP.                                   nombre de una técnica por sí solo no
                                                                            demuestra su efecto.

 Pruebas                15 programas con npm test, todos                    Regresiones cubiertas por el proyecto. Incluyen
 incluidas              aprobados.                                          325 cruces con 48 partidas por pareja.

 Sondas                 Match.step a 60 Hz, entradas                        Daño, cuadros, distancia, defensa y
 externas               controladas, 26 fichas y 2.028 inicios              distribución de decisiones bajo condiciones
                        de CPU.                                             explícitas.

 Observación            Chromium local, teclado y capturas de               Lectura de momentos concretos. No equivale a
                        entrenamientos y combates libres.                   validar cada pose ni a una prueba con
                                                                            jugadores.


Qué existe
Funcional. Combate libre con selección de rival, tres dificultades, 100 de vida, 60 segundos y dos rounds
ganados. Un empate de round no puntúa. Entrenamiento sin límite, 10 desafíos generales y 26
individuales. Hay guardado local y caché para 75 recursos.

Parcial. Hay rutas personales, cierres posicionales y técnicas con condiciones. Una parte considerable de
las decisiones de enlace sigue siendo común. Hay indicadores internos que la pantalla de resultados no
muestra.

Superficial. Las familias de puños y patadas sin dirección apenas distinguen al plantel en la apertura. El
nombre que aparece al tercer impacto no certifica una ruta.

Ausente en el flujo auditado. No se encontró guardia izquierda/derecha, medición de oportunidades
frente a éxitos por técnica, ni una elección manual para escapar una vez confirmada la grúa o la licuadora.


   Sin verificar. Sensación en hardware móvil real, latencia de un mando, mezcla audible, paridad
   competitiva humana y todas las combinaciones visuales posibles. Las conclusiones de diseño se
   distinguen de los registros de ejecución.




Base · package.json, dist/js/scene.js, combat.js, sessions.js, records.js y tests/*.mjs                                     03
ARGENTINA FIGHTERS                /   01                                                                     B / DIAGNÓSTICO




De una pulsación al impacto
Entrada y ejecución
Controls.press conserva tanto el toque como sus modificadores. Las teclas sostenidas dan dirección y
postura. Dos pulsaciones laterales en menos de 240 ms solicitan una carrera corta. El panel táctil usa la
misma cola. El orden dentro de la cola puede condicionar el enlace.

scene.js acumula tiempo y llama a Match.step con pasos de 1/60 s. buffer conserva hasta cuatro órdenes
durante 0,20 s. El reloj, la energía y las órdenes avanzan incluso durante la pausa de impacto. La reacción
física y el enlace se detienen. La misma espera en tiempo real puede consumir distinta parte de la ventana
útil.

 Tramo                  Decisión del motor                                         Consecuencia

 Match.attack           Resuelve etapa, técnica, orientación,                      Adelante depende del lado actual. U e I
                        energía y preparación de K.                                eligen una familia y el motor resuelve el
                                                                                   golpe.

 Match.control          Gravedad, caída, reacción, cancelación,                    El contacto anterior y el apoyo en tierra
                        movimiento y avance de la acción.                          condicionan qué se puede encadenar.

 resolveBodies          Ordena los cuerpos antes y después de los                  La prioridad alternada la aplica Match.step.
                        impactos.                                                  Un impacto puede cortar el segundo intento
                                                                                   de ese paso.

 strike /               Para un movimiento físico cruza el                         Acertar exige espacio y tiempo. El dibujo
 contact                rectángulo activo con el cuerpo. Los                       de un accesorio no define su alcance.
                        objetos siguen rutas separadas.

 Match.hit              Comprueba protección, evasión y bloqueo.                   El impacto alimenta sonido, dibujo,
                        Aplica daño, reacción, impulso, pausa y                    estadísticas y objetivos. Un bloqueo no
                        eventos.                                                   confirma un golpe limpio.


Dos relojes distintos
La escena limita la simulación de un cuadro lento a 0,22 s y descuenta del reloj el exceso. En condiciones
normales se conserva el paso fijo. Bajo una pausa larga del navegador, el tiempo del round puede
adelantarse respecto de la recarga de ambos lados. No se midió su frecuencia en equipos reales.


   El motor distingue una acción iniciada, un contacto y un golpe de la serie personal. La lectura del
   jugador no siempre distingue esas tres cosas.




input.js · Controls / scene.js · Plaza.update / combat.js · buffer, Match.attack, control, step y hit                          04
ARGENTINA FIGHTERS                /   01                                                        B / REGLAS DE INTERACCIÓN




Distancia, defensa y castigo
El cruce cambia el ángulo de ataque
En una pista de 800 unidades, los centros van de 27 a 773. En tierra se separan al menos 44. El salto
parte con velocidad vertical −620 y gravedad 1.570. Al acercarse a una diferencia de altura de 100, o 65
contra el estado agachado, se reduce progresivamente la separación. Con espacio libre se invierte el
orden y ambos se miran. Un lanzamiento por sí solo no autoriza cruzar.

La dirección se controla en el aire. Al atacar se conserva movimiento horizontal a 0,82 de la velocidad base
salvo el caso de la bicicleta. Hay una acción por salto. Un cruce cambia la orientación de la siguiente
acción y la posición de esquina. L sigue siendo una sola tecla frontal. El impacto consulta la posición del
dueño del ataque, no necesariamente la dirección del objeto que regresa.

Qué significa acertar
body mide 30 de ancho y 111 de alto. Baja a 67 al agacharse, cubrir abajo o barrer. Los ataques directos
usan weaponBox y overlaps. Numerosos proyectiles usan swept, que comprueba el trayecto entre dos
posiciones. El cuerpo no se deriva de la silueta del retrato.

Un barrido o lowStrike vence la guardia alta. El talón y los golpes aéreos vencen la baja. El agarre ignora
guardia si el rival está de pie y es elegible. Dos intentos cercanos de agarre pueden anularse. En carrera
hacia atrás, con más de 0,065 s pendientes, la evasión habilita 0,46 s de respuesta.


El costo del error
Un bloqueo justo requiere una antigüedad de guardia de hasta 0,13 s. Contra K interrumpe también los
objetos pendientes. Un bloqueo justo o la defensa de un especial abre 0,65 s de respuesta. No aparece un
aturdimiento general de bloqueo equivalente al de recibir un golpe. El defensor puede soltar L y contestar
pronto, sujeto a distancia y estado.

En la prueba a 48 unidades, el U de Cristina entró en guardia justa en el cuadro 4. El U de respuesta de
Milei acertó en el 8 por 3,5. Con I, los cuadros fueron 9 y 13. No se deduce de estos ejemplos que todos
los ataques sean castigables desde cualquier distancia.


   Distinción importante. La altura a la que se ve un carrito o una ficha no equivale a la propiedad
   de golpe bajo. Esa clasificación la decide Match.hit mediante el movimiento asociado.




movement.js · resolveBodies / rules.js · body, swept / contact.js · contact / combat.js · hit                          05
ARGENTINA FIGHTERS               /    01                                                               B / D A Ñ O Y R E S P U E S TA




Por qué dos golpes se parecen
El catálogo de 15 movimientos físicos determina postura, alcance y tiempos. Los valores de la tabla son
los de diseño antes de rasgos y modificadores, en cuadros a 60 Hz. La ejecución discreta puede desplazar
el primer contacto un paso. El alcance se mide desde el eje, sin sumar avance ni media anchura del
objetivo.

 Movimiento                          Inicio      Activo          Recup.            Alcance             Potencia          Reacción
 Directo                                   4            4               8                 51                   4                 10

 Cruzado                                   6            5              11                 59                   6                 11

 Gancho                                    7            5              12                 53                   7                 12

 Codo                                      6            5              12                 46                   7                 12

 Palma                                     7            6              13                 55                   6                 13

 Al cuerpo                                 5            5              10                 50                   5                 12

 Rodilla                                   6            6              13                 49                   7                 12

 Patada frontal                            9            6              15                 70                   8                 14

 Carga                                  10              6              17                 52                   8                 14

 Talón                                  12              6              18                 64                   9                 16

 Barrida                                   9            6              17                 66                   7                 16

 Ascendente                                6            8              19                 47                   7                 16

 Puño aéreo                                4            8               9                 50                   5                 10

 Patada aérea                              5          10               10                 61                   7                 12

 Agarre                                    6            3              25                 42                   9                 22


Potencia y vida descontada
El cálculo común redondea potencia × 2,5 al entero más cercano y divide por cuatro, con mínimo positivo
de 0,25. Antes de esto, en un básico elegible una contra suma 1,5 y un crítico suma 1. Los golpes pesados
o la cuarta etapa pueden ser críticos. Algunos básicos sin movimiento físico tienen una tirada adicional del
3,5 %.

En físicos encadenados el importe se reduce 7,5 % por etapa adicional y se redondea a cuartos. Las
técnicas de varios tiempos tienen reglas propias. El bloqueo evita el daño físico y puede dejar daño
residual de objetos. K está limitado a 10 por origen. El drenaje de Cristina es una excepción de cinco
puntos.

El empuje decae exponencialmente. contact sustituye el impulso general por el del movimiento y afterArt o
endRoute pueden volver a cambiarlo. Por eso una diferencia de potencia no explica por sí sola qué
posición se gana.




techniques.js · moves y technique / rules.js · scaledDamage / combat.js · hit / contact.js · contact                              06
ARGENTINA FIGHTERS               /   01                                                                      C / ELENCO




Dónde está la identidad
Los 26 tienen secuencias internas distintas. Se resuelven con 9 patrones de botones, 6 rasgos y 3 tipos de
agarre. En apertura, en tierra y sin dirección todos empiezan U con el directo e I con la patada frontal. A 48
unidades, esos golpes descontaron 2,5 y 5 respectivamente en los 26 casos. Cuatro U neutrales
enlazadas sobre el objetivo pasivo descontaron 13,75 en los 26.


Qué cambia en la base física
 Familia         Propiedad compartida                     Diferencia que importa

 Avance          Acopla empuje y paso en ruta.            Milei decide cuánto seguir. Grabois rebota en guardia.
                                                          Bregman obtiene el segundo golpe al ser bloqueada.

 Atracción       Desplazamiento hacia el                  Cristina busca drenar, Massa capturar y Moreno reubicar.
                 atacante.                                Comparten incluso el tipo de agarre.

 Ráfaga          Acelera golpes de ruta                   Mauricio asciende, Medias insiste a corta distancia y
                 después del primero.                     Lemoine rebota. La rapidez aislada no los separa.

 Pared           Respuesta especial cerca del             Paltero depende más de la esquina. Karina y Menem
                 borde.                                   comparten respuesta al bloqueo bajo.

 Alcance         Añade cuatro unidades en                 Villarruel premia la punta. Kicillof tiene una segunda ocasión
                 ruta.                                    si queda corto.

 Réplica         Modifica reacción e impulso              El Policía cambia el destino del codo. Carrió necesita
                 en respuesta.                            reconocer el salto.


Cómo leer las fichas
En cada ficha se combinan los apartados C y D. La secuencia usa adelante. La distancia final es la
separación a los 161 pasos o tras disiparse los objetos, sin continuar avanzando. La columna de guardia
indica impactos limpios si se mantiene L tras el primero. El agarre común sale con L + U. Las tres familias
se distinguen por lanzamiento largo, alto o corto.

Barrida, puño y patada de salto comparten bases en todo el elenco. Se indican las excepciones relevantes.
La velocidad se expresa en unidades por segundo. Las oportunidades señaladas son hipótesis de diseño,
sin cambios aplicados.




techniques.js · styles y technique / signatures.js · afterArt / routes.js · endRoute y branchImpact                        07
ARGENTINA FIGHTERS               /   01                                                                         D / ESPECIALES




Un botón, dos duraciones
K se habilita con 50 de energía y sin recarga pendiente. Ambos lados empiezan con 60. El gasto y los 6,5
segundos de recarga empiezan al activar, incluso si falla o se interrumpe. Abajo + J confirmado permite
preparar una K durante 1,12 s de control. Un golpe recibido borra esa preparación. Moverse al activar K
puede adelantar o retirar el cuerpo durante la preparación y, según la habilidad, cambiar el ataque.


El gesto del personaje y la amenaza

               18 / 26                                       7 / 26                                     26 / 26
         comparten el reloj base                   primer impacto tras la acción                   guardia justa sin pérdida


Dieciocho entradas heredan 220 ms de preparación, 160 de actividad y 260 de recuperación nominal.
Mientras tanto cada objeto lleva otro reloj. A distancia 76, el primer contacto del mapa, la obra, las sillas, la
torre, los contratos, la granada y el operativo llegó después de terminar la acción del dueño.

Una guardia iniciada dos pasos antes del primer impacto observado anuló todo el daño de cada K en esa
prueba. Es una defensa de laboratorio con conocimiento del momento de impacto. No estima la facilidad
de reacción humana.

Qué se midió en cada ficha
 Dato                    Interpretación

 Fases                   Lectura de diseño de los tramos funcionales, sin contar pose inicial ni vuelta a reposo.
                         No es una variable del motor.

 Inicio / activo /       Tiempos nominales en milisegundos. Total es la suma sin pausas. La bicicleta ajusta la
 recup.                  duración al frenar.

 Acción /                Cuadro en que se libera attack sin nuevas órdenes y cuadros del primer y último golpe,
 contactos               contando pausas. El cuadro 1 activa K.

 Daño                    K normal hacia la derecha, sin técnica previa. Pasivo a 76 y 296. A 76 también se
                         ensayaron L sostenida, salto en el paso 13 y retirada caminando desde el inicio.

 K preparada             Efecto condicional tras abajo + J. La prueba de dominio acredita preparación y daño, no
                         cada detalle de la variante.



   Los objetos pueden desaparecer al tocar. La vida visual de una ilustración, la ventana de colisión y
   el tiempo de recuperación del atacante son medidas diferentes.




rules.js · charge y specialReady / combat.js · attack e interrupt / tests/mastery.mjs / sondas K                               08
ARGENTINA FIGHTERS                  /   01                                                                    C + D / FICHA 01 DE 26




Javier Milei
                       Presión con avance
                       J · Motosierra / ↓ + J · Paso de ajuste
                       Rasgo de avance · Agarre largo · Velocidad 239 · Paso físico ×1


La motosierra entra después del hombro. Sostener adelante al tocar con la técnica permite
acompañar el empuje. Soltarlo despide al rival. La serie termina con talón y deja al atacante
avanzando.
ADELANTE + U · U · U · I / carga → cruzado → codo → talón


              17,75                                 3/4                                   62                             16,75
           daño de ruta                    limpios ante L tardía                    distancia final                daño total de dos + K



   Límite y oportunidad. Bregman y Grabois también convierten avance en presión. Aquí el dilema
   más propio es soltar el hombro para ganar la línea de tiro o insistir con J. Una defensa estable
   castiga la entrada frontal.


K · Lluvia de dólares
Tiro horizontal · 2 fases

El dinero funciona como una ráfaga. Tres billetes salen con velocidades crecientes. El tercer
contacto lanza al rival. Atrás eleva los últimos y cambia la cobertura.

 Inicio              Activo             Recup.              Total base                  Fin de acción                Contacto(s)

 150 ms              210 ms             190 ms              550 ms                      F39                          3 en F10–24


Con la técnica previa. El último billete pica y vuelve a subir.

Respuesta rival. Agacharse deja pasar la ráfaga recta. La ventaja sobre Adorni es la velocidad
inicial, pero el patrón recto admite una respuesta única. El rebote preparado cambia esa lectura.

 Daño de K                               Pasivo             Guardia               Salto F13             Retirada             Pasivo a 296

 A 76 unidades                                7,5                2,25                     7,5                7,5                           7,5

CPU normal ante rival pasivo · 26 inicios. Conectó 38 de 38 técnicas propias, completó 0 rutas personales y acertó
7 salidas alternativas. De 30 especiales, 14 salieron preparados.
J a 48 y 180 unidades descontó 4,75 y 0. En los duelos automáticos ganó 727 de 1.200. Estos resultados describen
el escenario probado.




styles · milei / signatures.js · afterArt y links / routes.js · ends / projectiles.js                                                       09
ARGENTINA FIGHTERS                  /   01                                                                 C + D / FICHA 02 DE 26




Cristina Fernández
                       Atracción y recuperación
                       J · Cadena Nacional / ↓ + J · Imán de tribuna
                       Rasgo de atracción · Agarre corto · Velocidad 241 · Paso físico ×0,9


La cadena alcanza más que el cuerpo. La palma acerca y la patada final de la serie tira hacia
dentro. La distancia mínima facilita drenaje o agarre. La reserva de vida condiciona el valor de K.
ADELANTE + U · U · I · I / palma → directo → rodilla → patada



             14,25                                  3/4                                 44                               11
          daño de ruta                     limpios ante L tardía                   distancia final              daño total de dos + K



   Límite y oportunidad. El acercamiento se parece al de Massa y Moreno. Su diferencia más fuerte
   aparece con vida faltante. A vida completa sacrifica la mitad recuperativa del intercambio.


K · Robo de vida
Drenaje frontal · 2 fases

La sátira del robo se resuelve con un área que se extiende y un contacto que resta cinco y cura lo
efectivamente quitado, con techo de 100. No hay una captura sostenida.

 Inicio              Activo             Recup.             Total base                Fin de acción                Contacto(s)

 150 ms              100 ms             180 ms             430 ms                    F28                          1 en F10


Con la técnica previa. El lazo engancha arriba y te acerca al rival.

Respuesta rival. Separarse antes de la extensión o cubrirse anula el robo. Es la única
transferencia de vida. A un rival con tres puntos le quita y transfiere como máximo tres.

 Daño de K                              Pasivo             Guardia               Salto F13           Retirada             Pasivo a 296

 A 76 unidades                                  5                   0                          5           5                            0

CPU normal ante rival pasivo · 26 inicios. Conectó 12 de 13 técnicas propias, completó 0 rutas personales y acertó
9 salidas alternativas. De 24 especiales, 0 salieron preparados.
J a 48 y 180 unidades descontó 4,75 y 0. En los duelos automáticos ganó 661 de 1.200. Estos resultados describen
el escenario probado.




styles · cristina / signatures.js · afterArt y links / routes.js · ends / combat.js · strike                                            10
ARGENTINA FIGHTERS                  /   01                                                                 C + D / FICHA 03 DE 26




Mauricio Macri
                       Ascenso y persecución
                       J · Puños de gato / ↓ + J · Globo al área
                       Rasgo de ráfaga · Agarre alto · Velocidad 257 · Paso físico ×1,18


Los dos zarpazos de J y la aceleración de la ruta favorecen el corto alcance. La técnica eleva a
ambos sin exigir el tercer paso de la ruta. El ascendente final separa menos que el de Kicillof.
ADELANTE + U · U · U · U / directo → gancho → directo → ascendente



                13                                  4/4                                   54                          11,25
          daño de ruta                     limpios ante L tardía                   distancia final              daño total de dos + K



   Límite y oportunidad. La elevación propia abre una decisión temprana interesante. Los papeles
   posteriores inflan el contador y dificultan distinguir esa ejecución de una lluvia acertada sin
   seguimiento.


K · Lluvia de inversiones
Cerco por tandas · 3 fases

La inversión se vuelve una nube de contratos. Se estima la posición, se abren tres grupos de ocho
y los papeles convergen oscilando. Cada contacto pequeño registra daño sin pausa de impacto.

 Inicio              Activo             Recup.            Total base                Fin de acción               Contacto(s)

 180 ms              100 ms             180 ms            460 ms                    F28                         17 en F34–45


Con la técnica previa. Los contratos cierran el área desde los costados.

Respuesta rival. Abandonar la zona reduce mucho la exposición. La guardia evita daño. A
diferencia de las sillas de Menem, las hojas no forman filas asentadas y permiten moverse entre
contactos.

 Daño de K                              Pasivo             Guardia               Salto F13           Retirada             Pasivo a 296

 A 76 unidades                               4,25                   0                     4,5            0,75                       4,25

CPU normal ante rival pasivo · 26 inicios. Conectó 43 de 44 técnicas propias, completó 3 rutas personales y acertó
10 salidas alternativas. De 33 especiales, 13 salieron preparados.
J a 48 y 180 unidades descontó 4,5 y 0. En los duelos automáticos ganó 690 de 1.200. Estos resultados describen el
escenario probado.




styles · macri / signatures.js · afterArt y links / routes.js · ends / projectiles.js                                                   11
ARGENTINA FIGHTERS                  /   01                                                                   C + D / FICHA 04 DE 26




Patricia Bullrich
                       Retirada y trampa
                       J · Lluvia de vino / ↓ + J · Cordón corto
                       Rasgo de alcance · Agarre largo · Velocidad 215 · Paso físico ×0,86


J lanza dos botellas en arcos. La patada de la técnica separa a ambos y el talón de ruta los
distancia de nuevo. Puede defender el espacio que acaba de liberar.
ADELANTE + I · U · U · I / patada → codo → cuerpo → talón



             16,75                                  3/4                                    98                             18
           daño de ruta                    limpios ante L tardía                    distancia final               daño total de dos + K



   Límite y oportunidad. Ambos cierres tienden a pedir la misma retirada. El primer pique preparado
   crea una decisión más rica entre ceder terreno y mantener al rival junto a la trampa.


K · Granada
Explosión retardada · 3 fases

La granada exagera el brindis. Viaja en arco, salta una vez y se arma antes de explotar. La
distancia al cuerpo se prueba en el instante de la explosión, con radio de 68 unidades.

 Inicio              Activo             Recup.              Total base                 Fin de acción                Contacto(s)

 200 ms              100 ms             200 ms              500 ms                     F31                          1 en F51


Con la técnica previa. El primer pique queda como trampa en el piso.

Respuesta rival. Alejarse del punto de explosión o bloquear. Saltar pronto no basta al volver a
caer. Es una amenaza local persistente, distinta del golpe inmediato de una trayectoria.

 Daño de K                               Pasivo             Guardia               Salto F13            Retirada             Pasivo a 296

 A 76 unidades                               8,75                2,25                      8,75              0                        8,75

CPU normal ante rival pasivo · 26 inicios. Conectó 23 de 24 técnicas propias, completó 4 rutas personales y acertó
18 salidas alternativas. De 42 especiales, 10 salieron preparados.
J a 48 y 180 unidades descontó 4 y 4. En los duelos automáticos ganó 675 de 1.200. Estos resultados describen el
escenario probado.




styles · bullrich / signatures.js · afterArt y links / routes.js · ends / projectiles.js                                                  12
ARGENTINA FIGHTERS                 /   01                                                                 C + D / FICHA 05 DE 26




Vendedor de medias
                      Boxeo al cuerpo
                      J · Puñetazos de supervivencia / ↓ + J · Dos por uno
                      Rasgo de ráfaga · Agarre alto · Velocidad 257 · Paso físico ×1,23


J da dos puñetazos. El golpe al cuerpo de la técnica habilita otro cruzado solo al conectar. El
gancho de cierre deja una separación pequeña y la ruta gana velocidad.
ADELANTE + U · U · U · U / cuerpo → directo → cruzado → gancho


             12,75                                 4/4                                   45                           12,5
          daño de ruta                    limpios ante L tardía                   distancia final              daño total de dos + K



   Límite y oportunidad. Mauricio también encadena dos golpes. La distinción aquí es sostener la
   distancia corta. El segundo golpe automático pide menos lectura que la rodilla voluntaria de
   Máximo.


K · Lluvia de medias
Abanico de ida y vuelta · 3 fases

La oferta de medias sale en siete lanzamientos, alterna alturas y vuelve si falla la ida. El primer
contacto acerca al vendedor y el tercero levanta.

 Inicio             Activo             Recup.             Total base                Fin de acción                Contacto(s)

 140 ms             280 ms             140 ms             560 ms                    F48                          7 en F13–36


Con la técnica previa. Las últimas medias viajan a ras del suelo y vuelven antes.

Respuesta rival. Cubrir la ida y atender la vuelta. Cada media desaparece si toca. La amenaza de
regreso es real, pero depende de dejarla pasar.

 Daño de K                              Pasivo             Guardia              Salto F13           Retirada             Pasivo a 296
 A 76 unidades                                 7                1,75                      7               7                            7

CPU normal ante rival pasivo · 26 inicios. Conectó 41 de 44 técnicas propias, completó 0 rutas personales y acertó
7 salidas alternativas. De 32 especiales, 13 salieron preparados.
J a 48 y 180 unidades descontó 4,5 y 0. En los duelos automáticos ganó 588 de 1.200. Estos resultados describen el
escenario probado.




styles · medias / signatures.js · afterArt y links / routes.js · ends / projectiles.js                                                 13
ARGENTINA FIGHTERS                  /   01                                                                     C + D / FICHA 06 DE 26




Vendedor de paltas y artesanías
                       Peso y esquina
                       J · Canastazo / ↓ + J · Contra el puesto
                       Rasgo de pared · Agarre largo · Velocidad 225 · Paso físico ×0,93


El canastazo empuja. El gancho de la técnica cambia si el objetivo está junto al límite. La carga
final aleja en el centro y admite rebote junto al borde.
ADELANTE + U · U · U · U / gancho → cuerpo → palma → carga


             15,25                                  3/4                                    78                               15
          daño de ruta                     limpios ante L tardía                   distancia final                  daño total de dos + K



   Límite y oportunidad. Comparte empuje con Larreta. Su identidad crece cuando se controla la
   distancia al puesto. En el centro puede ceder demasiado terreno para continuar a puño.


K · Lluvia de paltas
Rebotes de suelo · 2 fases

La mercadería se derrama en cinco arcos. Los frutos pierden impulso en los piques. El primer
acierto eleva y los siguientes desplazan. La versión preparada aprovecha el borde.

 Inicio              Activo             Recup.             Total base                    Fin de acción                Contacto(s)

 170 ms              250 ms             180 ms             600 ms                        F46                          5 en F15–42


Con la técnica previa. La fruta vuelve desde el cordón de la esquina.

Respuesta rival. Cubrir o abandonar la trayectoria antes del pique. A diferencia de las medias, el
regreso depende de la pared y del enlace, no de un giro temporizado ordinario.

 Daño de K                               Pasivo             Guardia              Salto F13               Retirada             Pasivo a 296

 A 76 unidades                                7,5                1,25                      7,5                7,5                           7,5

CPU normal ante rival pasivo · 26 inicios. Conectó 26 de 26 técnicas propias, completó 1 rutas personales y acertó
5 salidas alternativas. De 37 especiales, 6 salieron preparados.
J a 48 y 180 unidades descontó 5,25 y 0. En los duelos automáticos ganó 695 de 1.200. Estos resultados describen
el escenario probado.




styles · paltas / signatures.js · afterArt y links / routes.js · ends / projectiles.js                                                       14
ARGENTINA FIGHTERS                  /   01                                                                  C + D / FICHA 07 DE 26




Policía de la Ciudad
                       Castigo y cierre de zona
                       J · Jugo de naranja / ↓ + J · Desvío
                       Rasgo de réplica · Agarre corto · Velocidad 219 · Paso físico ×1,15


Los dos envíos de J cubren distancia. El codo de la técnica eleva en respuesta a una defensa
justa. La palma de cierre retira al agente para volver a medir.
ADELANTE + U · I · U · U / codo → rodilla → cruzado → palma



              15,5                                  4/4                                   73                             15
           daño de ruta                    limpios ante L tardía                    distancia final              daño total de dos + K



   Límite y oportunidad. La respuesta corta y el operativo tienen intenciones distintas. Los doce
   envíos siguen un orden mundial fijo, con consecuencias diferentes al invertir posiciones. Es un
   problema de consistencia.


K · Operativo de mercadería
Operativo por carriles · 3 fases

La incautación delimita una zona y cruza doce objetos en tres oleadas. Solo golpean dentro de la
franja. Hay una espera de 0,156 s entre contactos admitidos. El cuarto puede lanzar.

 Inicio              Activo             Recup.              Total base                Fin de acción                Contacto(s)
 190 ms              110 ms             200 ms              500 ms                    F31                          5 en F33–90


Con la técnica previa. El operativo corta primero la salida y después el centro.

Respuesta rival. Salir de la franja o interponer guardia. Los objetos llegan de ambos lados pero
se bloquean respecto del dueño. El ensayo en espejo detecta una diferencia de un contacto.

 Daño de K                               Pasivo             Guardia               Salto F13           Retirada             Pasivo a 296
 A 76 unidades                               6,25                0,75                     2,5             3,75                       6,25

CPU normal ante rival pasivo · 26 inicios. Conectó 12 de 12 técnicas propias, completó 5 rutas personales y acertó
4 salidas alternativas. De 34 especiales, 4 salieron preparados.
J a 48 y 180 unidades descontó 4,5 y 4,5. En los duelos automáticos ganó 740 de 1.200. Estos resultados describen
el escenario probado.




styles · policia / signatures.js · afterArt y links / routes.js · ends / projectiles.js                                                  15
ARGENTINA FIGHTERS                  /   01                                                                  C + D / FICHA 08 DE 26




Axel Kicillof
                       Medición de alcance
                       J · El profesor / ↓ + J · Lección doble
                       Rasgo de alcance · Agarre corto · Velocidad 242 · Paso físico ×1,05


J decide entre puntero y tiza al empezar, según el umbral de 112. Si el primer recto de la técnica
no gastó su contacto, sale una segunda palma. La serie eleva y deja espacio para la tiza.
ADELANTE + U · U · U · U / cruzado → directo → palma → ascendente



             13,25                                  2/4                                   86                             16
           daño de ruta                    limpios ante L tardía                    distancia final              daño total de dos + K



   Límite y oportunidad. El golpe deliberadamente corto produce una oportunidad exclusiva.
   Bloquear el recto gasta el contacto e impide esa segunda lección. A distancia fija, la elección de J
   es automática.


K · La Provincia de Buenos Aires
Blanco fijado · 3 fases

La provincia pesa sobre una coordenada fijada al desplegarse. El mapa se abre, cae y los
expedientes se dispersan a ras del suelo. El golpe central empuja hacia abajo.

 Inicio              Activo             Recup.              Total base                Fin de acción                Contacto(s)
 220 ms              160 ms             260 ms              640 ms                    F39                          7 en F47–59


Con la técnica previa. El mapa despide expedientes en dos tiempos.

Respuesta rival. Caminar fuera del punto fue más eficaz que saltar en el ensayo. Los papeles
amenazan la salida lateral, a diferencia de la única franja activa de Larreta.

 Daño de K                               Pasivo             Guardia               Salto F13           Retirada             Pasivo a 296
 A 76 unidades                                 10                    3                      10              0                            10

CPU normal ante rival pasivo · 26 inicios. Conectó 12 de 16 técnicas propias, completó 2 rutas personales y acertó
5 salidas alternativas. De 33 especiales, 2 salieron preparados.
J a 48 y 180 unidades descontó 4,75 y 4,75. En los duelos automáticos ganó 570 de 1.200. Estos resultados
describen el escenario probado.




styles · kicillof / signatures.js · afterArt y links / routes.js · ends / political-moves.js                                             16
ARGENTINA FIGHTERS                 /   01                                                                 C + D / FICHA 09 DE 26




Karina Milei
                      Talón y esquina
                      J · El dedazo / ↓ + J · Orden del día
                      Rasgo de pared · Agarre largo · Velocidad 235 · Paso físico ×1


J coloca un índice descendente hasta una distancia acotada. La técnica de talón vence guardia
baja y fuerza caída. La serie vuelve a cerrar con talón y avance.
ADELANTE + U · U · U · I / palma → cruzado → cuerpo → talón



             14,75                                 3/4                                  57                           13,25
          daño de ruta                    limpios ante L tardía                   distancia final              daño total de dos + K



   Límite y oportunidad. Se parece a Menem al abrir defensas bajas. La preparación de la mesa y la
   distancia al borde aportan más identidad que repetir el mismo remate.


K · El Jefe
Reparto en dos tandas · 2 fases

La mesa electoral origina diez fichas o boletas con velocidades y arcos diferentes. La segunda
tanda llega con demora y el origen limita contactos consecutivos.

 Inicio             Activo             Recup.             Total base                Fin de acción                Contacto(s)

 220 ms             160 ms             260 ms             640 ms                    F45                          6 en F22–63


Con la técnica previa. Las boletas vuelven a la mesa antes de salir las fichas.

Respuesta rival. Cubrir las dos tandas o aprovechar el hueco. La ficha que viaja baja no exige
guardia baja por sí misma. Se diferencia de Adorni por el puesto fijo y la cadencia.

 Daño de K                              Pasivo             Guardia              Salto F13           Retirada             Pasivo a 296

 A 76 unidades                                 6                 1,5                         2            7                            8

CPU normal ante rival pasivo · 26 inicios. Conectó 32 de 32 técnicas propias, completó 0 rutas personales y acertó
6 salidas alternativas. De 28 especiales, 6 salieron preparados.
J a 48 y 180 unidades descontó 5 y 0. En los duelos automáticos ganó 677 de 1.200. Estos resultados describen el
escenario probado.




styles · karina / signatures.js · afterArt y links / routes.js · ends / political-moves.js                                             17
ARGENTINA FIGHTERS                 /   01                                                                 C + D / FICHA 10 DE 26




Alberto Fernández
                      Amague y encuadre
                      J · El protocolo / ↓ + J · Fuera de cuadro
                      Rasgo de réplica · Agarre corto · Velocidad 224 · Paso físico ×0,94


La carpeta de J es un impacto frontal. La técnica retrocede antes de entrar con la palma y vuelve a
separarlo. El cierre de patada permite intentar encuadrar al rival.
ADELANTE + U · U · U · I / cuerpo → codo → gancho → patada



             15,75                                 4/4                                  72                           17,25
          daño de ruta                    limpios ante L tardía                   distancia final              daño total de dos + K



   Límite y oportunidad. El paso atrás automático vende una finta, pero no admite la renuncia
   voluntaria de Adorni. El valor táctico depende de que el rival persiga o se quede en el encuadre.


K · La fiesta de Olivos
Destello frontal · 3 fases

La foto de la fiesta sitúa la cámara, comprueba una región frontal al disparar y suelta siete
elementos de cotillón. El flash efectivo da al menos 0,55 s de reacción forzada al tocar.

 Inicio             Activo             Recup.              Total base               Fin de acción                Contacto(s)

 220 ms             160 ms             260 ms              640 ms                   F43                          8 en F30–63


Con la técnica previa. La cámara se desliza antes de fijar el encuadre.

Respuesta rival. Salir del encuadre o bloquear antes del destello. Las cintas pueden tocar
separadamente. No hay ceguera que deshabilite botones por el solo hecho de ver la foto.

 Daño de K                              Pasivo             Guardia              Salto F13           Retirada             Pasivo a 296

 A 76 unidades                              9,75                    3                  9,75              7,5                           0

CPU normal ante rival pasivo · 26 inicios. Conectó 17 de 17 técnicas propias, completó 0 rutas personales y acertó
10 salidas alternativas. De 33 especiales, 3 salieron preparados.
J a 48 y 180 unidades descontó 5 y 0. En los duelos automáticos ganó 471 de 1.200. Estos resultados describen el
escenario probado.




styles · alberto / signatures.js · afterArt y links / routes.js · ends / political-moves.js                                            18
ARGENTINA FIGHTERS                 /   01                                                                 C + D / F I C H A 11 D E 2 6




Luis Caputo
                      Entrada con freno
                      J · El bono / ↓ + J · Envión
                      Rasgo de avance · Agarre alto · Velocidad 236 · Paso físico ×1,18


J envía un bono veloz capaz de desviar un proyectil liviano. La rodilla propia retrocede y deja pista.
La patada final crea una separación que favorece otra entrada.
ADELANTE + I · U · I · I / rodilla → directo → rodilla → patada



                15                                 3/4                                 87                             15,5
          daño de ruta                    limpios ante L tardía                  distancia final               daño total de dos + K



   Límite y oportunidad. Tiene una de las decisiones más claras después de tocar. La frenada exige
   la técnica previa y pocas situaciones la reclaman ante un objetivo quieto. El rendimiento alto de la
   CPU merece estudio aparte.


K · La bicicleta financiera
Embestida en bicicleta · 3 fases

La bicicleta financiera monta, avanza con aceleración y comprueba la rueda. Tras acertar, espera
al menos 0,18 s para probar la elevación. Puede frenar, fallar o detenerse contra guardia.

 Inicio              Activo            Recup.             Total base                Fin de acción                Contacto(s)

 155 ms              767 ms            190 ms             1112 ms                   F53                          2 en F13–26


Con la técnica previa. Mantené atrás tras tocar para frenar y salir en vez de levantar.

Respuesta rival. Saltar a tiempo, cubrir o salir del recorrido. No gira para perseguir un cruce. Es
un compromiso del cuerpo del atacante y la segunda rueda vuelve a comprobar el alcance.

 Daño de K                              Pasivo            Guardia              Salto F13            Retirada             Pasivo a 296

 A 76 unidades                              8,75                   1                  8,75              8,75                       8,75

CPU normal ante rival pasivo · 26 inicios. Conectó 13 de 16 técnicas propias, completó 5 rutas personales y acertó
9 salidas alternativas. De 30 especiales, 3 salieron preparados.
J a 48 y 180 unidades descontó 4,75 y 4,75. En los duelos automáticos ganó 842 de 1.200. Estos resultados
describen el escenario probado.




styles · caputo / signatures.js · afterArt y links / routes.js · ends / political-moves.js                                             19
ARGENTINA FIGHTERS                 /   01                                                                C + D / FICHA 12 DE 26




Myriam Bregman
                      Presión contra guardia
                      J · La asamblea / ↓ + J · Segunda moción
                      Rasgo de avance · Agarre largo · Velocidad 243 · Paso físico ×1,12


J combina el megáfono cercano y una onda corta. La técnica encadena un barrido precisamente si
la palma se bloquea. La carga de cierre mantiene proximidad.
ADELANTE + U · U · U · U / directo → cruzado → palma → carga



             13,75                                3/4                                 46                              13
          daño de ruta                   limpios ante L tardía                  distancia final               daño total de dos + K



   Límite y oportunidad. La segunda moción convierte una defensa rival en información. La regla
   está contenida en una sola técnica. Al terminar en multitud puede sentirse muy próxima a Máximo.


K · La revolución
Arrastre acelerado · 3 fases

La asamblea aparece detrás, toma velocidad y arrastra al primer contacto directo. El avance sube
de ritmo al capturar y termina en el borde o por duración límite.

 Inicio             Activo             Recup.            Total base                Fin de acción                Contacto(s)

 220 ms             160 ms             260 ms            640 ms                    F41                          1 en F33


Con la técnica previa. La asamblea espera el arranque y después corre desde tu espalda.

Respuesta rival. Saltar antes del frente o cubrirlo. Un contacto basta para todo el arrastre. El que
ejecuta puede acompañar, pero no necesita decidir cada paso de la multitud.

 Daño de K                             Pasivo            Guardia              Salto F13            Retirada             Pasivo a 296

 A 76 unidades                                7                   2                      0               7                            7

CPU normal ante rival pasivo · 26 inicios. Conectó 11 de 11 técnicas propias, completó 2 rutas personales y acertó
15 salidas alternativas. De 34 especiales, 4 salieron preparados.
J a 48 y 180 unidades descontó 4,75 y 1,5. En los duelos automáticos ganó 608 de 1.200. Estos resultados
describen el escenario probado.




styles · bregman / signatures.js · afterArt y links / routes.js · ends / political-moves.js                                           20
ARGENTINA FIGHTERS                 /   01                                                                C + D / FICHA 13 DE 26




Jorge Macri
                      Captura vertical
                      J · La baldosa porteña / ↓ + J · Retiro de vereda
                      Rasgo de pared · Agarre alto · Velocidad 217 · Paso físico ×0,88


La baldosa de J es un golpe cercano con avance. La técnica levanta a un rival apoyado aun en
guardia. El cierre de rodilla también crea altura.
ADELANTE + U · U · U · I / carga → cuerpo → gancho → rodilla



              16,5                                 4/4                                 56                            16,5
          daño de ruta                    limpios ante L tardía                  distancia final              daño total de dos + K



   Límite y oportunidad. El agarre de la técnica y la grúa parecen equivalentes, pero solo el primero
   rompe guardia. Seleccionar captura según el apoyo y la distancia es su oportunidad distintiva.


K · La grúa de acarreo
Gancho y caída · 3 fases

El acarreo predice una posición, baja el gancho y comprueba su barrido. Si conecta, sujeta al rival
con carried, lo eleva y lo deja caer. La dirección modifica la salida.

 Inicio             Activo             Recup.             Total base               Fin de acción                Contacto(s)

 220 ms             160 ms             260 ms             640 ms                   F41                          2 en F26–83


Con la técnica previa. La grúa trae al rival de vuelta hacia vos.

Respuesta rival. Guardar o alejarse del gancho. Saltar hacia su recorrido puede facilitar la
captura. A diferencia de Massa, la prueba se hace contra un gancho móvil en altura.

 Daño de K                              Pasivo            Guardia              Salto F13           Retirada             Pasivo a 296

 A 76 unidades                              7,75               0,75                   7,75             7,75                       7,75

CPU normal ante rival pasivo · 26 inicios. Conectó 13 de 16 técnicas propias, completó 2 rutas personales y acertó
9 salidas alternativas. De 30 especiales, 2 salieron preparados.
J a 48 y 180 unidades descontó 5,25 y 0. En los duelos automáticos ganó 478 de 1.200. Estos resultados describen
el escenario probado.




styles · jorgemacri / signatures.js · afterArt y links / routes.js · ends / political-moves.js                                        21
ARGENTINA FIGHTERS                  /   01                                                                  C + D / FICHA 14 DE 26




Victoria Villarruel
                       Control con la punta
                       J · El sable / ↓ + J · Paso de honor
                       Rasgo de alcance · Agarre largo · Velocidad 239 · Paso físico ×1


J tiene un alcance frontal amplio. La técnica distingue si al tocar quedan más de 64 unidades. De
lejos expulsa y de cerca retrocede. El cierre vuelve a ganar distancia.
ADELANTE + I · U · U · I / talón → directo → codo → patada


             16,75                                  4/4                                  79                              16
          daño de ruta                     limpios ante L tardía                   distancia final               daño total de dos + K



   Límite y oportunidad. La punta ya recompensa medir espacio. La patada de salida converge con
   Bullrich si solo interesa separarse. La posición del pie es la decisión particular.


K · El desfile histórico
Formación escalonada · 3 fases

El desfile envía tres bustos. El primero avanza, el segundo describe una elevación y el tercero
acelera. La dirección altera los intervalos y el tercer acierto lanza.

 Inicio              Activo             Recup.             Total base                 Fin de acción                Contacto(s)

 220 ms              160 ms             260 ms             640 ms                     F41                          3 en F30–73


Con la técnica previa. El primer busto espera y forma una pared con el segundo.

Respuesta rival. Defender por tiempos o evitar la altura del segundo. Cada busto solo comprueba
un primer encuentro. La diferencia frente a una ráfaga está en la secuencia de alturas.

 Daño de K                               Pasivo             Guardia              Salto F13            Retirada             Pasivo a 296

 A 76 unidades                                7,5                2,25                       5              7,5                           7,5

CPU normal ante rival pasivo · 26 inicios. Conectó 38 de 40 técnicas propias, completó 1 rutas personales y acertó
9 salidas alternativas. De 30 especiales, 10 salieron preparados.
J a 48 y 180 unidades descontó 4,75 y 0. En los duelos automáticos ganó 630 de 1.200. Estos resultados describen
el escenario probado.




styles · villarruel / signatures.js · afterArt y links / routes.js · ends / political-moves.js                                            22
ARGENTINA FIGHTERS                 /   01                                                                 C + D / FICHA 15 DE 26




Sandra Pettovello
                      Control por capas
                      J · La caja de alimentos / ↓ + J · Descarga
                      Rasgo de réplica · Agarre alto · Velocidad 221 · Paso físico ×0,95


J lanza caja y paquete con separación temporal. La técnica de codo deja al rival derribado en el
sitio y el gancho de cierre retira a la atacante.
ADELANTE + U · U · I · U / codo → cuerpo → rodilla → gancho



             15,25                                 4/4                                  94                            17,5
          daño de ruta                    limpios ante L tardía                   distancia final              daño total de dos + K



   Límite y oportunidad. El especial funciona mejor si se calcula el fin de la protección de levantada.
   Fuera de esa preparación, J y K pueden reducirse a cubrir líneas con objetos.


K · El depósito
Atrapamiento por capas · 3 fases

La logística del depósito reparte la amenaza entre un pallet que avanza, un estante que se vuelca
y cinco cajas que se dispersan desde la zona prevista.

 Inicio             Activo             Recup.             Total base                Fin de acción                Contacto(s)

 220 ms             160 ms             260 ms             640 ms                    F41                          7 en F14–68


Con la técnica previa. El pallet vuelve por el suelo tras la caída del estante.

Respuesta rival. Separarse antes de que caiga el estante o cubrir también la mercancía. El pallet
preparado permite otra prueba al volver. El escenario no queda bloqueado de forma permanente.

 Daño de K                              Pasivo             Guardia              Salto F13           Retirada             Pasivo a 296

 A 76 unidades                                10                    3                     10            7,75                           10

CPU normal ante rival pasivo · 26 inicios. Conectó 25 de 26 técnicas propias, completó 0 rutas personales y acertó
3 salidas alternativas. De 44 especiales, 9 salieron preparados.
J a 48 y 180 unidades descontó 3,75 y 3,75. En los duelos automáticos ganó 519 de 1.200. Estos resultados
describen el escenario probado.




styles · pettovello / signatures.js · afterArt y links / routes.js · ends / political-moves.js                                         23
ARGENTINA FIGHTERS                 /   01                                                                 C + D / FICHA 16 DE 26




Manuel Adorni
                      Amague cancelable
                      J · El vocero / ↓ + J · Última palabra
                      Rasgo de ráfaga · Agarre corto · Velocidad 236 · Paso físico ×1,13


J usa el atril en corto. Pulsar bloqueo al principio de la técnica permite cortar el directo sin
conceder enlace. La palma de la serie lo retira.
ADELANTE + U · U · U · U / cruzado → cuerpo → directo → palma


              12,5                                 4/4                                  83                           14,25
          daño de ruta                    limpios ante L tardía                   distancia final              daño total de dos + K



   Límite y oportunidad. La finta real es más interesante que el daño base. Con la serie en
   automático, los dólares pueden parecer otra versión del tiro de Milei. La renuncia temprana es la
   decisión a observar.


K · No hay preguntas
Lanzamiento manual · 3 fases

El vocero saca billetes a mano. Dos pares salen en arcos diferentes y un quinto rebota. En la
variante preparada el último puede invertir el trayecto después del pique.

 Inicio             Activo             Recup.             Total base                Fin de acción                Contacto(s)

 220 ms             160 ms             260 ms             640 ms                    F47                          5 en F17–51


Con la técnica previa. El último billete vuelve a tu bolsillo si el rival lo esquiva.

Respuesta rival. Cubrir o saltar según la tanda. El regreso requiere que el billete siga vivo. Los
primeros cuatro comparten la preocupación por la línea de tiro con Milei.

 Daño de K                              Pasivo             Guardia              Salto F13           Retirada             Pasivo a 296

 A 76 unidades                               7,5                1,25                         3           7,5                           7,5

CPU normal ante rival pasivo · 26 inicios. Conectó 44 de 45 técnicas propias, completó 0 rutas personales y acertó
8 salidas alternativas. De 33 especiales, 11 salieron preparados.
J a 48 y 180 unidades descontó 5 y 0. En los duelos automáticos ganó 429 de 1.200. Estos resultados describen el
escenario probado.




styles · adorni / signatures.js · afterArt y links / routes.js · ends / political-moves.js                                              24
ARGENTINA FIGHTERS                 /   01                                                               C + D / FICHA 17 DE 26




Sergio Massa
                      Agarre y proximidad
                      J · El dólar blue / ↓ + J · Vuelta de cambio
                      Rasgo de atracción · Agarre corto · Velocidad 234 · Paso físico ×1,09


El cartel de J golpea de cerca. La captura de la técnica retrocede con la víctima y deja una caída
corta. La palma de cierre tira hacia dentro hasta recuperar distancia de agarre.
ADELANTE + U · I · U · U / gancho → rodilla → cuerpo → palma



               15                                  4/4                                44                            17,5
          daño de ruta                   limpios ante L tardía                  distancia final              daño total de dos + K



   Límite y oportunidad. El dilema entre agarrar a quien se cubre y atrapar a quien se mueve ya
   existe. Después de una captura normal la resolución es rígida. La colocación de salida es el rasgo
   con mayor recorrido.


K · La licuadora
Aspiración y expulsión · 3 fases

La licuadora aspira en un radio horizontal limitado. Comprueba la captura, hace girar al rival
durante 0,70 s y vuelve a golpear al soltarlo. El giro es una sujeción real.

 Inicio             Activo             Recup.            Total base               Fin de acción                Contacto(s)

 220 ms             160 ms             260 ms            640 ms                   F41                          2 en F26–70


Con la técnica previa. Mantené atrás al activar K para soltar al rival a tus pies.

Respuesta rival. Cubrir frena la aspiración y bloquea la captura. Evasión y protección de
levantada limitan la atracción. El agarre de abajo + J sí vence guardia. Una vez atrapado no hay
escape manual específico.

 Daño de K                             Pasivo            Guardia              Salto F13           Retirada             Pasivo a 296

 A 76 unidades                              8,75              0,75                   8,75             8,75                       8,75

CPU normal ante rival pasivo · 26 inicios. Conectó 7 de 8 técnicas propias, completó 1 rutas personales y acertó 5
salidas alternativas. De 26 especiales, 1 salieron preparados.
J a 48 y 180 unidades descontó 5 y 0. En los duelos automáticos ganó 512 de 1.200. Estos resultados describen el
escenario probado.




styles · massa / signatures.js · afterArt y links / routes.js · ends / festival-moves.js                                             25
ARGENTINA FIGHTERS                 /   01                                                                C + D / FICHA 18 DE 26




Juan Grabois
                      Tracción con riesgo
                      J · El cartonero / ↓ + J · Tracción a sangre
                      Rasgo de avance · Agarre largo · Velocidad 223 · Paso físico ×1,08


El carrito de J desplaza. La carga de abajo + J gana mucho terreno y rebota al bloquearla. La
palma final avanza con el rival.
ADELANTE + U · U · I · U / carga → codo → rodilla → palma


             17,25                                 4/4                                 54                           16,75
          daño de ruta                    limpios ante L tardía                  distancia final              daño total de dos + K



   Límite y oportunidad. El riesgo del rebote separa su entrada del hombro de Milei. Si el adversario
   no bloquea, ambos planes funcionan como presión lineal. La retirada ante guardia es información
   útil.


K · La economía popular
Tránsito en oleadas · 3 fases

La economía popular monta un puesto y libera tres carritos que comprueban contacto por
separado. El primero que acierta de frente puede impulsar al luchador. El puesto es decorativo.

 Inicio             Activo             Recup.             Total base               Fin de acción                Contacto(s)

 220 ms             160 ms             260 ms             640 ms                   F41                          3 en F29–68


Con la técnica previa. El último carro llega en sentido contrario desde el borde.

Respuesta rival. Saltar la línea o cubrir la secuencia. En la versión preparada el último llega
desde el otro lado. Las direcciones de empuje cambian aunque L no exija elegir lado.

 Daño de K                              Pasivo            Guardia              Salto F13           Retirada             Pasivo a 296

 A 76 unidades                              6,75               2,25                   2,25             6,75                       6,75

CPU normal ante rival pasivo · 26 inicios. Conectó 22 de 22 técnicas propias, completó 2 rutas personales y acertó
10 salidas alternativas. De 32 especiales, 9 salieron preparados.
J a 48 y 180 unidades descontó 5 y 0. En los duelos automáticos ganó 592 de 1.200. Estos resultados describen el
escenario probado.




styles · grabois / signatures.js · afterArt y links / routes.js · ends / festival-moves.js                                            26
ARGENTINA FIGHTERS                  /   01                                                                 C + D / FICHA 19 DE 26




Horacio Rodríguez Larreta
                       Entrada baja y zona
                       J · El cemento / ↓ + J · Desvío de obra
                       Rasgo de pared · Agarre largo · Velocidad 217 · Paso físico ×0,98


El cemento de J sigue un arco. El deslizamiento de la técnica gana terreno con una caja corporal
reducida. La carga de cierre lleva al rival al límite.
ADELANTE + I · U · U · U / patada → directo → cruzado → carga


                15                                  3/4                                 72                             15,5
          daño de ruta                    limpios ante L tardía                   distancia final               daño total de dos + K



   Límite y oportunidad. La transición de larga distancia a barrido es distintiva. La obra acaba siendo
   una comprobación única si el rival se queda inmóvil. La distancia al cierre es la variable útil.


K · Buenos Aires en obras
Frente de obra · 2 fases

Las vallas delimitan un área y el hormigón la recorre en una dirección. Si la franja alcanza al rival,
lo lleva al piso y lo retiene durante 0,68 s.

 Inicio              Activo             Recup.             Total base                Fin de acción                Contacto(s)

 220 ms              160 ms             260 ms             640 ms                    F39                          1 en F47


Con la técnica previa. La obra se cierra desde la salida hacia adentro.

Respuesta rival. Salir antes de la cobertura o bloquear. No hay una jaula de colisión permanente.
El sentido se invierte al preparar K, lo que cambia el lado de salida más conveniente.

 Daño de K                              Pasivo             Guardia              Salto F13            Retirada             Pasivo a 296

 A 76 unidades                               8,25               2,25                   8,25                0                        8,25

CPU normal ante rival pasivo · 26 inicios. Conectó 47 de 47 técnicas propias, completó 1 rutas personales y acertó
24 salidas alternativas. De 35 especiales, 13 salieron preparados.
J a 48 y 180 unidades descontó 4,5 y 4,5. En los duelos automáticos ganó 467 de 1.200. Estos resultados describen
el escenario probado.




styles · larreta / signatures.js · afterArt y links / routes.js · ends / festival-moves.js                                              27
ARGENTINA FIGHTERS                /   01                                                                C + D / FICHA 20 DE 26




Máximo Kirchner
                      Presión de codos
                      J · La lapicera / ↓ + J · Pase de lista
                      Rasgo de avance · Agarre corto · Velocidad 247 · Paso físico ×1,05


J tiene preparación breve. El codo de la técnica solo añade la rodilla si conecta y se sostiene
adelante. La carga final acompaña al rival.
ADELANTE + U · U · U · U / codo → gancho → codo → carga


               17                                 3/4                                46                            15,75
          daño de ruta                   limpios ante L tardía                  distancia final              daño total de dos + K



   Límite y oportunidad. La rodilla es una elección real frente al segundo golpe automático del
   vendedor. El arrastre normal comparte con Bregman la recompensa de esquina. La devolución
   preparada cambia el objetivo.


K · La Cámpora
Marcha con pausa · 3 fases

La columna de militantes corre, hace una pausa de velocidad y vuelve a acelerar. Al arrastrar
hasta el límite deja al rival fuera de escena brevemente en la versión normal.

 Inicio             Activo            Recup.             Total base               Fin de acción                Contacto(s)

 220 ms             160 ms            260 ms             640 ms                   F41                          1 en F21


Con la técnica previa. La columna frena antes del borde y lo devuelve hacia vos.

Respuesta rival. Cubrir o saltar antes de que tome al objetivo. Con la versión preparada devuelve
al rival en vez de agotar el recorrido. La dirección cambia la duración de la pausa.

 Daño de K                             Pasivo            Guardia              Salto F13           Retirada             Pasivo a 296
 A 76 unidades                                7                   2                     7               7                            7

CPU normal ante rival pasivo · 26 inicios. Conectó 53 de 56 técnicas propias, completó 1 rutas personales y acertó
5 salidas alternativas. De 31 especiales, 12 salieron preparados.
J a 48 y 180 unidades descontó 4,5 y 0. En los duelos automáticos ganó 583 de 1.200. Estos resultados describen el
escenario probado.




styles · maximo / signatures.js · afterArt y links / routes.js · ends / festival-moves.js                                            28
ARGENTINA FIGHTERS                 /   01                                                               C + D / FICHA 21 DE 26




Guillermo Moreno
                      Freno y atracción
                      J · Control de precios / ↓ + J · Precio de piso
                      Rasgo de atracción · Agarre corto · Velocidad 232 · Paso físico ×1


J puede acertar con el golpe y la etiqueta. El puño de la técnica está marcado como bajo y detiene
el avance. El gancho de cierre acerca al adversario.
ADELANTE + U · U · U · U / cuerpo → palma → cruzado → gancho


               14                                  4/4                                50                             13
          daño de ruta                   limpios ante L tardía                  distancia final              daño total de dos + K



   Límite y oportunidad. Comparte atracción con Cristina y Massa. Cambia el plan cuando el hielo
   modifica la dirección del deslizamiento. La duración fija reduce la decisión tras congelar.


K · Precios congelados
Congelación deslizante · 2 fases

El control de precios se convierte en un rayo horizontal. Si acierta inmoviliza durante 0,72 s y
aplica deslizamiento. El bloque sigue a la víctima y desaparece si termina la reacción.

 Inicio             Activo             Recup.            Total base               Fin de acción                Contacto(s)

 220 ms             160 ms             260 ms            640 ms                   F41                          1 en F16


Con la técnica previa. El hielo desliza hacia vos para preparar el siguiente golpe.

Respuesta rival. Evitar la línea o cubrir el rayo. Su principal recompensa es el tiempo disponible
para colocarse. El hielo no constituye un segundo enemigo ni una pared sólida.

 Daño de K                             Pasivo            Guardia              Salto F13           Retirada             Pasivo a 296

 A 76 unidades                              6,25                1,5                  6,25             6,25                       6,25

CPU normal ante rival pasivo · 26 inicios. Conectó 25 de 25 técnicas propias, completó 1 rutas personales y acertó
3 salidas alternativas. De 38 especiales, 5 salieron preparados.
J a 48 y 180 unidades descontó 5 y 2,5. En los duelos automáticos ganó 665 de 1.200. Estos resultados describen el
escenario probado.




styles · moreno / signatures.js · afterArt y links / routes.js · ends / festival-moves.js                                            29
ARGENTINA FIGHTERS                 /   01                                                                C + D / FICHA 22 DE 26




Martín Lousteau
                      Barrido y caída
                      J · La soja / ↓ + J · Surco
                      Rasgo de alcance · Agarre alto · Velocidad 238 · Paso físico ×1,09


J golpea a baja altura y eleva levemente, aunque no usa la regla de guardia de una barrida. La
técnica sí barre y crea un rebote alto. La serie termina con barrido.
ADELANTE + I · I · U · I / patada → rodilla → directo → barrido



              15,5                                4/4                                  63                           19,25
          daño de ruta                    limpios ante L tardía                  distancia final              daño total de dos + K



   Límite y oportunidad. El rebote permite medir el aterrizaje. El cierre de ruta pasa después por
   endRoute, que redefine los impulsos sin quitar la caída. Importa distinguir entre altura visual y
   guardia requerida.


K · La 125
Máquina y granos · 3 fases

La cosechadora acelera y desprende doce granos. Estos pueden acertar antes del vehículo. El
contacto con la máquina arrastra brevemente y termina en elevación.

 Inicio             Activo             Recup.             Total base               Fin de acción                Contacto(s)

 220 ms             160 ms             260 ms             640 ms                   F49                          6 en F24–42


Con la técnica previa. La cosechadora deja un surco de granos detrás de la máquina.

Respuesta rival. Saltar a tiempo o defender tanto granos como máquina. Es posible recibir daño
de la soja sin quedar atrapado. El surco preparado cambia la cobertura tras el vehículo.

 Daño de K                             Pasivo             Guardia              Salto F13           Retirada             Pasivo a 296
 A 76 unidades                               10                2,75                      0              10                            10

CPU normal ante rival pasivo · 26 inicios. Conectó 30 de 30 técnicas propias, completó 2 rutas personales y acertó
18 salidas alternativas. De 33 especiales, 5 salieron preparados.
J a 48 y 180 unidades descontó 4,75 y 0. En los duelos automáticos ganó 596 de 1.200. Estos resultados describen
el escenario probado.




styles · lousteau / signatures.js · afterArt y links / routes.js · ends / festival-moves.js                                           30
ARGENTINA FIGHTERS                /   01                                                               C + D / FICHA 23 DE 26




Martín Menem
                      Potencia demorada
                      J · El martillazo / ↓ + J · Cuarto intermedio
                      Rasgo de pared · Agarre largo · Velocidad 213 · Paso físico ×0,88


El mazo de J es pesado. La técnica prolonga la preparación del talón y derriba al golpear. El codo
final tiene respuesta de pared.
ADELANTE + I · U · U · U / talón → cuerpo → gancho → codo


               17                                4/4                                 66                           19,25
          daño de ruta                   limpios ante L tardía                 distancia final              daño total de dos + K



   Límite y oportunidad. El talón comparte función con Karina, pero concede más tiempo para
   anticipar. Si el adversario solo mantiene guardia de pie, la demora por sí sola no le exige otra
   decisión.


K · Falta de quórum
Caída por filas · 3 fases

La falta de quórum vacía veintiuna sillas en tres filas de siete. Cambian el orden horizontal y la
altura de asentamiento. Cada objeto deja de atacar al asentarse.

 Inicio             Activo            Recup.            Total base               Fin de acción                Contacto(s)
 220 ms             160 ms            260 ms            640 ms                   F39                          8 en F50–91


Con la técnica previa. Las sillas avanzan en filas desde tu lado hacia la salida.

Respuesta rival. Alejarse pronto o cubrir varias caídas. Las sillas apiladas no forman obstáculos.
El orden de llenado diferencia la lluvia de los papeles convergentes.

 Daño de K                             Pasivo            Guardia             Salto F13           Retirada             Pasivo a 296

 A 76 unidades                              10                   2                     10            1,25                           10

CPU normal ante rival pasivo · 26 inicios. Conectó 28 de 28 técnicas propias, completó 0 rutas personales y acertó
8 salidas alternativas. De 27 especiales, 5 salieron preparados.
J a 48 y 180 unidades descontó 7 y 0. En los duelos automáticos ganó 441 de 1.200. Estos resultados describen el
escenario probado.




styles · menem / signatures.js · afterArt y links / routes.js · ends / festival-moves.js                                            31
ARGENTINA FIGHTERS                 /   01                                                                 C + D / FICHA 24 DE 26




Elisa Carrió
                      Predicción y separación
                      J · La denuncia / ↓ + J · Premonición
                      Rasgo de réplica · Agarre corto · Velocidad 216 · Paso físico ×0,83


J arroja una carpeta en arco. Su ascendente de técnica separa a ambos al interceptar un salto. En
tierra tiende a atraer. La serie también cierra elevando.
ADELANTE + U · U · U · U / palma → cuerpo → codo → ascendente



              14,5                                 4/4                                  67                             15
          daño de ruta                    limpios ante L tardía                   distancia final              daño total de dos + K



   Límite y oportunidad. La predicción del desplazamiento depende del cálculo del motor. Sin una
   lectura del salto, el jugador se limita a elegir cuándo lanzar. Es un buen caso para estudiar
   predicción frente a reacción.


K · Las profecías
Tres predicciones · 3 fases

Cada profecía adquiere una posición al activarse, estima el avance y descarga tras el aviso. Los
tres inicios están separados 0,36 s. Preparar K hace que la última vuelva al primer lugar.

 Inicio             Activo             Recup.             Total base                Fin de acción                Contacto(s)

 220 ms             160 ms             260 ms             640 ms                    F41                          3 en F29–77


Con la técnica previa. El último rayo vuelve al lugar de la primera predicción.

Respuesta rival. Cambiar ritmo después de que se fije cada blanco o bloquear. Correr a velocidad
estable no siempre sirve. A diferencia del mapa, vuelve a mirar al objetivo durante la misma
ejecución.

 Daño de K                              Pasivo             Guardia              Salto F13           Retirada             Pasivo a 296

 A 76 unidades                              8,25                2,25                   8,25             8,25                       8,25

CPU normal ante rival pasivo · 26 inicios. Conectó 11 de 12 técnicas propias, completó 1 rutas personales y acertó
1 salidas alternativas. De 31 especiales, 4 salieron preparados.
J a 48 y 180 unidades descontó 4,5 y 4,5. En los duelos automáticos ganó 501 de 1.200. Estos resultados describen
el escenario probado.




styles · carrio / signatures.js · afterArt y links / routes.js · ends / festival-moves.js                                              32
ARGENTINA FIGHTERS                 /   01                                                                C + D / FICHA 25 DE 26




Lilia Lemoine
                      Rebote aéreo
                      J · El maquillaje / ↓ + J · Cambio de pose
                      Rasgo de ráfaga · Agarre alto · Velocidad 264 · Paso físico ×1,26


El tiempo de preparación de J disminuye al encadenar etapas. La técnica inicia un salto corto y al
tocar habilita otro impulso para atacar en el aire. El talón final abre distancia.
ADELANTE + I · U · I · I / rodilla → cruzado → patada → talón


                17                                2/4                                 86                              17
          daño de ruta                   limpios ante L tardía                   distancia final              daño total de dos + K



   Límite y oportunidad. Comparte velocidad con Mauricio y el vendedor. Se distingue porque la
   evasión comienza antes del contacto. La libertad termina con la acción aérea única de cada salto.


K · Cosplay de combate
Órbita y abanico · 2 fases

Seis accesorios orbitan antes de salir. El sentido y la separación dependen de la dirección. Al
liberarse apuntan en vertical hacia la altura del objetivo.

 Inicio              Activo            Recup.             Total base               Fin de acción                Contacto(s)

 220 ms              160 ms            260 ms             640 ms                   F45                          6 en F29–53


Con la técnica previa. Los accesorios giran alrededor tuyo y salen al aterrizar.

Respuesta rival. Cubrir la salida o variar la altura. La versión preparada demora la liberación en el
aire hasta aterrizar o alcanzar el límite temporal. No todos salen exactamente al tocar el suelo.

 Daño de K                             Pasivo             Guardia              Salto F13           Retirada             Pasivo a 296

 A 76 unidades                                9                 1,5                      6               9                            9

CPU normal ante rival pasivo · 26 inicios. Conectó 16 de 16 técnicas propias, completó 2 rutas personales y acertó
21 salidas alternativas. De 32 especiales, 7 salieron preparados.
J a 48 y 180 unidades descontó 4 y 0. En los duelos automáticos ganó 603 de 1.200. Estos resultados describen el
escenario probado.




styles · lemoine / signatures.js · afterArt y links / routes.js · ends / festival-moves.js                                            33
ARGENTINA FIGHTERS                 /   01                                                                C + D / FICHA 26 DE 26




Santiago Caputo
                      Amague y casillas
                      J · El estratega / ↓ + J · Gambito
                      Rasgo de réplica · Agarre corto · Velocidad 224 · Paso físico ×0,96


J lanza una pieza que puede rebotar una vez. Atrás al pedir la técnica la convierte en una retirada
sin contacto. La rodilla de la ruta separa para jugar a distancia.
ADELANTE + U · U · U · I / directo → cuerpo → gancho → rodilla



             13,25                                 4/4                                68                            11,25
          daño de ruta                   limpios ante L tardía                   distancia final              daño total de dos + K



   Límite y oportunidad. La elección de fingir es real. El segundo ataque de la torre ocupa una casilla
   vecina y rara vez prueba su valor contra un objetivo inmóvil. La amenaza depende de predecir la
   evasión.


K · El poder en las sombras
Caída y desplazamiento · 2 fases

La mano baja una torre sobre la primera casilla. Después la pieza recorre 52 unidades y prueba
una segunda zona. El sentido puede quedar fijado al lanzamiento o leerse en la caída.

 Inicio             Activo             Recup.             Total base               Fin de acción                Contacto(s)

 220 ms             160 ms             260 ms             640 ms                   F39                          1 en F55


Con la técnica previa. La torre retrocede una casilla para cubrir la retirada.

Respuesta rival. Salir sin terminar en la segunda casilla o cubrir. En el ensayo quieto a 76 solo
pegó la primera. Dos fases no garantizan dos impactos. La casilla de retorno es su mayor
diferencia frente a la obra.

 Daño de K                             Pasivo             Guardia              Salto F13           Retirada             Pasivo a 296

 A 76 unidades                              5,75                1,5                  5,75                0                        5,75

CPU normal ante rival pasivo · 26 inicios. Conectó 11 de 12 técnicas propias, completó 2 rutas personales y acertó
7 salidas alternativas. De 36 especiales, 2 salieron preparados.
J a 48 y 180 unidades descontó 4,75 y 4,75. En los duelos automáticos ganó 640 de 1.200. Estos resultados
describen el escenario probado.




styles · scaputo / signatures.js · afterArt y links / routes.js · ends / festival-moves.js                                            34
ARGENTINA FIGHTERS             /   01                                                              D / C O M PA R A C I Ó N




Parecidos que sí importan
Clasificación de diseño por la decisión rival que se repite. Un mismo objeto puede crear experiencias
distintas y dos objetos sin parecido visual pueden desempeñar la misma función.

 Comparación            En qué convergen                     Qué los separa en juego

 Bregman y              El frente móvil captura y lleva      Bregman acelera y su técnica responde a guardia.
 Máximo                 al borde. A 76 ambos                 Máximo pausa, puede sacar de escena y en la variante
                        causaron 7 en un contacto.           devuelve. La diferencia aparece antes y después del
                                                             frente.

 Menem y                Marcan una coordenada y              Orden de filas frente a golpe central y dispersión.
 Kicillof               castigan quedarse. Ambos             Retirarse desde el inicio dejó 1,25 frente a sillas y 0
                        agotaron 10 en el ensayo.            frente al mapa.

 Milei y Adorni         Ráfaga de billetes. En el            Agacharse evitó el tiro horizontal de Milei. Adorni
                        centro ambos sumaron 7,5.            conserva el pique. La decisión adicional de Adorni
                                                             aparece al final, si el billete sobrevive.

 Karina y               Talón contra defensa baja,           El primero busca continuidad cercana. El segundo
 Menem                  misma familia de pared y             demora y derriba. K distingue más que la apertura.
                        agarre largo.

 Massa y Jorge          Captura en dos contactos y           La aspiración y la caída vertical generan rutas de
 Macri                  pérdida temporal del control.        escape distintas. La primera depende del suelo
                                                             cercano y la segunda castiga alturas.

 Cristina, Massa        Atraen y usan agarre corto.          La vida faltante, la reacción ante guardia y el tiempo de
 y Moreno                                                    congelación plantean tres recompensas distintas.

 Carrió y               Amenazan el lugar donde se           Carrió vuelve a estimar. La torre solo prueba una
 Santiago               espera al rival.                     casilla vecina al concluir. Caminar desde el inicio evitó
 Caputo                                                      la torre, pero no los tres rayos.



   Mayor autonomía mecánica. La frenada de Luis Caputo, el barrido condicional de Bregman, el
   drenaje de Cristina y las salidas de Massa cambian decisiones. Adorni, Karina y Máximo dependen
   más del gesto característico si se omite la técnica o la versión preparada.




Comparación · ensayos a 76 unidades y condiciones de nextBeat, ride, truck y advanceFestival                           35
ARGENTINA FIGHTERS                /   01                                                                 E / COMBINACIONES




La serie cuenta más de una cosa
Tres registros que pueden divergir
combo cuenta contactos recientes. Un golpe ordinario suele renovar 0,52 s, un papel 0,38 y una cuarta
etapa básica 0,26. Un cierre especial puede extender la espera inicial para que llegue el efecto. Un
bloqueo corta el recuento. El defensor puede haber recuperado el control dentro de ese intervalo.

stage indica en qué lugar de la cadena se escogió el movimiento. sequence exige además que se haya
seguido la ruta de ese personaje. El nombre en pantalla se activa desde tres impactos. El registro de ruta
completa pide sequence, etapa cuatro y al menos cuatro impactos.


Qué puede decidir el jugador
 Momento             Condición                                          Valor y costo

 Apertura            U, I, J, técnica, golpe aéreo al bajar o           Una confirmación permite enlazar. Un básico a
                     respuesta tras defensa.                            distancia puede tocar cuando su dueño ya terminó
                                                                        la acción, sin abrir la misma cancelación.

 Enlace              Básico conectado en tierra antes de                Hasta 105 ms tras la actividad, 137 ms en ruta. La
                     etapa 4. Se excluyen agarre, barrida               secuencia permite adelantar un cuadro, dos hacia
                     y ascendente del enlace ordinario.                 K. Tras terminar, puede quedar otra ventana de 160
                                                                        ms.

 Ascendente          Dos golpes propios y atrás + U. Tras               Ventana de 4 a 10 cuadros desde el inicio activo.
                     conectar, salto con objetivo elevado y             Reserva de etapa de 0,28 s. La persecución y el
                     en reacción.                                       siguiente acierto se comprueban por separado.

 Agarre              Dos propios, abajo + U y L + U.                    Puede fallar si el rival salta o se aparta. El intervalo
                     Apoyo, distancia menor de 57 y                     de ejecución acepta una orden anterior en cola.
                     cuadros 10 a 12 desde el inicio
                     activo.

 Separación          Atrás + I como tercer golpe                        La pared, tracción y retroceso alteran la distancia.
                     confirmado.                                        Puede conservarse la cuarta opción.

 Cierre              Ruta completa, K o técnica según                   La cuarta etapa añade seis cuadros a la
                     estado.                                            recuperación física. El cierre personal cambia
                                                                        impulsos. No aporta una bonificación de daño
                                                                        exclusiva.



   La pericia principal consiste en confirmar, medir la pausa y elegir posición. Las mismas tres salidas
   después del segundo golpe se reutilizan en los 26. El sistema ofrece libertad real dentro de un
   árbol corto y compartido.




combat.js · attack, control, hit / techniques.js · technique / routes.js · endRoute / ui.js · hud                              36
ARGENTINA FIGHTERS              /   01                                                             E / PRUEBA DE GUARDIA




Cuándo vuelve a entrar la defensa
A 48 unidades, L queda sostenida desde el paso siguiente al primer acierto. Las tres columnas centrales
muestran golpes limpios de un máximo de cuatro. Rápida pide la orden siguiente apenas confirma. Tardía
espera 11 pasos desde cada acierto. U × 4 usa cuatro puños sin dirección. Los daños se miden aparte, contra
un rival quieto.

 Atacante                                                Ruta       Daño         Rápida       Tardía     U×4     Dos + K
 Javier Milei                                            UUUI       17,75              3             2      1      16,75
 Cristina Fernández                                       UUII      14,25              3             2      1         11
 Mauricio Macri                                         UUUU            13             4             1      2      11,25
 Patricia Bullrich                                        IUUI      16,75              3             1      1         18
 Vendedor de medias                                     UUUU        12,75              4             2      1       12,5
 Vendedor de paltas y artesanías                        UUUU        15,25              3             1      1         15
 Policía de la Ciudad                                    UIUU         15,5             4             1      1         15
 Axel Kicillof                                          UUUU        13,25              2             1      1         16
 Karina Milei                                            UUUI       14,75              3             1      1      13,25
 Alberto Fernández                                       UUUI       15,75              4             1      1      17,25
 Luis Caputo                                               IUII         15             3             2      1       15,5
 Myriam Bregman                                         UUUU        13,75              3             1      4         13
 Jorge Macri                                             UUUI         16,5             4             2      1       16,5
 Victoria Villarruel                                      IUUI      16,75              4             2      1         16
 Sandra Pettovello                                       UUIU       15,25              4             1      1       17,5
 Manuel Adorni                                          UUUU          12,5             4             1      1      14,25
 Sergio Massa                                            UIUU           15             4             1      1       17,5
 Juan Grabois                                            UUIU       17,25              4             2      1      16,75
 Horacio Rodríguez Larreta                               IUUU           15             3             2      1       15,5
 Máximo Kirchner                                        UUUU            17             3             1      1      15,75
 Guillermo Moreno                                       UUUU            14             4             1      1         13
 Martín Lousteau                                           IIUI       15,5             4             1      1      19,25
 Martín Menem                                            IUUU           17             4             2      1      19,25
 Elisa Carrió                                           UUUU          14,5             4             2      1         15
 Lilia Lemoine                                             IUII         17             2             1      2         17
 Santiago Caputo                                         UUUI       13,25              4             1      2      11,25

15 de 26 completaron la ruta rápida frente a esta defensa. Ninguna la completó al esperar 11 pasos. Con
cuatro U neutrales, 22 se cortaron tras el primer golpe. Ante el pasivo, todas las rutas y las cuatro U llegaron a
cuatro.

Dos + K suma la apertura y todo el especial. En la repetición con L, 25 no consiguieron otro contacto limpio
tras los dos primeros. Milei colocó dos billetes antes de que se bloqueara el tercero. Esta es una prueba contra
guardia de pie, no una prueba universal de combo inescapable.




Sonda measure.mjs · route, late, U4 y fin. La última columna incluye el daño de los dos básicos.                      37
ARGENTINA FIGHTERS              /   01                                                        E / R I T M O Y P R E S E N TA C I Ó N




Lo que se entiende al mirar




Cristina contra Milei. La patada aérea aparece como                Luis Caputo. La segunda rueda completó 8,75 puntos.
cuarto impacto tras levantar y perseguir.                          Es un segundo contacto físico.




Massa. La licuadora muestra el primer contacto por 2,5.            Tras la expulsión, el panel vuelve a indicar un golpe,
La víctima sigue dentro de la captura.                             esta vez de 6,25. La acción sumó 8,75.


Preparación, contacto y recuperación
footwork separa carga, extensión y regreso. La extensión llega al máximo al terminar wind y mezcla la
pose anterior al enlazar. La patada recoge la rodilla antes de extenderse. En un agarre confirmado se
aplica un gesto de carga según el tipo. La víctima del agarre físico recibe velocidad enseguida, sin anclaje
continuo a las manos. La grúa y la licuadora sí retienen coordenadas durante un tramo.

animatedPose interpola estados rápidos en 33 ms y otros en 72 ms. El reloj de ataque y el dibujo no son
idénticos. La interpolación y las cajas rectangulares explican por qué no puede garantizarse coincidencia
de extremidad y borde activo en cada cuadro.

Peso. Las pausas nominales incluyen 75 ms para agarre, 54 para varios golpes fuertes, 32 en el caso
común y cero para papeles. La rotación del herido depende del impulso y el derribo tiene trayectoria
propia. Los contactos ligeros seguidos pueden leerse como una sola sacudida.




Observado en Chromium · entrenamiento. Código · fighters.js, footwork.js, combat.js, political-poses.js.                        38
ARGENTINA FIGHTERS                 /   01                                                                       E / LECTURA VISUAL




El espectáculo y la decisión




Mauricio Macri. En práctica se registraron 17 impactos                  Bregman. La multitud arrastró al rival con un único
por una sola K. No se pulsaron 17 órdenes.                              registro de 7 puntos.




Combate libre, Luis Caputo contra Bregman. La cámara                    Combate libre, Karina contra el vendedor de medias.
conserva visibles a ambos en el intercambio.                            Las etiquetas compiten con el contacto cercano.


Qué aporta personalidad
La bicicleta cambia apoyos y mantiene al atacante sobre el vehículo. Adorni repite el recorrido del bolsillo a
la mano. Las nubes de contratos y los objetos de calle se distinguen en forma y trayectoria. En las
acciones políticas se comparte una interpolación de gestos. Las K preparadas comparten cuatro grupos de
acentos corporales. El golpe adversario suele volver al mismo estado hurt, salvo caída o captura.

Renderer.event usa intensidad, color y pausa según el contacto. Los papeles tienen tratamiento ligero.
frameSpecial acerca la vista de forma moderada en ocho tipos de objeto y en la bicicleta, según espacio.
La plaza reacciona visualmente. Los límites físicos, más que los adornos, son lo que condiciona la lucha.

Lectura parcial. La puesta en escena distingue al elenco mejor que sus opciones después de soltar un
objeto. El brillo o una multitud señalan amenaza, pero no dicen qué parte se puede bloquear abajo.
strikeCue distingue aire, impacto y guardia. Solo se validaron eventos de audio, no su mezcla perceptiva.




Chromium · capturas locales. renderer.js, special-poses.js, street-poses.js, political-art.js, festival-art.js, projectile-art.js y
audio.js.                                                                                                                             39
ARGENTINA FIGHTERS                /     01                                                      F / INTELIGENCIA ARTIFICIAL




Una CPU capaz, con prioridades fijas
Rival.step observa la acción visible, los objetos en vuelo, la distancia, el borde y la vida. Usa una intención
durante una demora variable. La probabilidad de equivocarse baja con la dificultad. La continuación de un
acierto propio se consulta antes de la demora ordinaria. No encontré acceso directo a las pulsaciones
futuras del jugador.

 Nivel                   Reacción base            Presión          Guardia          Combo           Error    Victorias ante J

 Fácil                                300 ms           0,50             0,21            0,12         0,17            21 / 156

 Normal                               190 ms           0,68             0,44            0,49       0,065           122 / 156

 Difícil                              115 ms           0,85             0,70            0,80       0,025           144 / 156


Son parámetros, no tasas observadas de éxito. La demora base se multiplica por un factor aleatorio entre
0,85 y 1,27 y puede ajustarse. La prueba de victorias enfrenta siempre un patrón de avance y J, no
personas.


Cómo construye un intercambio
Acercamiento. Fuera de alcance avanza, corre o salta. Una lista de ocho personajes marca preferencia
de distancia. A más de 67 unidades melee elige patada. En corto altera probabilidades según el último
botón y la etapa. Si quedan menos de ocho segundos y gana por más de seis, puede ceder terreno sin
acercarse a la pared.

Castigo. Busca un intento en recuperación sin impacto confirmado a menos de 76 unidades. Responde a
un salto con ascendente y puede contestar un agarre saltando o disputándolo. Una guardia sostenida
invita a barrido, salto o agarre. No calcula una tabla completa de ventaja cuadro por cuadro.

Memoria. Durante 0,91 s reconoce repeticiones, prepara respuesta desde la segunda y puede
comprometerse con una defensa tras la tercera. La memoria se reinicia por round. Todas las técnicas
propias se agrupan bajo art. No aprende tasas de éxito persistentes.

Especiales. Tras una espera inicial de 1,65 a 3,40 s y de dos a cuatro acciones ordinarias iniciadas,
consider decide si gastar o reservar. En 780 aperturas de fairplay no abrió con K. Los 390 cuadros de
recarga fueron simétricos.


   La CPU puede aprovechar una condición que percibe, como apoyo, altura o guardia. Es más débil
   cuando la decisión exige comparar dos posiciones futuras o renunciar a una secuencia ya elegida.




ai.js · observe, consider, melee, specialty, continuation y step / tests/adaptation.mjs y fairplay.mjs                     40
ARGENTINA FIGHTERS             /   01                                                         F / DECISIONES MEDIDAS




Subir la dificultad cambia la elección
Ensayo independiente contra un objetivo inmóvil. Cada dificultad jugó 676 aperturas, 26 por luchador,
hasta 20 s o fin de round. Se registraron órdenes iniciadas e impactos, sin acreditar dos veces la misma
ruta. Esta prueba aísla qué elige hacer la CPU con libertad de ataque.

 Medida                                                                            Fácil         Normal       Difícil

 Acciones iniciadas                                                              14826            16139       16162

 Puños físicos ordinarios                                                         3583             4277        4300

 Patadas físicas ordinarias                                                       4444             4953        4626

 Agarres ordinarios                                                                 258             220         178

 Otras acciones básicas                                                           5125             5165        5664

 Técnicas propias iniciadas                                                         822             676         544

 Técnicas propias con impacto                                                       808             650         519

 K iniciadas                                                                        594             848         850

 K con técnica previa                                                               203             173         137

 Rutas personales completas                                                               2          38           22

 Salidas alternativas acertadas                                                      38             236         271

 De ellas, cierre aéreo                                                              19             110         169


El dato que cambia el diagnóstico
En normal, 848 de 16.139 acciones fueron especiales, un 5,3 %. Explicaron 6.180 de 67.600 puntos, el 9,1
%. La repetición percibida no prueba que K domine el daño. Las animaciones largas y los objetos que
continúan en pantalla pueden volver más notoria su presencia.

Difícil completó 22 rutas personales frente a 38 de normal, pero conectó 271 alternativas frente a 236. En
continuation, una apertura confirmada puede desviarse precisamente al tener éxito la tirada de combo.
Esto explica por qué ser más constante al confirmar no garantiza practicar más el cuarto golpe. La muestra
no aísla por sí sola causalidad.

Una prueba automatizada del proyecto exige que cada CPU inicie una técnica en alguna de varias
partidas. En cambio, la sonda distingue uso, acierto y variante preparada. Un oponente pasivo ofrece
pocas oportunidades de réplica y no permite juzgar defensa.


   Sesgo de medición. Más ataques eficaces también pueden acortar el round. Los totales deben
   leerse junto con el contexto y las oportunidades disponibles.




Sonda externa ai.mjs · 2.028 aperturas, Match.step sin sobrescribir entradas de la CPU.                            41
ARGENTINA FIGHTERS               /   01                                                               F / EQUILIBRIO




Un resultado de IA por luchador
El test del proyecto alterna los puestos en cada pareja y utiliza Rival normal en ambos lados. Cada
personaje jugó 1.200 partidas. La barra representa porcentaje ganado. Los emparejamientos incluyen
estilos muy distintos y ninguna pareja terminó 48 a 0.

 Personaje                                                    Victorias          Porcentaje   0 a 100 %
 Luis Caputo                                                  842                70,2 %
 Policía de la Ciudad                                         740                61,7 %
 Javier Milei                                                 727                60,6 %
 Vendedor de paltas y artesanías                              695                57,9 %
 Mauricio Macri                                               690                57,5 %
 Karina Milei                                                 677                56,4 %
 Patricia Bullrich                                            675                56,2 %
 Guillermo Moreno                                             665                55,4 %
 Cristina Fernández                                           661                55,1 %
 Santiago Caputo                                              640                53,3 %
 Victoria Villarruel                                          630                52,5 %
 Myriam Bregman                                               608                50,7 %
 Lilia Lemoine                                                603                50,2 %
 Martín Lousteau                                              596                49,7 %
 Juan Grabois                                                 592                49,3 %
 Vendedor de medias                                           588                49,0 %
 Máximo Kirchner                                              583                48,6 %
 Axel Kicillof                                                570                47,5 %
 Sandra Pettovello                                            519                43,2 %
 Sergio Massa                                                 512                42,7 %
 Elisa Carrió                                                 501                41,8 %
 Jorge Macri                                                  478                39,8 %
 Alberto Fernández                                            471                39,2 %
 Horacio Rodríguez Larreta                                    467                38,9 %
 Martín Menem                                                 441                36,8 %
 Manuel Adorni                                                429                35,8 %

Extremos. Luis Caputo alcanzó 842 victorias y Adorni 429. Este último quedó 7 a 41 frente al Policía y
también frente al paltero. El criterio de aprobación solo pide que cada lado gane alguna partida.

La diferencia mezcla kit, selección de acciones y emparejamientos. El agente externo que lleva al primer
luchador llama a step sin pasar el reloj. Su valor por defecto es 60. La CPU interna sí recibe el reloj real.
Alternar puestos distribuye ese efecto, pero no convierte la prueba en una medición humana.




tests/combat.mjs · 325 parejas × 48 partidas / ai.js · step / combat.js · step                                   42
ARGENTINA FIGHTERS               /   01                                                                            F / APRENDIZAJE




Qué aprende el jugador
Entrenamiento
Las siete conductas cubren necesidades distintas. Pasivo permite practicar alcance. Guardia alta y baja
aíslan alturas. Responde intenta cubrirse durante 0,33 s tras el inicio de cada acción del jugador y luego se
acerca y patea. Ataca usa una patada a intervalos de 1,65 s si está cerca y disponible. Salta intenta
despegar cada 1,6 s. CPU normal devuelve el control a Rival.

Las pistas duran 0,6 s y comparten el renglón de acción. En el segundo acierto sugieren atrás + U o I. La
ruta de abajo + U solo sugiere el agarre una vez elegida. La lectura de daño ayuda a comparar opciones,
pero no revela cuándo el defensor recuperó el control ni si el golpe siguiente era inevitable.


Desafíos
Los 10 generales comprueban barrida, agarre, patada aérea, antiaéreo, ruta, réplica, bicicleta, cierre con
K, distancia de K y victoria sin K. Las 26 pruebas personales comprueban eventos concretos. Ejemplos
valiosos son acertar la segunda lección de Kicillof, el codo de réplica del Policía y la suelta preparada de
Massa.

No se encontró un desafío que exija discriminar los tres desvíos comunes a partir de una defensa variable.
Repetir un ensayo conocido puede mejorar el tiempo sin mejorar la elección en combate.


Estadísticas y lectura de dominio
Records conserva af.records.v1. Solo se acreditan resultados finales, una vez. La práctica y el abandono
previo se excluyen. Se guardan victorias, derrotas, rachas, mejor serie, tiempo y uso. En desafíos se
separan intentos, éxitos y mejor tiempo. La tabla individual muestra técnicas, series, contras, K, enlaces y
marca personal.

También se guardan air, space, throws, grabs, breaks, defended e interruptions. Un bloqueo parcial de K
suma defensa. Un choque de agarres suma ruptura, mientras que escapar saltando no incrementa ese
campo. Hay recuentos de éxitos, pero falta el número de intentos por movimiento en combate libre.


   Consecuencia. El jugador con más usos acumula más oportunidades. Ni el tiempo de una prueba
   resuelta ni un combo de papeles bastan para inferir que reconoce una apertura, cambia de plan o
   castiga un error.




sessions.js · observe, hint, dummy / challenges.js · checkGoal / mastery.js · verifyArt / records.js y panels.js               43
ARGENTINA FIGHTERS              /   01                                                                G / PRIORIDADES




Qué limita más la experiencia
Orden de importancia para la experiencia repetida. El defecto de orientación tiene una prioridad técnica
propia, aunque no explica por sí solo la semejanza entre los personajes.

 Orden      Causa comprobada                                           Efecto probable sobre el jugador

 01         Elección convergente. Los 26 comparten el                  El jugador transfiere un plan completo al cambiar
            primer U e I, cuatro etapas y las mismas tres              de personaje. Aprende la excepción de abajo + J
            salidas tras dos impactos.                                 y el uso de K antes que un estilo nuevo.

 02         Confirmación ambigua. El reloj del contador                Una cifra grande puede recompensar una sola
            puede seguir activo cuando el rival ya puede               activación. El jugador no sabe si su rival tuvo
            cubrirse. Una K puede aportar numerosos                    una salida.
            contactos.

 03         Compromiso desigual. En 17 de 26 K a                       El objeto sigue dominando la escena mientras el
            distancia 76, el último golpe llegó después del            atacante ya puede elegir otra cosa. Puede
            fin de la acción del dueño.                                generar presión genuina o limitarse a resolver
                                                                       una secuencia sola.

 04         Defensa poco diferenciada. L usa el dueño                  Cambiar de flanco o invertir un proyectil se
            para comprobar orientación. Una amenaza                    traduce sobre todo en posición y tiempo. La
            visualmente baja puede ser bloqueable de pie.              dirección del efecto no siempre crea otra
                                                                       decisión defensiva.

 05         IA y aprendizaje. Las ramas se seleccionan                 Es posible aprobar sin reconocer una alternativa.
            por rasgos y umbrales. Las pruebas valoran                 La IA difícil puede variar salidas y completar
            cumplir una acción predeterminada.                         menos rutas canónicas.

 06         Asimetría localizada. El operativo policial                El jugador puede obtener otra recompensa tras
            produce un contacto más desde la izquierda en              cruzar aun con igual distancia, energía y mando.
            las pruebas centrales.


Lo que la evidencia descarta
No aparece una recarga de CPU más rápida. Tampoco se sostiene que todos los especiales sean
cosméticos o que el motor impida capturas, cambios de lado o cancelaciones. Ya hay pruebas de
ejecución para esos casos. La falta de profundidad se concentra en la frecuencia y distribución de las
decisiones.




Síntesis · mediciones, flujo de Match y observación visual. El orden es una valoración de diseño.                        44
ARGENTINA FIGHTERS               /   01                                             G / R E P R O D U C C I Ó N D E U N D E F E C TO




El operativo cambia con el lado
Condición. Policía contra Milei. Centros en 362 y 438, separación de 76. Solo se pulsa K en el
primer paso, sin dirección. El defensor se queda quieto. Se invierten los centros, las orientaciones y
el puesto de control en ensayos separados. No se cambia ningún atributo.

 Atacante             Puesto                                    Cuadros con contacto                      Daño      Vida final

 Izquierda            Jugador                                   33 · 44 · 58 · 77 · 90                    6,25      93,75

 Derecha              Jugador                                   33 · 44 · 59 · 76                         5,00      95,00

 Izquierda            CPU con entrada fijada                    33 · 44 · 58 · 77 · 90                    6,25      93,75

 Derecha              CPU con entrada fijada                    33 · 44 · 59 · 76                         5,00      95,00



             100 / 100                                        9/9                                            1,25
          semillas con diferencia                       distancias centrales                          diferencia de vida



Qué está demostrado
Con aleatoriedad constante de 0,51, el resultado se repitió a 48, 76, 96, 120, 160, 220, 296, 370 y
460 unidades, centrando cada pareja en 400. En esta cuadrícula de K normales sin dirección fue el
único luchador con diferencias de daño al reflejar el lado. A 76, también se reprodujo en cien pares
de semillas.


Qué sugiere el código
emitShots alterna el sentido horizontal por la paridad del índice de cada objeto. Al reflejar a los
luchadores no refleja el orden de esas entradas. El retroceso sí depende del lado. updateShots
restringe la franja de golpe e impone separación temporal con clearAt. Esta combinación puede
descartar encuentros distintos. El primer cambio observado es el tercer impacto, un cuadro más
tarde.


   Alcance del diagnóstico. Se aisló el efecto del lado frente al puesto de control. No se aisló la
   contribución de cada término desactivándolo. No se ensayaron aquí todas las zonas de esquina,
   variantes preparadas ni direcciones de salida. La diferencia ya justifica una prueba de simetría
   específica antes de interpretar el balance.




projectiles.js · emitShots y updateShots / contact.js · signatureImpact / sondas extra, checks y parity                          45
ARGENTINA FIGHTERS              /   01                                                 H / DESARROLLO POSTERIOR




Qué comprobar en las etapas siguientes
Esta es una propuesta de validación. Ninguna de las siguientes intervenciones se incorporó al juego.

Etapa 2 · Tres estilos en condiciones comparables
Usar exactamente la misma apertura y alternar objetivo quieto, guardia alta, guardia baja, salto tardío y
retirada. Registrar cuándo el atacante cambia de plan. Para Bregman interesa la reacción al bloqueo. Para
Massa, la diferencia entre apoyo, captura y salida. Para Carrió, la predicción de la próxima posición.

Comparar el mismo ensayo por ambos lados, con y sin energía y junto a cada límite. Mantener el daño, los
comandos y los recursos actuales como referencia. Una diferencia de estilo se considera convincente si el
jugador elige una continuación distinta ante el mismo rival y puede explicar por qué.


Etapa 3 · Respuesta rival y aprendizaje
Separar intentos, confirmaciones, acciones bloqueadas, interrupciones y posición obtenida. Medir el primer
cuadro donde se puede defender, el primero donde se puede golpear y el costo de fallar. El caso del
operativo necesita una matriz de espejo independiente de las decisiones de IA.

Probar si la CPU distingue con señales visibles las mismas condiciones que el jugador. Comparar guardia
persistente, retirada variable y cambio deliberado de patrón. En entrenamiento y desafíos, distinguir
realizar un comando de acertar la alternativa correcta frente a dos respuestas posibles.


Etapa 4 · Decidir qué merece extenderse
Solo extrapolar reglas que hayan producido una elección observable y una defensa comprensible.
Contrastar partidas humanas con las mismas pruebas de 60 Hz. Separar el efecto del personaje del efecto
del agente que lo controla. Conservar los resultados actuales como línea de base.

 Criterio de aceptación futuro                                  Señal de fracaso

 La técnica modifica una decisión posterior.                    Solo sube el daño o cambia el objeto.

 La respuesta del defensor depende de una                       La única defensa viable exige conocer el cuadro de
 señal legible.                                                 antemano.

 La CPU elige entre dos planes bajo                             Repite el mismo cierre aunque suelo, guardia o
 condiciones distintas.                                         trayectoria cambien.

 La versión de referencia sigue siendo                          Se pierden cruces, registros, controles o condiciones
 reproducible.                                                  de bloqueo.




Propuesta de diseño · criterios de evaluación, sin implementación.                                                      46
ARGENTINA FIGHTERS                 /   01                                              I / S E L E C C I Ó N D E L P I L O TO




Tres maneras de ganar el intercambio
La prueba más informativa consiste en presentar la misma defensa y observar si los tres jugadores tienen
motivos para elegir respuestas diferentes. La selección cubre contacto, posición y tiempo.


                      Myriam Bregman · Leer la guardia
                      Su palma ya distingue bloqueo y golpe limpio. La onda de J permite iniciar presión y la
                      multitud transforma un acierto en avance. Es la mejor base para estudiar si defenderse
                      ante ella exige cambiar de postura.
Límite. El barrido condicional hoy sale solo. Hipótesis. Explorar la decisión entre prolongar la presión ante
contacto limpio y explotar un cambio de guardia. La carga final y K darían valor a ganar terreno. La
sensación buscada es obligar al contrario a revelar su defensa.


                      Sergio Massa · Elegir dónde soltar
                      La técnica ya toma al rival apoyado incluso en guardia. La licuadora se puede bloquear y,
                      preparada hacia atrás, lo deja cerca. Es posible distinguir un plan de agarre de otro de
                      ocupación cercana.
Límite. Cuando la captura se resuelve sola, el margen de decisión queda en el inicio. Hipótesis.
Contrastar golpe al cuerpo y agarre con atracción, espera y expulsión. El resultado valioso sería elegir qué
lado del espacio mantener, con riesgo real ante salto o ruptura.



                      Elisa Carrió · Leer el desplazamiento
                      La carpeta recorre un arco, la técnica identifica al rival que despega y K adquiere blancos
                      sucesivos. Permite estudiar cómo se gana a distancia sin depender de tirar más objetos.

Límite. El cálculo automático hace parte de la lectura. Hipótesis. Contrastar la intercepción y separación
con el regreso del último rayo preparado. Una combinación propia debería premiar haber anticipado la
retirada o el salto. La sensación buscada es acertar dónde estará el rival.


   Por qué esos tres. Luis Caputo ya ofrece una excelente referencia para frenar una embestida.
   Jorge Macri comparte captura con Massa y Máximo comparte arrastre con Bregman. Mantenerlos
   como comparadores permite evaluar tres preguntas diferentes sin duplicar el piloto.




Hipótesis · signatures.js, routes.js, political-moves.js, festival-moves.js y ai.js.                                     47
ARGENTINA FIGHTERS             /   01                                                                     J / M A PA T É C N I C O




Dónde se decide cada comportamiento
Rutas relativas a dist/js salvo indicación. La última columna delimita el lugar que tendría sentido examinar
en una etapa futura. No se modificó ninguno de estos archivos.

 Módulo                                  Responsabilidad verificada                     Interés posterior

 input.js · scene.js                     Controls.sample, cola de eventos y             Preservar captura de la dirección y
                                         bucle fijo de Plaza.                           equivalencia táctil.

 combat.js                               buffer, Match.attack, control, strike, hit,    Distinguir confirmación, bloqueo,
                                         interrupt y step.                              tiempo de control y continuidad del
                                                                                        contador.

 movement.js · rules.js                  resolveBodies, gravity, body,                  Vigilar cambios de lado, alcance y
                                         weaponBox, swept y charge.                     simetría de medidores.

 techniques.js · routes.js               styles, technique, branchImpact y              Separar elección de botones y
                                         endRoute.                                      resultado posicional.

 signatures.js · contact.js              prepare, windup, afterArt, nextBeat,           Probar respuesta a guardia, apoyo,
                                         contact y signatureImpact.                     distancia y elevación.

 political-roster.js · expansion.js      Valores heredados, excepciones de              Rastrear la procedencia de los 18
                                         tiempo y registro de elenco.                   relojes comunes.

 projectiles.js                          emitShots, updateShots, choques y              Reproducir la diferencia en espejo
                                         zona de mercadería.                            sin confundir dueño y dirección.

 political-moves.js · festival-          cast, ride, truck, festivalStrike y            Verificar el instante de fijación y el
 moves.js                                advanceFestival.                               destino tras capturas.

 ai.js                                   Rival.observe, consider, melee,                Medir alternativas elegidas y
                                         specialty, continuation y step.                amenazas ignoradas.

 sessions.js · challenges.js ·           Session.observe, dummy, checkGoal y            Validar respuestas reales, no solo
 mastery.js                              verifyArt.                                     acciones iniciadas.

 records.js · panels.js · ui.js          Records.save, report, monitor y hud.           Distinguir historial, indicadores
                                                                                        visibles y campos internos.

 fighters.js · footwork.js ·             animatedPose, footwork, specialPose,           Observar sincronía, conservar
 módulos de poses, arte,                 frameSpecial, Renderer.event y                 diseño y no usar el dibujo como
 renderer.js y audio.js                  strikeCue.                                     prueba de impacto.



   Las pruebas más relevantes para el piloto son branches, melee, jump, mastery, specials, fairplay,
   sessions y adaptation. Ninguna de ellas sustituye una comparación de decisiones humanas.




Base verificada · Argentina_Fighters_Proyecto_Completo.zip · revisión local 4087d056.                                            48
ARGENTINA FIGHTERS             /   01                                       ANEXO / REPRODUCIBILIDAD




Cómo interpretar las cifras
Aislamiento y ejecución
El proyecto se extrajo a una carpeta de trabajo separada. Se comparó dist con el árbol del sitio local. Se
ejecutó npm test sin instalar dependencias ni volver a construir. El comando terminó con código 0. Los
avisos de configuración del proxy de npm y versión disponible no fueron fallos de prueba. Los ensayos
analíticos son externos. Ninguna modificación se aplicó al proyecto.


Protocolo de las fichas
Se inicia Match en fase fight, sin introducción. Posiciones centradas en 400, paso 1/60, azar constante
0,51 para aislar el efecto de las condiciones. Defensor Milei salvo cuando ataca Milei, que enfrenta a
Cristina. La guardia y el retroceso pueden variar con el defensor. La dirección predeterminada es hacia la
derecha.

Las series se ejecutan a 48 unidades. Se mantiene adelante al emitir cada golpe de la ruta y se solicita el
siguiente en el primer paso tras la confirmación. La espera tardía se mide desde el contacto, incluido el
tiempo de pausa. El ensayo de K usa el botón solo. Guardia sostenida comienza en el primer paso. La
guardia justa se programa dos pasos antes del primer contacto de referencia. Retirada significa caminar
desde el inicio. Cada condición es una simulación distinta.


Conjunto de contraste
En tests/combat.mjs se alternan puestos y se usa un generador de semillas compartido por ambos
agentes. Se comprueban finalización y victorias para ambos contendientes. El control de cien semillas
independientes por pareja de lados usa semilla inicial 3.571 × índice y la misma secuencia en cada reflejo.
La sonda de IA emplea el emparejamiento circular documentado en el anexo de datos.

El navegador abrió la copia estática local mediante HTTP. Se inspeccionaron imágenes de siete
entrenamientos y dos intercambios de combate libre. No se atribuye a cada uno de los 26 una inspección
visual. Los ensayos de los demás son de motor, revisión de código y pruebas de dibujo automatizadas.


Identificación de la referencia
SHA-256 del ZIP completo del proyecto
74719382506f293555254449ec934a41790a0fb009deae54ea170c2c79ad96c6


   La auditoría termina en el diagnóstico y en la selección de candidatos. No existe una versión piloto
   ni se alteraron el sitio o las descargas.




Fin de etapa 1 · 13 de diciembre de 2026.                                                                    49
