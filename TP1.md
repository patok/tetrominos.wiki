Desarrollo de una aplicación para móviles con Android (https://developer.android.com/).

Basado en el proyecto de juego https://github.com/patok/tetrominos en su versión [2022_tp1](https://github.com/patok/tetrominos/releases/tag/2022_tp1), implementar utilizando el API estándar de Android. Sincronice desde el repositorio oficial el código base del TP1, analice los cambios introducidos y realice los siguientes puntos:

1. Provea un icono para la aplicación para reemplazar el actual robot blanco de fondo verde en el Home del dispositivo, tal cual lo hecho en el TP0-pto 3.
1. Utilice un fondo con imagen tipo mosaico para el ConstraintLayout, tal cual lo hecho en el TP0-pto 4.
1. Completar el **GameOverDialog** para reiniciar el juego desde el botón de reinicio.
1. Almacenar el **puntaje máximo** del jugador en las preferencias (SharedPreferences) de la GameMainActivity, y a su vez agregar en **GameOverDialog** un mensaje informado cuando el puntaje supere el valor máximo almacenado.
1. Diseñe un layout para una nueva **StartupActivity** que sirva de pantalla de bienvenida al juego, y permita seleccionar distintas dificultades: fácil, media, difícil. Provea un fondo de presentación del juego, y botones para seleccionar c/ dificultad.
1. Implemente en la nueva **StartupActivity** del punto anterior, las llamadas a la GameMainActivity para que inicie en el nivel correspondiente a cada botón. Determine valores convenientes para los niveles de dificultad: fácil, medio, difícil. 
1. (opcional) Proponga distintos gestos táctiles para controlar el movimiento (izquierda, abajo, derecha, rotación horaria, antihoraria, caida libre).
1. (opcional) Sugiera de que manera implementar un "Hall of fame" de jugadores (mejores puntajes).

### Referencias

* [Guia de shared preferences](https://developer.android.com/training/data-storage/shared-preferences)
* [Utilizando diálogos de alerta.](https://developer.android.com/develop/ui/views/components/dialogs#AlertDialog)
* [Usando ViewModel](https://developer.android.com/topic/libraries/architecture/viewmodel)
* [Usando LiveData c/ Observer](https://developer.android.com/topic/libraries/architecture/livedata)

Fecha limite de entrega: 3/11.