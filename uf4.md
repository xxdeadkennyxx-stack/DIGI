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


## EC4.6 Cloud vs. edge vs. fog vs. mist (m)

Lee la afirmación siguiente y responde:

> "Edge, fog y mist **no compiten** con la cloud, sino que **colaboran** con ella: cada nivel se encarga de una parte del procesamiento según la latencia, el ancho de banda y la privacidad requeridas."

Completa esta tabla poniendo cada actividad en el **nivel correcto** (cloud, edge, fog, mist) y justificando brevemente:

| Actividad | Nivel | Justificación |
| :--- | :---: | :--- |
| Control de un brazo robótico en tiempo real (ms). | **Edge** | Requiere una latencia ultra baja (milisegundos) y control local inmediato en el controlador del dispositivo para garantizar precisión y seguridad. |
| Agregación de datos de 50 sensores de una nave industrial cada segundo. | **Fog** | Actúa como capa intermedia en la red local de la nave para concentrar y preprocesar flujos de múltiples dispositivos antes de enviarlos a la nube. |
| Cálculo mensual de KPIs de producción de toda la planta. | **Cloud** | No requiere tiempo real y necesita consolidar datos históricos globales de toda la planta con herramientas de análisis centralizadas. |
| Filtrado de una lectura de temperatura dentro del propio sensor. | **Mist** | El procesamiento ligero ocurre directamente embebido en el microcontrolador del propio sensor en el extremo más cercano al dato físico. |
| Entrenamiento de un modelo de IA con 1 año de datos. | **Cloud** | Exige una capacidad masiva de almacenamiento y potencia de cómputo distribuido que solo ofrecen los centros de datos en la nube. |
| Pasarela entre críticas dentro de un clúster de dispositivos IoT. | **Fog** *(o **Edge**)* | Coordina la comunicación y toma decisiones locales entre varios nodos IoT de la red cercana sin depender de la conexión externa a internet. |