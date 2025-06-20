**Nuevas estimaciones**
![imagen](https://github.com/user-attachments/assets/8c3371cf-d904-4929-a87f-28f690681f11)

Las estimaciones fueron realizadas nuevamente con la escala Fibonacci.

**¿Porque no se cambio la escala?**

Para poder tener una comparación más exacta con las Story Points anteriores. Además, genera como una especie de “re evaluación” del trabajo realizado. 

**¿Cuales fueron los cambios en las estimaciones y porque?**

Los cambios fueron: HU07, HU10, HU11; quienes pasaron de tener un Score de 5 a uno de 3. En el caso de la HU08, cambio de 21 a 13 y la HU09 de 8 a 3. 
Una explicación general para justificar los cambios en las estimaciones es que no teníamos los conocimientos técnicos y especulamos en terreno desconocido para nosotros, pero cuando lo implementamos directamente, no resultó ser una tarea tan compleja como nos parecía antes.

**Análisis completo de la precisión de la estimación de las HU´s**

La verdad es que nuestras estimaciones no estuvieron muy alejadas de la realidad, a excepción de la HU08, que fue más sencilla de lo que se pensó con anterioridad, ya que primero se “scouteo” la API a usar, que fue TinyCloud, y implementación en la página fue bastante sencilla, al igual que su personalización y edición, ya que solo se necesitaba modificar el Html para generar y personalizar la plantilla del boletín. También sucedió algo parecido con la HU09. Primero se pensó la ubicación de las suscripciones (notificaciones), donde tomamos como referencia esta página: https://osu.ppy.sh/ , para hacer el dashboard. Dividimos la pantalla en 2 partes, a la izquierda los últimos boletines (últimos 7 días) y a la derecha todo a lo que se podía suscribir. Lo más difícil fue el diseño en css de lo implementado y linkear el tema del boletín al usuario. El usuario se quedó con el atributo de preferencias tags, que son los tags de los boletines. Pero esto fue mucho menos de lo que esperábamos. La HUO7 fue más sencilla de lo esperado ya que creímos que se debía modificar muchas cosas del login y del usuario, lo que no fue tan así, ya que solamente reutilizamos el login, implementamos un sing-up y le agregamos un correo de autenticación para un mejor registro, lo que tomó menos esfuerzo de lo esperado. 
