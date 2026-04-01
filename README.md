# Unidad 2: Componentes y Librerías ⚙️

Esta unidad profundiza en el paradigma de la Programación Basada en Componentes (CBD) y la gestión de dependencias, analizando cómo la segmentación del software en unidades funcionales independientes mejora la mantenibilidad, escalabilidad y eficiencia del desarrollo.

---

## 2.1 Definición conceptual de componentes, paquetes y librerías

La ingeniería de software moderna se fundamenta en la descomposición modular. Para entender esta arquitectura, es necesario distinguir tres niveles de abstracción:

* **Componente:** Es una unidad de composición con interfaces especificadas contractualmente y dependencias de contexto explícitas. Un componente es atómico (no necesita de otros para existir funcionalmente) y **reutilizable**. Se comunica con el exterior exclusivamente a través de sus puertos o interfaces, ocultando por completo su lógica interna (encapsulamiento radical).
* **Paquete (Package):** Es un mecanismo de agrupamiento lógico y físico. Su función principal es el control del espacio de nombres (namespace) para evitar colisiones entre identificadores. Los paquetes permiten organizar el código en jerarquías que reflejan la arquitectura del sistema, facilitando la navegación y la gestión de permisos de acceso.
* **Librería (Library):** Es una colección de recursos (funciones, clases, tipos de datos) que han sido empaquetados para ser utilizados por programas externos. A diferencia de un ejecutable, una librería no tiene un punto de entrada autónomo (`main`); su ciclo de vida depende de la aplicación que la invoca. Representa una solución técnica a un dominio de problema específico.

---

## 2.2 Uso de librerías proporcionadas por el lenguaje

Las librerías estándar o de núcleo (Core Libraries) son el conjunto de herramientas que los diseñadores de un lenguaje proporcionan de forma nativa. 

### Características fundamentales:
1.  **Estandarización:** Garantizan que el código sea portable entre diferentes sistemas operativos y arquitecturas de hardware siempre que el entorno de ejecución sea el mismo.
2.  **Optimización de bajo nivel:** Al ser parte del ecosistema oficial, suelen estar escritas o compiladas de manera que aprovechan al máximo los recursos del procesador y la memoria.
3.  **Seguridad y Robustez:** Han sido sometidas a pruebas exhaustivas por la comunidad global, lo que minimiza la presencia de errores críticos en comparación con código desarrollado desde cero.
4.  **Áreas de cobertura comunes:** Gestión de entrada/salida (I/O), manipulación de cadenas de texto, estructuras de datos avanzadas, protocolos de red y operaciones matemáticas complejas.

---

## 2.3 Creación de componentes (visuales y no visuales)

El diseño de componentes se rige por el principio de **alta cohesión y bajo acoplamiento**. Dependiendo de su naturaleza y propósito, se clasifican en:

### Componentes Visuales (Controles)
Son elementos que poseen una representación en la interfaz gráfica de usuario (GUI). 
* **Características:** Gestionan su propio renderizado (dibujo en pantalla) y responden a eventos del periférico (mouse, teclado, táctil).
* **Propiedades:** Exponen atributos que definen su apariencia y comportamiento, los cuales pueden ser modificados tanto en tiempo de diseño como en tiempo de ejecución.
* **Eventos:** Actúan como emisores en el patrón Observador, notificando al sistema cuando ocurre una interacción específica.

### Componentes No Visuales
Son entidades que residen en la memoria y ejecutan procesos lógicos sin una interfaz directa.
* **Características:** Se enfocan en el procesamiento de datos, la gestión de reglas de negocio o la comunicación con servicios externos.
* **Ventajas:** Permiten separar la lógica de la presentación (capas), facilitando las pruebas unitarias y la reutilización del componente en diferentes tipos de interfaces (web, móvil o escritorio).

---

## 2.4 Creación y uso de paquetes/librerías definidas por el usuario

Cuando la lógica de negocio se vuelve recurrente, el desarrollador opta por crear sus propios paquetes y librerías para estandarizar procesos internos.

### Ciclo de vida del desarrollo de librerías propias:

1.  **Identificación de Abstracción:** Se extrae el código que resuelve un problema genérico fuera de la lógica específica del proyecto actual.
2.  **Definición de Interfaz (API):** Se determinan qué métodos y clases serán públicos (visibles para otros desarrolladores) y cuáles permanecerán privados para proteger la integridad de la librería.
3.  **Compilación y Empaquetado:** El código se transforma en un formato distribuible. En este proceso se eliminan las dependencias innecesarias y se genera documentación técnica (metadatos).
4.  **Vinculación (Linking):** * **Estática:** El código de la librería se integra directamente en el ejecutable final.
    * **Dinámica:** La aplicación carga la librería en tiempo de ejecución, lo que permite actualizar la librería sin necesidad de recompilar toda la aplicación.
5.  **Versionamiento:** El uso de esquemas como *Semantic Versioning* (SemVer) es crucial para asegurar que las actualizaciones de la librería no rompan la compatibilidad con los proyectos que ya la utilizan.

---

**Referencias Bibliográficas**

Dependencias, Paquetes y Bibliotecas en el Desarrollo de Software. (s. f.). https://medular.studio/blog/librerias

Concentra. (2025, 16 octubre). Definición de librería estándar para programadores | Librería FAN. Librería FAN. https://libreriafan.com.ar/definicion-de-libreria-estandar/

¿Cuál es la diferencia entre el desarrollo web orientado a objetos y el basado en componentes? (2023, 15 agosto). https://www.linkedin.com/advice/0/whats-difference-between-object-oriented-component-based?lang=es
