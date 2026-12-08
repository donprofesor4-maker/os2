# OS2

Escritorio educativo para segundo de primaria.

- Normal: 20 misiones de mouse, imágenes, carpetas, notas y una diapositiva.
- Avanzado: 30 misiones de organización, copiar y cortar, frases cortas y tres diapositivas.
- Barra de tareas, menú Inicio, globitos con instrucciones, tolerancia ortográfica y reinicio por modo.

Las actividades y los archivos se simulan en el navegador. Al escribir el mismo nombre en este navegador se recupera su práctica.


## Puntos - Segundo

Acceso de un clic desde el escritorio a `actividades/puntos/`. Adaptación del juego de OS1, con los diez dibujos originales y 265 puntos en total. La dificultad adicional está en las series numéricas y el uso de los botones, manteniendo los contornos conocidos:

- Dibujos 1-2: números consecutivos (1, 2, 3...), botón izquierdo.
- Dibujos 3-4: impares (1, 3, 5...), botón derecho.
- Dibujos 5-7: de tres en tres (3, 6, 9...), alternando izquierdo y derecho.
- Dibujos 8-10: de cuatro en cuatro (4, 8, 12...), alternando izquierdo y derecho.

El mouse guía se ve desde el primer punto y en todos los dibujos y modos. El botón que deben pulsar se ilumina con su LED: verde a la izquierda y morado a la derecha. El texto también identifica el botón, sin depender solo del color. La guía cambia después de cada punto correcto. Los errores de número o de botón no avanzan el dibujo; no hay temporizador.

Mantiene los modos Explorador (ayuda visual), Investigador y Experto. El sonido empieza apagado. Teclado: Enter o espacio para izquierdo, Mayús+Enter o Mayús+espacio para derecho. El progreso usa `os2-puntos-v1`, separado del juego de OS1. Se conserva por alumno en este navegador y se envía al registro privado del profesor. El evento `os2-puntos:completed` incluye serie, números inicial/final, intentos y errores de la partida.

Pruebas: `node tests/puntos.cjs` comprueba los 265 puntos, series, LED, ambos botones, alternancia, teclado, errores sin avance, desbloqueos, reinicio y almacenamiento independiente.


## Gimnasio del mouse

Botón de un clic en el escritorio principal: `actividades/gimnasio-mouse/`. Incluye dos juegos de seis niveles cada uno:

- **Arrastrar y soltar:** 24 entregas en total. Sujetar un útil con el botón izquierdo, moverlo y soltarlo por completo dentro de su casilla. Un clic solo no acredita; las casillas se reducen gradualmente. Los errores devuelven el útil a su posición para reintentar.
- **Caminos con el mouse:** rutas progresivamente más estrechas, con segmentos rectos y diagonales. Clic en Salida, mover sin mantener pulsado y confirmar Meta. Se deben alcanzar las paradas en orden; los segmentos entre eventos del mouse también se comprueban para impedir atajos. Al salir, Reanudar conserva la última parada.

Mouse guía con LED desde el inicio. Durante el arrastre indica mantener el izquierdo; durante el recorrido señala mover sin pulsar. No hay temporizador. Progreso, fecha, intentos y errores de cada nivel completado se conservan en este navegador mediante `os2-gimnasio-mouse-v1`. La reanudación entre equipos queda pendiente; el profesor recibe el registro centralizado. El evento local `os2-mouse:completed` contiene el resultado; además alimenta el registro privado del profesor. Los caminos están pensados para mouse o trackpad.

Pruebas: `node tests/gimnasio-mouse.cjs`. Se verificaron también arrastres reales en navegador, rechazo de clics sin movimiento, recorrido, recuperación desde una parada y confirmación de meta. Puntos y las actividades anteriores de OS2 se conservan.

## Registro automático por nombre

Bienvenida OS2 con nombre y apellido. Avance separado para los modos normal y avanzado, Puntos, Gimnasio del mouse y los tres niveles de Detectives. El botón Cambiar alumno cambia la identidad sin mezclar sus partidas. Los registros se envían mediante la implementación existente de Apps Script a las pestañas privadas OS2_Resumen, OS2_Avance, OS2_Accesos y OS2_Envios. Las claves anteriores sin nombre se conservan intactas. El guardado pendiente se reintenta al recuperar conexión.

## Nuevos juegos en botones independientes

Puntos 2 ofrece diez dibujos nuevos con 330 puntos, con las series y el mouse guía del juego anterior. Gimnasio del mouse 2 contiene doce niveles de arrastre (53 entregas) y doce rutas. Fases de la Luna tiene doce retos para reconocer las cuatro fases principales, distinguir las ocho fases y ordenar el ciclo; incluye guía, pistas, sonido opcional apagado y estrellas. Contenido astronómico contrastado con NASA Space Place y NASA Moon Phases.

Los juegos anteriores no se reemplazan. Los nuevos avances usan actividades separadas: puntos-2, gimnasio-2 y luna.


## Pixel Luna

Botón independiente en `actividades/pixel-luna/`. 24 retos: ocho fases con plantilla en 12 × 12, ocho sin plantilla en 16 × 16 y ocho expertas en 24 × 24. Lápiz por arrastre o teclado, relleno conectado, borrar, deshacer/rehacer, comprobación al 95 % y cinco pistas de casillas. Galería con las ocho fases y exportación PNG individual o lámina completa de 1600 × 1040. Estudio libre de seis colores.

Los dibujos y retos se guardan por nombre en este navegador mediante la actividad independiente `pixel-luna`. El servidor admite la actividad independiente pixel-luna con 24 retos. Se envía el estado completo: dibujos en curso, colección de ocho fases, estudio libre, intentos, errores y retos acreditados. Al volver a abrir Pixel Luna, también se envía el avance local anterior. No cambia el registro de los otros juegos ni su progreso.

Pruebas: `node tests/pixel-luna.cjs`; prueba real en navegador de arrastres, corrección al 93 %, final al 100 %, estrella, desbloqueo y recuperación tras recargar.

## Confirmación al regresar al escritorio

La sesión de la pestaña se conserva al navegar entre OS2 y sus actividades. Al regresar al escritorio se pregunta «¿Eres [nombre]?»: Sí continúa con la misma identidad y progreso; No abre el formulario para otro alumno. El primer ingreso sigue pidiendo nombre. También se comprueba al restaurar la página con Atrás. Cambiar alumno permite escribir otra identidad sin borrar prácticas. Prueba: `node tests/identidad.cjs`.
