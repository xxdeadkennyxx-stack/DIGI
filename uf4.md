## EC4.1 ¿IaaS, PaaS o SaaS? (b)

Clasifica los siguientes servicios reales como **IaaS**, **PaaS** o **SaaS**:

| # | Servicio | IaaS | PaaS | SaaS |
| :---: | :--- | :---: | :---: | :---: |
| 1 | Amazon EC2 | X | | |
| 2 | Google Workspace (Gmail, Docs) | | | X |
| 3 | Heroku (desplegar una web) | | X | |
| 4 | GitHub | | | X |
| 5 | Salesforce | | | X |
| 6 | Azure Virtual Machines | X | | |
| 7 | Microsoft 365 | | | X |
| 8 | Google App Engine | | X | |


## EC4.2 Modelos de despliegue (b)

Distingue entre **cloud pública**, **privada**, **híbrida**, **comunitaria** y **multi-cloud**. Para cada uno de estos escenarios, marca el modelo que mejor se ajusta:

| Escenario | Modelo |
| :--- | :---: |
| Una pyme TIC de 10 personas contrata Google Workspace. | **Cloud pública** |
| Una consultoría IT aloja una aplicación en AWS para un cliente bancario europeo que obliga a mantener todos los datos en la UE. | **Cloud privada** |
| Varios hospitales públicos catalanes comparten una plataforma de gestión de pruebas médicas. | **Cloud comunitaria** |
| Una empresa de SaaS distribuye su servicio entre AWS y Azure para evitar depender de un único proveedor. | **Multi-cloud** |


## EC4.3 ¿Qué gestiona el cliente? (b)

Rellena esta tabla indicando qué **gestiona el cliente** y qué **gestiona el proveedor** en cada nivel:

| Nivel | Qué gestiona el cliente | Qué gestiona el proveedor |
| :---: | :--- | :--- |
| **IaaS** | Aplicaciones, datos, entorno de ejecución (*runtime*), *middleware* y sistema operativo. | Virtualización, servidores físicos, almacenamiento y redes. |
| **PaaS** | Aplicaciones y datos. | Entorno de ejecución (*runtime*), *middleware*, sistema operativo, virtualización, servidores, almacenamiento y redes. |
| **SaaS** | Únicamente sus datos de usuario y la configuración/acceso de su cuenta. | Toda la pila completa: aplicaciones, datos del sistema, *runtime*, *middleware*, sistema operativo, virtualización, servidores, almacenamiento y redes. |


## EC4.4 Funciones principales de la cloud (b)

Relaciona cada función con su ejemplo concreto:

| Función | Ejemplo |
| :--- | :--- |
| 1. Procesamiento de datos | AWS Lambda |
| 2. Intercambio de información | CloudFront CDN |
| 3. Ejecución de aplicaciones | Azure App Service |
| 4. Almacenamiento | Amazon S3 |


## EC4.5 ¿Edge o cloud? (m)

Decide si cada uno de estos escenarios se debería resolver **en el edge** o **en la cloud**. Justifica cada decisión en una frase:

| Escenario | Edge | Cloud | Justificación |
| :--- | :---: | :---: | :--- |
| 1. Un coche autónomo detecta un peligro inminente y debe frenar. | X | | Exige una respuesta instantánea con latencia mínima y no puede depender de la conexión a internet para evitar un accidente. |
| 2. Una web de comercio electrónico recomienda productos basándose en el historial del cliente. | | X | Requiere consultar grandes volúmenes de datos históricos centralizados y no necesita una respuesta crítica en milisegundos. |
| 3. Gafas AR que quieren reconocer objetos en menos de 50 ms. | X | | El umbral de latencia inferior a 50 ms solo puede garantizarse procesando las imágenes localmente en el propio dispositivo. |
| 4. Entrenamiento mensual de un modelo de IA con datos de los últimos 30 días. | | X | Demanda una gran potencia de cálculo y almacenamiento masivo para procesar datos acumulados sin urgencia en tiempo real. |
| 5. Sensor de una fábrica que debe filtrar lecturas normales y solo enviar alarmas. | X | | Procesar y descartar datos normales en el origen ahorra ancho de banda y evita saturar la red con tráfico innecesario. |
| 6. Un dispositivo médico que debe seguir funcionando aunque la red caiga. | X | | La disponibilidad crítica para la salud del paciente requiere autonomía local completa ante cualquier fallo de conectividad. |