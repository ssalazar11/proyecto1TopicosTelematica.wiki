# Sistemas de Archivos Distribuidos

## Marco Teórico del Proyecto
Tópicos Especiales en Telemática ST0263 | 2024-2  
**Pablo Moreno Quintero, Samuel Salazar Salazar, Juan Sebastián Camacho Palacio**

---

### Definición
Un sistema de archivos distribuidos (DFS, por sus siglas en inglés) permite el almacenamiento y acceso a archivos remotos como si fueran locales. Los archivos se encuentran distribuidos en una red y son accesibles desde diferentes clientes, lo que optimiza la carga de la red y evita pérdidas de rendimiento.

### Tipos de DFS:
- **Archivos distribuidos por bloques (Block-Based DFS):** Los datos se manejan como bloques en lugar de archivos completos. Cada bloque se distribuye en múltiples nodos.
- **Archivos distribuidos por archivos (File-Based DFS):** El archivo completo es la unidad de almacenamiento, replicado y distribuido en múltiples nodos.
- **Archivos distribuidos por objetos (Object-Based DFS):** Los archivos se gestionan como objetos que incluyen el dato, metadatos y un identificador único.
- **Archivos distribuidos en la nube (Cloud-Based DFS):** Utilizan infraestructura en la nube para distribuir y almacenar datos con alta disponibilidad de acceso.

---

## Antecedentes

### HDFS (Hadoop Distributed File System)
HDFS es un sistema de archivos distribuidos por bloques que almacena los metadatos en un servidor dedicado llamado "NameNode" y los datos de aplicación en servidores llamados "DataNodes", basándose en la arquitectura master-slave. Permite el almacenamiento de datasets masivos, manteniendo múltiples copias de los datos.

### GFS (Google File System)
GFS es un sistema de archivos distribuido con una infraestructura basada en la nube. Se compone de un nodo maestro y numerosos "chunkservers". Cada archivo se divide en porciones (chunks) de tamaño fijo, que son asignadas y distribuidas a diferentes chunkservers. El nodo maestro gestiona los identificadores de las porciones para localizar los archivos.

### NFS (Network File System)
NFS es un sistema basado en la arquitectura cliente-servidor, desarrollado por Sun Microsystems. Un servidor comparte directorios de archivos en la red y los clientes los integran en sus propios directorios locales. NFS utiliza comunicación RPC para realizar operaciones de archivo.

---

## Bases Teóricas

### Consistencia de Datos
La consistencia de datos se refiere a cómo garantizar que todos los nodos de la red vean la misma versión de un archivo en cualquier momento dado. Los modelos de consistencia varían en cuán rápido se propagan las actualizaciones en la red y cómo se resuelven los conflictos de versiones.

### Replicación de Datos
La replicación de datos consiste en almacenar copias de los mismos datos en múltiples nodos para mejorar la disponibilidad y fiabilidad. Sin embargo, la replicación introduce desafíos relacionados con la consistencia.

### Lectura/Escritura de Datos
Las operaciones de lectura y escritura en un DFS pueden ser locales o remotas. Estas están gestionadas por un protocolo que decide cómo y dónde se acceden y almacenan los datos.

### Arquitecturas
Los sistemas DFS pueden tener diferentes arquitecturas:
- **Cliente-Servidor:** Un servidor central gestiona y distribuye los archivos.
- **Peer-to-Peer:** Cada nodo funciona tanto como cliente como servidor.
- **Híbridas:** Combinan elementos de ambos modelos para ofrecer flexibilidad y escalabilidad.

---

## Conceptos Claves

### Protocolos
Un protocolo es un conjunto de reglas que define cómo los nodos de la red se comunican para acceder, almacenar, leer y escribir datos. Los protocolos más comunes en redes DFS incluyen:
- **RPC (Remote Procedure Call):** Permite que los clientes realicen operaciones en los servidores como si fueran locales.
- **HTTP/HTTPS:** Utiliza el esquema petición-respuesta sobre el modelo TCP/IP para realizar peticiones a los servidores.
- **SMB/CIFS (Server Message Block/Common Internet File System):** Protocolo basado en el modelo TCP/IP para compartir archivos.

### Tipos de Comunicaciones
- **Comunicación sincrónica:** El cliente envía una solicitud y espera una respuesta inmediata del servidor antes de continuar.
- **Comunicación asincrónica:** El cliente envía una solicitud y puede continuar otras tareas sin esperar una respuesta inmediata. La respuesta llega más tarde y se maneja cuando esté disponible.

---

## Referencias
- Shvachko, K., Kuang, H., Radia, S., & Chansler, R. (2010). The Hadoop Distributed File System.
- Ghemawat, S., Gobioff, H., & Leung, S. (2003). The Google File System.
- Arpaci-Dusseau, R., & Arpaci-Dusseau, A. (2014). *Operating Systems: Three Easy Pieces*. [Link]( https://techiefood4u.wordpress.com/wp-content/uploads/2020/02/operating_systems_three_easy_pieces.pdf)
- Maarten van Steen. (2024). *DISTRIBUTED SYSTEMS* (4th ed., Vol. 2).
