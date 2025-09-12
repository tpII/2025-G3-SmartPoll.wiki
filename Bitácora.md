# 23/08/2025

### Preguntas

- **¿En qué contexto se da la votación? ¿En unas elecciones nacionales? ¿En elecciones universitarias?**  
  El sistema fue pensado cómo una solución genérica: puede aplicarse a elecciones nacionales, universitarias u otros contextos. No está pensado para un escenario único.

- **¿Dónde accede al QR el usuario? ¿Se genera desde una app?**  
  El QR se generará inicialmente desde una web. Como objetivo secundario, se puede contemplar su generación desde una aplicación móvil.

- **¿Cómo identificamos a cada uno de los votantes?**  
  El QR se genera a partir de un dato identificatorio del votante, en un principio el DNI.

- **¿Qué es el QR-TAV?**  
  Es el código QR generado a partir de los datos que identifican al votante (DNI inicialmente).

- **¿Qué pasa si escanea el QR-PASE, genera el QR-TAV y no vota?**  
  El voto se anula, de forma análoga a cuando en elecciones nacionales se entrega el DNI y no se deposita la boleta.

- **¿Qué significa "huella digital"? ¿Hay que usar lector biométrico?**  
  Hubo una mala interpretación de parte del grupo: no se trata de leer huellas dactilares.  
  En este proyecto, "huella digital" hace referencia al rastro de datos que dejan los usuarios en entornos digitales. Por consiguiente, no se requiere lector biométrico.

- **¿Se tiene que hacer un esquema de conexionado técnico o más lógico? ¿Ambos?**  
  El esquema debe ser lógico, pero incluyendo el hardware necesario que respalda esa lógica.

---

# 26/08/2025

### Avance

- Se comenzó a redactar el **informe inicial**, en el cual se especificó la problemática, el objetivo del proyecto y se identificaron las distintas partes de hardware y software.  
- Se realizó un **esquema lógico** de la conexión de los distintos módulos del sistema.

### Preguntas

- **¿En el objetivo se especifica la tecnología que tenemos que utilizar?**  
  No. Los objetivos son generales. Se pueden dividir en:  
  - Primarios: lo que debe cumplirse sí o sí dentro del plazo.  
  - Secundarios: mejoras o agregados deseables.  
  Luego, estos objetivos se desglosan en requerimientos específicos.  
  No es necesario fijar tecnologías en la etapa inicial (etapa desde la asignación del proyecto hasta la entrega del informe inicial).

- **En la sección de requerimientos del informe inicial, ¿van las tecnologías impuestas por la cátedra? ¿Van como requerimientos no funcionales?**  
  No. Las tecnologías específicas las elegimos nosotros, siempre que se respete el camino crítico definido en el enunciado:  
  - Flujo de votación con pase de acceso (QR único firmado).  
  - Validación de uso y huella digital.  
  - Emisión de un token anónimo de voto distinto del QR.  
  - Registro del voto como transacción en una blockchain permisionada, con auditoría y conteo verificable.

- **¿Cuándo están disponibles los materiales? ¿O cuándo vamos a conocer los modelos específicos para acceder a su documentación?**  
  Los materiales estarán disponibles luego de la presentación del informe inicial.

---

# 28/08/2025

### Preguntas

- **¿Qué sucede si el sistema se requiere para múltiples votaciones?**  
  En principio, el sistema está pensado para una única votación. Como objetivo secundario, se puede contemplar la posibilidad de soportar múltiples votaciones, con manejo de padrón independiente en cada caso.

- **En el informe inicial, ¿se incluyen objetivos o requerimientos? ¿O ambos?**  
  En el informe inicial deben estar los objetivos. Estos pueden plantearse en forma general o más específica, y luego desglosarse en requerimientos para guiar el desarrollo.  
  Lo importante en esta etapa es dejar claros los objetivos.

- **¿En la bitácora se anotan también las preguntas que van surgiendo?**  
  Sí. La bitácora es un documento útil tanto para los integrantes del grupo como para futuros alumnos.  
  Incluir las preguntas permite documentar nuestra línea de pensamiento, nos ayuda a ordenarnos si en algún momento se nos olvida algo, y   facilita que otros identifiquen dudas que quizá no se les hubieran ocurrido.

---

# 30/08/2025

### Preguntas

- **¿Ponemos como requerimientos aquellos que provienen de objetivos secundarios?** Sí, los requerimientos derivan de los objetivos, tanto primarios como secundarios. Por lo tanto, cada objetivo debe desglosarse en sus correspondientes requerimientos.

- **¿Cuál es la diferencia entre Blockchain y Hyperledger?**

  **Blockchain:** Es un concepto general que hace referencia a una base de datos distribuida donde la información se organiza en bloques enlazados criptográficamente. Sus características principales son la inmutabilidad de los datos registrados y el uso de mecanismos de consenso entre los nodos de la red para validar las transacciones. Ejemplos de implementaciones de blockchain son Bitcoin y Ethereum.

  **Hyperledger:**  Es un proyecto de la Linux Foundation que reúne diversas implementaciones de blockchain orientadas principalmente a entornos empresariales. A diferencia de las blockchains públicas y abiertas, como Bitcoin o Ethereum, Hyperledger se enfoca en redes privadas o permisionadas, donde solo determinados actores tienen permisos para participar en la lectura y/o escritura de la información.

---

# 11/09/2025

### Avance

Se definió el flujo de trabajo, estableciendo la conexión lógica entre los diferentes bloques que conforman el sistema. Este esquema se ilustra en la siguiente figura:

![Diagrama de bloques de SmartPoll](https://github.com/user-attachments/assets/960f8f84-1322-446c-9d61-80c71219d6ff)
