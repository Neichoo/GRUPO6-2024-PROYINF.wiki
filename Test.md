# Casos de prueba en base a la HU 7 y HU 9

## basado en la HU 7

|                          | input | output| contexto |
|--------------------|-----|----------------|---------------------------------|
|Creación de usuarios con el mismo correo para 2 usuarios distintos | Usuario 1= existinguser, test@example.com, test123. Usuario 2= existinguser, test2@example.com, test456.| true y el print ("Error de integridad: UNIQUE constraint failed: auth_user.username")| se crean 2 usuarios con el mismo nombre y contraseña pero utilizando diferente correo para ver si el sistema acepta o rechaza, donde el sistema mostro que no permite la creación de 2 usuarios con el mismo nombre|
|Creación de usuarios con distinto mismo correo para 2 usuarios igual nombre | Usuario 1= usuario1, test@example.com, password123. Usuario 2= usuario2, test@example.com, password456.| true (no mostro el print ("El sistema está configurado para emails únicos"))| se crean 2 usuarios con diferente nombre y contraseña pero utilizando el mismo correo para ver si el sistema acepta o rechaza, donde el sistema mostro que si lo permite|

## basado en la HU 9
|                          | input | output| contexto |
|--------------------|-----|----------------|---------------------------------|
|Suscripción a temas de los boletines| Usuario= lector1, P@ssw0rd123. Equipo_U3I= u3i_user, u3i_pass, crea tag = Tecnología| true | Se crea un empleado del Equipo U3I el cual ingresa un tag a la pagina, donde el usuario creado se suscribe y pregunta si el usuario se pudo suscribir correctamente a la tag o no y el test dio que si se pudo (true)|
|De suscribirse a temas de los boletines  | Usuario= lector1, P@ssw0rd123. Equipo_U3I= u3i_user, u3i_pass, crea tag = Tecnología| False | Se crea un empleado del Equipo U3I el cual ingresa un tag a la pagina, donde el usuario ya creado y suscrito lo des inscribimos de la tag y pregunta si el usuario sigue suscrito a la tag o no y el test dio que no existe esa tag (False)|

## Resultado
![image](https://github.com/user-attachments/assets/b64c61a1-545e-42b9-8f5d-18ef725e3b84)

