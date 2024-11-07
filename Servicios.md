**SERVICIOS**

**API: Google Analytics Data API(GA4)**

**0. Resumen:**
 
¿Qué es Google Analytics? “Google Analytics es una plataforma de análisis web que permite a los propietarios de sitios web y aplicaciones móviles recopilar, analizar e interpretar datos sobre el comportamiento de los usuarios que visitan sus sitios o interactúan con sus aplicaciones”. 
En base a esto se configura lo que sería la API de datos de Google Analytics, que nos brinda acceso a los datos de informes del mismo Google y a distintos beneficios, entre los cuales se encuentran: La cantidad de usuarios activos por día, la cantidad de usuarios activos por zonas geográficas, automatización de la creación de informes e integración de datos con otras aplicaciones.  

**1. Entradas y Salidas**

Entradas: 
Solicitud de reporte (en formato JSON):
* viewId: ID de vista de Google Analytics.
* dateRanges: Periodo de fechas que quieres consultar.
* metrics: Métricas a consultar (por ejemplo, ga:sessions, ga:pageviews).
* dimensions: Cómo agrupar los datos (por ejemplo, ga:country, ga:browser).
* filters: Opcionalmente, puedes aplicar filtros para limitar los resultados.
Salidas: 
* JSON con los datos solicitados:
     * columnHeader: Información sobre las dimensiones y métricas.
     * data:
         * rows: Los datos devueltos en función de las dimensiones solicitadas.
         * totals: El total de las métricas consultadas.

**2. URI (Uniform Resource Identifier)**

Un ejemplo de URI de la API seria el siguiente:
[https://analyticsdata.googleapis.com/v1beta/properties/{propertyId}:runReport]
donde {propertyId} es el ID unico de la propiedad de Google Analytics de la que se desea obtener datos. En nuestro caso, registrariamos nuestra pagina web en Google Analyticis, proporcionariamos un nombre de Stream y Google mismo nos brindaria una ID para la pagina en cuestion, solo haria falta activarla desde el mismo codigo de la web.

**3. Verbos HTTP**

* GET: Obtener Datos
Descripción: _El verbo GET se utiliza para recuperar datos del servidor. En el caso de Google Analytics, se utiliza para consultar informes de datos, metadatos y detalles de las propiedades de la cuenta de Analytics_.
Usos comunes:
Consultar informes: Obtener métricas y dimensiones de los informes de Google Analytics (por ejemplo, sesiones, usuarios, fuentes de tráfico).
Obtener metadatos: Consultar información sobre las vistas de Google Analytics (por ejemplo, los datos de una propiedad o la configuración de una cuenta).

* POST: Enviar Datos o Crear Recursos
Descripción: _El verbo POST se usa para enviar datos al servidor. Este verbo es utilizado cuando necesitas enviar una solicitud que requiere un cuerpo de datos o para crear nuevos recursos en el servidor_.
Usos comunes:
Enviar solicitudes para generar informes personalizados: Al usar la Google Analytics Reporting API, una consulta de datos se envía usando POST, ya que el cuerpo de la solicitud contiene los parámetros detallados de la consulta (por ejemplo, qué métricas, dimensiones y fechas se desean consultar).
Crear nuevos recursos: En algunos casos, también se puede usar POST para crear nuevos recursos, aunque en el caso de Google Analytics no es común crear nuevos informes mediante esta API.

* DELETE: Eliminar Recursos
Descripción: _El verbo DELETE se usa para eliminar un recurso existente en el servidor_.
Usos comunes:
Eliminar una propiedad o vista de Google Analytics.
Eliminar filtros o configuraciones específicas de una cuenta o vista.


| Verbo HTTP | Descripción | Usos Comunes |
|------------|-------------|--------------|
| GET        | Recuperar datos del servidor. | Obtener informes de datos, obtener metadatos, consultar configuraciones. |
| POST       | Enviar datos al servidor, crear recursos, enviar solicitudes con un cuerpo de datos. | Enviar consultas de datos, obtener informes personalizados. |
| PUT        | Actualizar recursos existentes en el servidor. | Actualizar configuraciones, cambiar propiedades. |
| DELETE     | Eliminar recursos del servidor. | Eliminar vistas, propiedades o configuraciones de la cuenta. |
| PATCH      | Actualizar parcialmente recursos, modificando solo ciertos campos. | Actualizar parcialmente configuraciones de la cuenta o propiedad. |


**4. Codigos de Respuesta HTTP**

**2xx (Éxito):**
* 200 OK: La solicitud fue exitosa.
* 201 Created: El recurso se creó exitosamente.
* 204 No Content: La solicitud fue exitosa, pero no hay contenido que devolver.

**4xx (Errores del Cliente):**

* 400 Bad Request: Solicitud malformada o incorrecta.
* 401 Unauthorized: No se proporcionó un token de acceso o es incorrecto.
* 403 Forbidden: El acceso está prohibido para el usuario autenticado.
* 404 Not Found: El recurso solicitado no se encuentra.
* 405 Method Not Allowed: Método HTTP no permitido.
* 409 Conflict: Conflicto con el estado actual del recurso.
* 410 Gone: El recurso solicitado ya no está disponible.

**5xx (Errores del Servidor):**

* 500 Internal Server Error: Error interno en el servidor.
* 502 Bad Gateway: Respuesta inválida de un servidor backend.
* 503 Service Unavailable: El servidor no está disponible temporalmente.
* 504 Gateway Timeout: El servidor no respondió a tiempo.

