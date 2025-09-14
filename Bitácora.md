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

---

# Avance del 13/09/2025

## Avance realizado
Se implementó la creación de un **usuario**, el cual en etapas posteriores podrá acceder a su **código QR**. Este QR será utilizado como credencial para ingresar al **cuarto oscuro**, facilitando la validación rápida y segura del acceso.

---

### Justificación de decisiones técnicas

#### Lenguaje y framework
- **Java 21.0.8 + Spring Boot:** Se eligió Java 21 por ser la versión LTS más reciente, con mejoras en rendimiento, seguridad y soporte a largo plazo. Spring Boot se seleccionó porque permite desarrollar aplicaciones de manera más rápida. El encargado del desarrollo de esta parte ya tiene experiencia con estas herramientas.

#### IDE utilizado
- **IntelliJ IDEA Ultimate:** Se emplea esta herramienta porque ofrece un entorno de desarrollo muy completo, con integración nativa para proyectos **Spring Boot**, soporte para testing, manejo avanzado de dependencias y control de versiones. Además, el encargado de desarrollar el backend ya tiene experiencia con el IDE, lo cuál acelera el desarrollo.

#### Dependencias

Si bien no son necesarias, las siguientes dependencias ayudan a escribir un código más limpio:

- **Lombok:** Se utiliza para simplificar el código, evitando la necesidad de escribir manualmente métodos repetitivos como `getters`, `setters`, `constructores` o `toString`. Mejora la legibilidad y hace más rápido el desarrollo.  

- **MapStruct:** Se incorpora para el mapeo automático entre **entidades** y **DTOs**. De esta forma se evita código repetitivo de conversión.


### Errores y soluciones

#### Hot Reload en Spring Boot

Para mejorar la **Developer Experience (DX)** y evitar tener que hacer *ReRun* cada vez que se modifica el código, se configuró el **Hot Reload**. Esto permite que los cambios se detecten automáticamente mientras la aplicación está corriendo.

##### Solución

**Fuente:** [How to reload changes without restart the server manually-springboot application and Intellij IDEA](https://www.youtube.com/watch?v=AnJUjYbZ7rM)

1. Agregar la dependencia en [`pom.xml`](https://github.com/tpII/2025-G3-SmartPoll/blob/master/backend/pom.xml)

    En el proyecto backend, añadir la dependencia de **Spring Boot DevTools**:  

    ```xml
    <dependency>
         <groupId>org.springframework.boot</groupId>
         <artifactId>spring-boot-devtools</artifactId>
        <scope>runtime</scope>
     </dependency>
    ```

    **Nota:** luego de agregarla, sincronizar las dependencias en IntelliJ para que el IDE reconozca el cambio.

2. **Configuración en IntelliJ IDEA**
     **a)** Habilitar compilación automática
     
     Ir a:
     ```arduino
         File > Settings > Build, Execution, Deployment > Compiler
      ```
      Activar la opción: **Build project automatically** y aplicar los cambios, como se muestra en la siguiente figura.

      <img width="835" height="581" alt="image" src="https://github.com/user-attachments/assets/6aecc831-eb5e-4ba4-8053-9572e5910891" />
      
      **b)** Permitir compilación en ejecución
      
      Ir a:
      ```arduino
         File > Settings > Advanced Settings
      ```

     Activar la opción: **Allow auto-make to start even if developed application is currently running** y aplicar los cambios, como se muestra en la siguiente figura.

     <img width="672" height="488" alt="image" src="https://github.com/user-attachments/assets/ddca249b-4cd7-4b73-963e-5183b5dcc2a0" />
