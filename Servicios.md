SERVICIOS
Para este proyecto vamos a utilizar la API Google Analytics, la cual nos va a ayudar a implementar la HU4 con respecto al análisis de datos.

# Instrucciones de uso
- **Habilitar la API**: Se debe crear un proyecto en Google Cloud Platform y habilitar la API de Google Analytics, obteniendo las credenciales necesarias  en un archivo `credentials.json`. 
- **Agrega una cuenta de servicio a la propiedad de Google Analytics**: Con las credenciales del archivo `credentials.json`, se busca el campo `client_email`. Este correo se usa para agregar un usuario a la API de Google Analytics
- **Configura la autenticación**: Establecer Variable de entorno GOOGLE_APPLICATION_CREDENTIALS, el cliente de la API usará el valor de esta variable para buscar la cuenta de servicio clave JSON.
- **Instala la biblioteca cliente**: Ejecutar `pip install google-analytics-data` para poder hacer uso de la API.

# Usos
- Esta API nos permitirá tener las estadísticas del comportamiento de los usuarios que visualicen los boletines, lo que proporcionará realizar análisis avanzados acerca del impacto de cada boletín en relación al grado de la interacción con los lectores.
- Google Analytics también automatiza la generación de informes en intervalos específicos, lo que es útil para análisis recurrentes a lo largo del tiempo sin necesidad de pedirlo directamente. 
- Finalmente, esta API permite la recuperación de datos de propiedades de google analytics, lo que significa que se tendrá acceso a métricas como el número de visitas, tasa de rebote (cuando un usuario accede a la pagina, pero no realiza ninguna interacción y luego se va), páginas vistas, etc. Además, permite filtrar los datos según características específicas, como lo es la ubicación geográfica y el tipo de dispositivo.
- La API genera las estadísticas las cuales con un código de python podemos hacer llegar al correo del administrador de manera automática de esa manera no es necesario acceder a la web para ver las estadísticas.

# Conclusión
- Esto nos ayuda con la velocidad de las visualizaciones de las estadísticas
- Facilitar el uso de las estadísticas.

**En conclusión**, esta API ayudará al equipo U3I con las estadísticas de interacción, lo que es importante para establecer el foco de los boletines y como son presentados a los lectores. Además, también se proporcionarán datos duros acerca de qué tan atractiva es la página para el usuario promedio y cómo este interactúa con ella, permitiendo así mejorar la calidad de los servicios que ofrece VIGIFIA.
