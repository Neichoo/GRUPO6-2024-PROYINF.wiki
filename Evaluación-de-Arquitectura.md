## Primer Concern: Seguridad y Control de Acceso
Este concern aborda principalmente el tema de la seguridad del sistema, tanto en términos de autenticación y autorización como en la protección y disponibilidad de los distintos módulos que se tienen (usuario lector, bibliotecólogos(as) o equipoU3I) ante accesos no autorizados que puedan comprometer su correcto funcionamiento. 

### Decisiones de arquitectura
Para gestionar esto, se ha decidido implementar una autenticación basada en roles, que fueron mencionados anteriormente, entonces se tienen las vistas y páginas protegidas mediante una verificación del tipo de usuario, para saber si ese usuario en concreto debería estar en ese sector de la página o no. También se realiza un almacenamiento seguro de credenciales (mediante hash).
### Análisis ATAM

**Fortalezas:**
Estas decisiones cumplen con los requisitos básicos de seguridad mencionados por el cliente y ayudan a limitar el acceso únicamente a los usuarios que lo necesitan.
**Debilidades / Riesgos:**
Aún falta incorporar cifrado de datos en tránsito (por ejemplo, HTTPS) y no se han contemplado mecanismos de auditoría para registrar accesos.
**Trade-offs:**
Se debe considerar el equilibrio entre seguridad y usabilidad, por ejemplo, la implementación de una autenticación robusta como la verificación en dos pasos (2FA) puede dificultar el acceso para usuarios rurales o con baja alfabetización digital.
### Mejoras Propuestas
Se recomienda implementar HTTPS y loging de auditoría para rastrear accesos, además de usar 2FA, para tener bien resguardada la cuenta, al menos para los empleados.
---
## Segundo Concern: Mantenibilidad del sistema
Este aspecto está enfocado en facilitar la realización de modificaciones de forma frecuente y en mantener la disponibilidad del sistema, especialmente ante posibles fallos o pérdidas de datos.
 
### Decisiones de arquitectura
Implementar un sistema de copias de seguridad automáticas y se utilizar repositorios temporales para datos no estructurados (Como lo menciona el cliente).

### Análisis ATAM

**Fortalezas:** Las copias de seguridad automáticas ayudan a reducir el riesgo de pérdida de información.

**Debilidades / Riesgos:** No se especifica con qué frecuencia se sincronizan los datos con fuentes externas (como datos meteorológicos). También podría acumularse deuda técnica si los datos temporales no se migran a una base de datos estructurada, es decir, que se intercambia la facilidad de la solución por plantear una a largo plazo, que aporte a la escalabilidad del proyecto.

**Trade-offs:** Aquí también se presenta un equilibrio: sincronizar datos en tiempo real garantiza consistencia, pero puede afectar el rendimiento. 

### Mejoras Propuestas
Definir un cronograma de sincronización (por ejemplo, mensual para datos históricos y diario para alertas climáticas) y migrar a una base de datos estructurada (como PostgreSQL) para facilitar el mantenimiento a largo plazo.
---
## Tercer concern: Distribución multiplataforma
**Explicación e impacto:**
 Se trata de garantizar la interoperabilidad entre distintos formatos (PDF, HTML, Json) y mantener la coherencia visual del contenido en todas las plataformas.
### Decisiones de arquitectura
 Se ha optado por un enfoque de servicios independientes para cada formato, tal como se sugiere en la presentación (PPT).
### Análisis ATAM
**Fortalezas:**
 La modularidad facilita la incorporación de nuevos formatos en el futuro (por ejemplo, RSS).
**Debilidades / Riesgos:**
Existe el riesgo de duplicar código si cada servicio implementa lógicas similares (como la generación de gráficos). También podría haber inconsistencias visuales si no se utiliza un sistema de plantillas unificado.
**Trade-offs:**
Aquí el reto es equilibrar la flexibilidad con la complejidad de mantenimiento. Los servicios independientes permiten mayor libertad, pero podrían volver el sistema más difícil de mantener.
### Mejoras Propuestas
Se recomienda implementar un motor de plantillas unificado (por ejemplo, Jinja2 para HTML/PDF) y considerar una arquitectura orientada a eventos (como Kafka) para gestionar notificaciones en redes sociales y correo electrónico.
---