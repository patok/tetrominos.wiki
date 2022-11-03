Desarrollo de una aplicación para móviles con Android (https://developer.android.com/).

Basado en el proyecto de juego https://github.com/patok/tetrominos en su versión [2022_tp2](https://github.com/patok/tetrominos/releases/tag/2022_tp2), implementar utilizando el API estándar de Android. Sincronice desde el repositorio oficial el código base del TP2, analice los cambios introducidos y realice los siguientes puntos:

1. Sincronice los cambios desde el repositorio del TP2, y mergee el código correspondiente a los puntos TP1-pto 1 y 2, de manera de conservar lo hecho para el icono de lanzamiento de la app, el fondo tipo mosaico del juego. Hágalo lo propio con los cambios del TP1-pto 5 y 6, de forma de conservar también la pantalla de inicio, y la selección del nivel de dificultad. **No mergee los cambios alrededor del GameOverDialog** ( del TP1-pto 3 y 4), dado que se provee una nueva versión del GameOverDialog.
1. En el código del **GestureDetector**, que se encarga de la detección de distintos gestos; está actualmente funcionando para los siguientes movimientos: desplazamiento(arrastre) del dedo hacia la derecha p/ girar la pieza en sentido horario; desplazamiento del dedo hacia la izquierda p/ girar la pieza en sentido antihorario; y desplazamiento hacia abajo p/ que la pieza caiga. Implemente la detección para el toque con un dedo en la mitad derecha e izquierda de la pantalla para mover la pieza hacia la derecha y la izquierda respectivamente.
1. En la nueva **HallOfFameActivity**, que se encarga de mostrar los puntajes máximos de los usuarios (almacenados en BBDD sqlite3 local), se pide mejorar su layout para proveer: **título** de la ventana en la parte superior encima de la lista de puntajes; en la parte inferior de la ventana, debajo de la lista, sendos botones para **Salir** y **Reiniciar**. Implementar los manejadores de eventos de estos botones de modo que la funcionalidad quede completa.
1. Cuando se detecta un nuevo puntaje alto, o sea dentro del top 10 de puntajes, en el diálogo GameOverDialog se pide al usuario que ingrese su nombre. Almacene el último nombre de jugador ingresado en las SharedPreferences, y preséntelo en el diálogo como valor por defecto, de manera que pueda reutilizar el ingresado previamente si así lo desea (el puntaje máximo no se necesita almacenar en las preferencias, sólo el nombre o alias del jugador).
1. Codificar en el handler del botón del GameOverDialog la inserción del nuevo puntaje y el nombre de usuario en la bbdd (tip: emplear el objeto repo disponble en el HighScoreHelper).
1. (opcional) Proponga una manera para obtener distintos fondos del juego según el nivel de juego.
1. (opcional) Qué música o banda sonora, y que efectos (mas cortos y asociados a eventos) sugiere para el juego?

### Referencias

* [Creando listas dinámicas con RecyclerView](https://developer.android.com/develop/ui/views/layout/recyclerview)
* [Guia de shared preferences](https://developer.android.com/training/data-storage/shared-preferences)
* [Customizando diálogos de alerta](https://developer.android.com/develop/ui/views/components/dialogs#CustomLayout)
* [Detectando gestos comunes](https://developer.android.com/develop/ui/views/touch-and-input/gestures/detector)
* [Cómo guardar datos en bbdd local con Room](https://developer.android.com/training/data-storage/room)

Fecha limite de entrega: 17/11.