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
- **Java 21.0.8 + Spring Boot:** Se eligió Java 21 por ser la versión LTS más reciente, con mejoras en rendimiento, seguridad y soporte a largo plazo. Spring Boot se seleccionó porque permite desarrollar aplicaciones de manera más rápida. El encargado del desarrollo de esta parte ya tiene experiencia con estas herramientas. La versión de Java se puede ver en la siguiente figura:

<div align="center">
    <img width="731" height="125" alt="image" src="https://github.com/user-attachments/assets/a433c7f3-cc47-41d3-8796-5d34207faadd" />
</div>

#### IDE utilizado

- **IntelliJ IDEA Ultimate:** Se emplea esta herramienta porque ofrece un entorno de desarrollo muy completo, con integración nativa para proyectos **Spring Boot**, soporte para testing, manejo avanzado de dependencias y control de versiones. Además, el encargado de desarrollar el backend ya tiene experiencia con el IDE, lo cuál acelera el desarrollo.

#### Dependencias

Si bien no son necesarias, las siguientes dependencias ayudan a escribir un código más limpio:

- **Lombok:** Se utiliza para simplificar el código, evitando la necesidad de escribir manualmente métodos repetitivos como `getters`, `setters`, `constructores` o `toString`. Mejora la legibilidad y hace más rápido el desarrollo.  

- **MapStruct:** Se incorpora para el mapeo automático entre **entidades** y **DTOs**. De esta forma se evita código repetitivo de conversión.

#### Datos requeridos para la creación de una cuenta

- **DNI:** utilizado para identificar de manera única a la persona.
- **Correo electrónico:** servirá para la recuperación de la contraseña en el futuro. Debe ser único por usuario.
- **Contraseña:** debe tener entre 5 y 64 caracteres de longitud.


#### Long para el DNI

Para representar el DNI se utilizó inicialmente un String, pero resultaba más difícil verificar que fuera un valor válido. Por ello, se decidió utilizar Long. Esta elección también evita inconsistencias al representar el DNI con o sin puntos, tanto internamente como en la API.

El tipo Long ocupa 8 bytes en memoria (más que el String, hay que tener en cuenta esto), lo que es suficiente para almacenar cualquier DNI argentino, que tiene generalmente unos 8 dígitos.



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

      <div align="center">
          <img width="835" height="581" alt="image" src="https://github.com/user-attachments/assets/6aecc831-eb5e-4ba4-8053-9572e5910891" />
      </div>

      **b)** Permitir compilación en ejecución
      
      Ir a:
      ```arduino
         File > Settings > Advanced Settings
      ```

     Activar la opción: **Allow auto-make to start even if developed application is currently running** y aplicar los cambios, como se muestra en la siguiente figura.
     <div align="center">
         <img width="672" height="488" alt="image" src="https://github.com/user-attachments/assets/ddca249b-4cd7-4b73-963e-5183b5dcc2a0" />
     </div>

#### Versión RELEASE deprecada en `pom.xml

Al añadir la dependencia de Spring Boot Security para hacer el auth se tuvo el siguiente error:

```bash
***************************
APPLICATION FAILED TO START
***************************

Description:

The bean 'securityFilterChainRegistration', defined in class path resource [org/springframework/boot/security/autoconfigure/servlet/SecurityFilterAutoConfiguration.class], could not be registered. A bean with that name has already been defined in class path resource [org/springframework/boot/autoconfigure/security/servlet/SecurityFilterAutoConfiguration.class] and overriding is disabled.

Action:

Consider renaming one of the beans or enabling overriding by setting spring.main.allow-bean-definition-overriding=true
```

##### Solución

Cambiar en `pom.xml`

```xml
<dependency>
   <groupId>org.springframework.boot</groupId>
   <artifactId>spring-boot-starter-security</artifactId>
   <version>RELEASE</version>
   <scope>compile</scope>
</dependency>
```

Por:

```xml
<dependency>
   <groupId>org.springframework.boot</groupId>
   <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

Si volves a tener un problema de beans con el mismo nombre, podes revisar si añadiste una nueva dependencia en `pom.xml` con etiqueta version con RELEASE.


#### Unable to determine Dialect without JDBC metadata

<div align="center">
    <img width="872" height="341" alt="image" src="https://github.com/user-attachments/assets/e490a99a-c50c-4607-99d1-8576a9c3322c" />
</div>

##### Solución 

Hibernate necesita conectarse a la base de datos para detectar el Dialect (la forma en la que SQL debe generarse para un motor específico, por ej.: PostgreSQL). Para ello, añadir en `application.properties` la siguiente linea:

```properties
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect
```

#### Errores de imports en mapper de MapStruct

<div align="center">
    <img width="1471" height="254" alt="image" src="https://github.com/user-attachments/assets/6eac97d5-d2d7-4931-ada5-8175460eb6be" />
</div>


##### Solución

MapStruct y Lombok usan procesadores de anotaciones para generar código en tiempo de compilación. Por defecto, el compilador de Maven no sabía cómo procesar las anotaciones de @Mapper (MapStruct) y @Data / @Builder (Lombok). Como consecuencia el error que se mostró.

Se configuró explícitamente el maven-compiler-plugin para incluir los procesadores de anotaciones de MapStruct y Lombok. En el `pom.xml` se añadió dentro de <plugins></plugins>:

```xml
<plugin>
   <groupId>org.apache.maven.plugins</groupId>
   <artifactId>maven-compiler-plugin</artifactId>
   <version>3.13.0</version>
   <configuration>
       <annotationProcessorPaths>
           <path>
               <groupId>org.mapstruct</groupId>
               <artifactId>mapstruct-processor</artifactId>
               <version>1.5.5.Final</version>
           </path>
           <path>
               <groupId>org.projectlombok</groupId>
               <artifactId>lombok</artifactId>
               <version>1.18.32</version>
           </path>
           <path>
               <groupId>org.projectlombok</groupId>
               <artifactId>lombok-mapstruct-binding</artifactId>
               <version>0.2.0</version>
           </path>
       </annotationProcessorPaths>
   </configuration>
</plugin>

```

**Nota:** luego de agregarla, sincronizar las dependencias del `pom.xml` en IntelliJ para que el IDE reconozca el cambio.

#### Anotaciones de Jakarta (`@NotEmpty` en tipo numérico)

<div align="center">
    <img width="1238" height="299" alt="image" src="https://github.com/user-attachments/assets/99d27836-4d43-4679-a4e6-a3a39e4fda52" />
</div>


##### Solución

En el DTO `VoterRequest` tenía la anotación `@NotEmpty` para el tipo numérico Long (para el DNI), lo cuál no se puede. Se utilizó @Positive, lo cuál asegura que este y sea positivo.

#### Error de sincronización entre entidades y esquema de la BD

<div align="center">
    <img width="1239" height="255" alt="image" src="https://github.com/user-attachments/assets/28e0e6eb-1aec-4776-8cfd-2aa70086bc8a" />
</div>

##### Solución

El error surge al modificar el tipo de un atributo en una entidad. Hibernate intenta reflejar ese cambio en la base de datos, pero no logra realizar el *cast* automático entre los tipos de datos.  

Para que los cambios realizados durante el desarrollo se apliquen correctamente en la base de datos, se puede añadir la siguiente propiedad en el archivo `application.properties`:

```properties
spring.jpa.hibernate.ddl-auto=create
```

Con esta configuración Hibernate elimina y recrea las tablas a partir de las entidades. Es útil en etapas tempranas de desarrollo, aunque implica la pérdida de todos los datos. Después si se necesita mayor control se puede utilizar algo como Flyway o Liquibase, que todavía no tengo muy claras.



#### Error de inicialización de MapStruct por configuración incorrecta del `componentModel`

<div align="center">
    <img width="1238" height="183" alt="image" src="https://github.com/user-attachments/assets/367ccb16-5cbd-4953-8c5c-d5d30f97a671" />
</div>

##### Solución

Ocurre porque MapStruct no pudo generar la implementación del `VoterMapper`. La causa directa es que en la interfaz se usó:

```java
@Mapper(componentModel = MappingConstants.ComponentModel.SPRING)
```

Corregí la anotación por:

```java
@Mapper(componentModel = "spring")
```

Si volves a tener muchos errores de imports, puede que sea algo de Mapstruct que está mal configurado.

---

# 15/09/2025

## Avance Realizado

Se comenzo a desarrollar la interfaz a la va a acceder el usuario para mostrar validar su identidad y mostrar el código QR. Se desarrollo la vista de login y la vista donde se enseña el código QR. Dado que la raspberry de entrada solamente tiene una cámara, para indicarle al usuario que el QR fue escaneado y el mismo es válido, se penso en notificarle directamente en su pantalla.

---

### Decisiones técnicas

Se decidio desarrollar una webapp enfocada en mobile. 

#### Decisión de stack: Vite + React + TypeScript + SWC

##### Tecnologías utilizadas

- *Vite*: lo elegimos porque es un bundler moderno, mucho más rápido que Webpack en modo dev. Para un proyecto donde se va a iterar bastante sobre UI y flujo, ahorra tiempos de build y recarga.

- *React*: se eligio por la familiaridad con el mismo, además posee una comunidad enorme y un ecosistema de librerías que simplifican el desarrollo (ej. para generar QR).

- *TypeScript*: inicialmente dudabamos porque el proyecto no es muy grande y podía ser un poco overkill para esta iteración. Sin embargo, al trabajar en equipo y tener contratos estrictos con el backend (QRs, estados, etc), los tipos ayudan a reducir errores y a documentar mejor el código.

- *SWC*: lo usamos como compilador porque Vite lo soporta y es significativamente más rápido que Babel. Eso se nota en los tiempos de hot-reload.

Para el manejo de dependencias estoy utilizando pnpm, ya que es más eficiente en espacio y velocidad que npm/yarn. No obstante, el proyecto puede ejecutarse también con npm, lo cual facilita la compatibilidad para otros desarrolladores.

La versión de Node.js utilizada es 22.19 (LTS), elegida por estabilidad y soporte a largo plazo. Esta misma versión se especificó en el Dockerfile, de forma que el entorno de desarrollo y el de ejecución sean consistentes.

##### Editor de código utilizado

Como editor de código se esta utilizando *Visual Studio Code* por la versatilidad que brinda y el gran ecosistema de plugins que facilita mucho el desarrollo.

##### Dependencias

Se utilizan librerias como [ShadCn](https://ui.shadcn.com/), [tailwindcss](https://tailwindcss.com/) y [radix-ui](https://www.radix-ui.com/) para agilizar el maquetado de la aplicación, facilitando una interfaz bonita y consistente.

#### Errores y soluciones

##### Puerto no expuesto con docker

Al levantar el contenedor de docker del cliente no hubo ningún problema aparente, sin embargo el puerto no estaba siendo expuesto correctamente.

<div align="center">
    <img width="1045" height="102" alt="2025-09-15_20:22:16" src="https://github.com/user-attachments/assets/d532935e-17bc-4ec0-bca8-fbe34f83361a" />
</div>

Si bien el contenedor muestra como esta levantado, a la hora de entrar por el navegador se muestra lo siguiente.

<div align="center">
    <img width="678" height="529" alt="2025-09-15_20:53:09" src="https://github.com/user-attachments/assets/64e8b41a-60a4-4977-b688-4d3ccae08195" />
</div>

#### Solución

Para corregir este error, se tuvo que modificar la última línea del Dockerfile:

```docker
CMD ["npm", "run", "preview", "--host", "0.0.0.0"]
```

Se modifico por lo siguiente:

```docker
CMD ["npm", "run", "preview","--", "--host", "0.0.0.0"]
```

Como se puede ver a continuación ahora si se expone correctamente el host y puede ser accedido desde el navegador.

<div align="center">
    <img width="1048" height="100" alt="2025-09-15_20:22:29" src="https://github.com/user-attachments/assets/91b0aa3f-9596-4f6c-aec3-c0c9ac59e846" />

    <img width="513" height="706" alt="2025-09-15_20:58:39" src="https://github.com/user-attachments/assets/f79af11e-b1c6-4935-9976-a5aef17ace6c" />
</div>

### Preguntas

Durante el desarrollo surgieron las siguientes dudas que discutimos en el equipo:

- **¿Qué mecanismo de comunicación usamos entre el cliente y el backend: WebSockets o SSE (Server-Sent Events)?**  
  Según el [artículo de consulta](https://www.freecodecamp.org/news/server-sent-events-vs-websockets/) y el [foro en Stack Overflow](https://stackoverflow.com/questions/63583989/performance-difference-between-websocket-and-server-sent-events-sse-for-chat-r), optamos por **SSE**.  
  La razón es que la comunicación será unidireccional, siempre desde el backend hacia el frontend, enviando eventos como: el payload necesario para generar el QR o la notificación de que el código ya fue consumido. De esta forma, el cliente recibe la información en tiempo real y puede mostrársela al votante.

- **¿Dónde conviene generar el QR: en el backend o en el frontend?**  
  Transmitir una imagen desde el backend es más costoso que enviar un payload ligero. Por eso, decidimos que el **QR se genere en el frontend**, a partir de la información recibida desde el backend.

- **¿En que idioma debe estar la Interfaz Gráfica?** Dado que el sistema está pensado para ser implementado en Argentina, se decidió que el idioma de la interfaz gráfica sea en español. Luego se puede añadir la funcionalidad para múltiples idiomas.

# 19/09/2025

## Avance Realizado

Se comenzó a trabajar en el apartado de infraestructura de la pagina web de registro.

## Decisiones técnicas

Se decidió utilizar distintos servicios de AWS (Amazon Web Services) para alojar la plataforma web, debido a su bajo costo y su facilidad de uso.
Para realizar este despliegue se decidió utilizar Terraform, que nos permite definir la infraestructura como codigo (IaC), facilitando la gestión, versionado y replicación del entorno.

### Servicios Utilizados

1. **AWS ECR (Elastic Container Registry)**

    Uso: Registro privado de imágenes de Docker.

    Motivo: Integración nativa con ECS, IAM y GitHub Actions. Permite almacenar y versionar las imágenes de forma segura y sin gestionar un registro externo.

2. **AWS ECS (Elastic Container Service) con EC2**

    Uso: Orquestación y ejecución de contenedores sobre instancias EC2.

    Motivo: Se opta por ECS sobre EC2 (en lugar de Fargate) para mayor control del sistema operativo, costos y configuración de red. Permite escalar añadiendo instancias en distintas AZ y asociarlas a un balanceador de carga. Además Fargate no esta presente en el Free-Tier, así que de todas maneras nunca fue considerado.

3. **Amazon S3 (Simple Storage Service)**

    Uso: Almacenamiento de sitio web estático y otros assets.

    Motivo: Alta disponibilidad, durabilidad y costo reducido para archivos estáticos. Además se integra fácilmente con CloudFront para la distribución de contenido. Extremadamente barato y confiable, facil de configurar y presente en el Free-Tier.

4. **Amazon CloudFront**

    Uso: Content Delivery Network (CDN) para distribuir el contenido estático almacenado en S3.

    Motivo: Reduce la latencia al cachear contenido en distintas ubicaciones a lo largo del planeta, mejora la experiencia del usuario y permite usar HTTPS con certificados gestionados por AWS. Transferencia de archivos gratis para el primer TB de data (imposible de alcanzar para este humilde proyecto).

5. **Elastic Load Balancer (ELB)**

    Uso: Balanceo de carga para las instancias EC2 que corren tareas ECS.

    Motivo: Distribuye el tráfico entrante de forma automática, soporta rutas basadas en host/path y facilita escalabilidad y alta disponibilidad entre zonas. En particular se utilizará un Application Load Balancer (ALB), ya que soporta trafico HTTP y es mas recomendable para el uso de plataformas Web.

6. **Relational Database Service (RDS)**

    Uso: Despliegue de una base de datos PostgreSQL.

    Motivo: Los "devs" decidieron utilizar PostgreSQL como motor de base de datos, y RDS cumple con las siglas BBB (Bueno, Bonito y Barato), ya que esta presente en el Free-Tier por los primeros 12 meses de uso.

## Despliegue con Terraform

### Configuracion de credenciales

Para comenzar a utilizar Terraform, debemos proveer de las credenciales de AWS. Esto se puede hacer de varias formas, pero la mas sencilla y mas acorde a nuestro caso de uso es mediante API keys. Para esto, debemos crear un nuevo usuario de IAM en la cuenta de AWS, y asignarle los permisos necesarios para crear y gestionar los recursos que vamos a utilizar (ECR, ECS, S3, CloudFront, ALB). Una buena practica es utilizar el "Principle of Least Privilege", osea, asignar solo los permisos estrictamente necesarios para el usuario. Sin embargo, para simplificar el proceso, y ya que seremos *extremadamente* cuidadosos con el manejo de las credenciales, vamos a utilizar una cuenta de administrador.

<div align="center">
     <img alt="image" src="https://github.com/user-attachments/assets/627e0c15-9bfe-40ea-91b3-8661b0b2a581" />
</div>

Una vez creadas las Access Keys, podemos descargar por unica vez un archivo .csv con la Key ID y el valor de la misma. Luego, con el comando "aws configure" de la AWS CLI, añadimos las credenciales.

<div align="center">
     <img width="468" height="140" alt="2025-09-19_11:56:36" src="https://github.com/user-attachments/assets/5936a733-8f60-40c4-ba60-8e4563e22d0f" />
</div>

### Diseño de la arquitectura

<div align="center">
    <img alt="image" src="https://github.com/user-attachments/assets/91dda4d5-b5e5-4357-bddf-6ed0dca20c52" />
</div>

Se decidió utilizar una arquitectura "two-tier", con una subnet publica que hostea un balanceador de carga, y una subnet privada que contiene a las virtual machines, ademas de una base de datos Postgres.
Ademas, para obtener alta disponibilidad, se replico el entorno en una segunda Availability Zone. Es posible, en un futuro, que aquí se deba añadir un NAT Gateway/ NAT instance en la subnet publica, con el fin de proveer acceso a internet a las instancias. Con fin de minimizar costos, seria conveniente utilizar una instancia lo mas chica posible, como una "t4g.nano", para evitar obtener elevados costos utilizando un NAT Gateway, un servicio que usualmente se denomina "caro" y tal vez no se pueda aprovechar dado al poco volumen de trafico esperado.

### Manejo de archivos

<div align="center">
    <img alt="image" src="https://github.com/user-attachments/assets/ae4ec872-2c9c-4f3c-8d6f-566547b6da74" />
</div>

Se implemento un diseño modular del proyecto de Terraform, dividiendo los archivos de configuración de cada servicio por separado. Se define un archivo *main.tf* con la configuración, un archivo *variables.tf* para definir los parámetros de entrada y evitar "hardcodear" los valores, ademas de un archivo opcional *outputs.tf* a fin de obtener valores de salida que puedan ser necesitados por otros módulos.

Se añadieron los módulos de ECR, ECS, S3 ELB y VPC. Aún restan definir los módulos de CloudFront, RDS, y Route 53 en caso de que se requiere al uso de un dominio especifico.

Con el fin de ocultar archivos de configuracion propios de Terraform, como el denominado *state file*, el cual contiene el estado del deploy (includos los datos sensibles), se añadio un archivo *.gitignore* para no trackear el estado de los mismos en el repositorio.

### Despliegue del proyecto

Para poder obtener una vista previa de los recursos que se inicializarán, podemos correr el comando *terraform plan*, el cual nos proveerá de una **(MUY) extensa** lista, la cual no sera leída debido a que confiamos en nuestras habilidades como *solutions architects*.

Para realizar el despliegue, corremos el comando *terraform apply*, con el que obtenemos devuelta la susodicha lista, ademas de una confirmación final para autorizar el deploy.

<div align="center">
    <img width="731" height="1048" alt="image" src="https://github.com/user-attachments/assets/0399e484-64c5-4499-b6f8-e70011c803b7" />
</div>

Una vez provista la autorización, podemos observar los recursos desplegados con mas detalle en la consola web de AWS.

# 20/09/2025

### Definición final de materiales

Con nuestro profesor a cargo, Gastón Maron, definimos en conjunto que los materiales a utilizar son:

- **Raspberry Pi 3 (mesa de entrada):** se empleará para la lectura y validación del código QR.  
- **Webcam:** conectada a la Raspberry Pi para escanear el QR del votante en la mesa de entrada.  
- **Laptop (mesa de votación):** se decidió utilizar una laptop en lugar de una segunda Raspberry Pi, ya que permite realizar el mismo procedimiento sin necesidad de adquirir más hardware adicional.  


# 21/09/2025

### Avance

Se implementaron los endpoints para la generación de códigos QR mediante SSE y su posterior consumo. El comportamiento es el siguiente:

1. El cliente solicita un token aleatorio asociado a un QR. En ese momento se abre una sesión SSE, a través de la cual el servidor envía información al cliente. Las verificaciones en el servidor se realizan cada 1 segundo.
2. Con ese token, el cliente genera el QR, que no tiene fecha de expiración.
3. El votante presenta el QR en la mesa de entrada.
4. La Raspberry Pi escanea el QR y notifica al servidor que fue consumido. A su vez, el servidor comunica a la estación correspondiente dónde se realizará la votación en caso de que el QR no haya sido consumido anteriormente.
5. Como la conexión SSE con el cliente sigue activa, el servidor envía un último mensaje indicando que el QR ya fue consumido.
6. El cliente recibe esa notificación y muestra al usuario que ya puede ingresar al cuarto oscuro.

<div align="center">
    <img width="516" height="330" alt="- visual selection" src="https://github.com/user-attachments/assets/8d6fe44e-6192-4d9f-bbd4-6e58df210094" />
</div>


### Decisiones

- **Intervalo de 1 segundo en la verificación del estado del QR:**  
  Se eligió un intervalo de 1 segundo porque ofrece una experiencia casi en tiempo real para el usuario, sin generar una sobrecarga innecesaria en el servidor ni en la red.  

- **Mensaje final mostrado en el cliente:**  
  Como la Raspberry Pi en la mesa de entrada no cuenta con una interfaz gráfica para informar al votante, la forma más confiable de brindar retroalimentación es mediante el dispositivo del propio usuario.  

- **Token aleatorio sin fecha de expiración:**  
  Se optó por no establecer vencimiento en el token para simplificar el flujo y evitar que un votante quede bloqueado si se produce algún retraso. El control de uso se garantiza desde el servidor, que invalida automáticamente un token cuando detecta que ya fue consumido.  


### Preguntas

- **¿Debería mostrarse al usuario que ya votó una vez finalizado el proceso?**  
  Actualmente se prioriza la simplicidad del sistema. Sin embargo, podría considerarse esta funcionalidad en el futuro, siempre que no genere riesgos de bloqueo o complejidad adicional en la experiencia del votante.  


### Errores y soluciones

#### Modificar id de una entidad

<div align="center">
    <img width="1473" height="163" alt="image" src="https://github.com/user-attachments/assets/d5f73370-a46b-41c8-aac4-75e3d7d3a45c" />
</div>

##### Solución

Modifique el id de la entidad. El UUID del token lo genera JPA de forma aleatoria, en lugar de hacerlo con JWT.


#### Error en el manejo del handler global de excepciones

<div align="center">
    <img width="1239" height="147" alt="image" src="https://github.com/user-attachments/assets/25bf005e-c394-4e9b-923b-a3cedf9eed9d" />
</div>

Producto de utilizar la excepción en:

<div align="center">
    <img width="972" height="400" alt="image" src="https://github.com/user-attachments/assets/f35acf13-70b3-4cad-827a-b7ddb003eaa1" />
</div>

##### Solución

Puesto que no me estaba tomando la clase ``NotFoundException`` creada, cambié:

<div align="center">
    <img width="1040" height="113" alt="image" src="https://github.com/user-attachments/assets/35c0739a-71b7-4ae7-8ae2-f91580858f8a" />
</div>

Por:

<div align="center">
    <img width="1041" height="111" alt="image" src="https://github.com/user-attachments/assets/e1c0489b-3366-4826-a787-d76a34a0c538" />
</div>

De esta forma, el manejador de excepciones puede tomar bien los tipos de excepciones NotFound como un 404 y no un 500 (Internal Server Error).


#### Mal manejo de excepciones en Server-Sent Events (SSE)

<div align="center">
    <img width="1041" height="112" alt="image" src="https://github.com/user-attachments/assets/59f49950-8937-40ff-8c29-6a5f88b36e2a" />
</div>

##### Solución

El método que maneja la comunicación SSE estaba desarrollado como se muestra en la siguiente figura:

<div align="center">
   <img width="1528" height="441" alt="image" src="https://github.com/user-attachments/assets/db32ed72-6a94-4b8a-b3b2-0065622243ba" />
</div>

De esa forma, toda excepción se transforma en un error. Lo cuál no es lo que queremos, en su lugar, se reemplazó por el siguiente método:

<div align="center">
    <img width="1284" height="577" alt="image" src="https://github.com/user-attachments/assets/6e01e50d-098a-472e-bcd5-6d2cb9d5feea" />
</div>

De esta forma, las excepciones se convierten en eventos que el emisor envía y luego de ese envío se termina la conexión SSE.


# 22/09/2025

### Avance

Se documentó el backend para que el equipo pueda trabajar con los distintos endpoints.  
También se agregó el [README del backend](https://github.com/tpII/2025-G3-SmartPoll/blob/backend/backend/readme.md), con las instrucciones necesarias para levantar el proyecto de forma local.  
Además, se dejó disponible la colección de pruebas en Postman: [Probar Endpoint en Postman](https://gonzaloblasco.postman.co/workspace/Gonzalo-Blasco's-Workspace~75061af9-c165-4db6-87b2-0c63b99b3517/collection/45810738-88f622fb-0f8f-4832-aea9-e48568f01aa9?action=share&creator=45810738).

# 26/09/2025 (Gonzalo)

## Avance

Se incorporaron diferentes perfiles de configuración para el backend, con el objetivo de facilitar el trabajo según el entorno en el que se ejecute la aplicación:

- **dev:** pensado para el desarrollo cotidiano. Es el perfil que se toma por defecto.  
- **local:** destinado a pruebas locales, por ejemplo si el frontend necesita levantar la aplicación en su máquina y probar integraciones sin depender de otros servicios.  
- **prod:** preparado para el despliegue en producción, utilizando la base de datos en AWS.

Para que cada integrante del grupo pueda ejecutar la aplicación en el perfil que necesite, solo debe establecer la variable de entorno:

```bash
SPRING_PROFILES_ACTIVE=[perfil]
```

Por ejemplo, si alguien quiere trabajar con el perfil local, debería ejecutar:

```bash
SPRING_PROFILES_ACTIVE=local
```
Además, se actualizó la lista de URLs permitidas en la configuración de CORS del backend, agregando la dirección correspondiente al frontend en producción.

# 26/09/2025 (Ramiro)

## Avance Realizado

Se termino con el despliegue de los servicios a utilizar en AWS. Ademas, se incorporo un dominio personalizado para la pagina web. Se configuraron Github Actions para el CICD.

## AWS

### CloudFront

<img alt="image" src="https://github.com/user-attachments/assets/d81704e9-b4a2-477a-9928-f4dc2ce42fb4" />

Se configuro una distribucion de CloudFront, utilizando como origen el Bucket de S3 configurado anteriormente.

Debido a que utilizamos react con react-router, el ruteo a cada ruta de la pagina web se hace del lado del cliente (client-side). Por esto, debemos siempre devolver el archivo "index.html" que se utiliza como "root", excepto por la carpeta "assets", la cual contiene archivos de CSS y JavaScript que son cargados por este archivo HTML. Una vez cargado el JavaScript, se ejecuta en el cliente y el usuario es redirigido a la ruta correspondiente. Por lo tanto, añadimos el siguiente codigo a la configuracion de la distribucion.

```terraform
  custom_error_response {
    error_code            = 404
    response_code         = 200
    response_page_path    = "/index.html"
  }

  custom_error_response {
    error_code            = 403
    response_code         = 200
    response_page_path    = "/index.html"
  }
```

### RDS

Se realizo el deploy de una base de datos PostgreSQL utilizando RDS. La misma se distribuye en las dos subnets privadas declaradas

<img alt="image" src="https://github.com/user-attachments/assets/dfe49fce-da13-40c9-a2ef-a325f430835f" />

Al realizar el deploy, se nos devuelve un endpoint que debera ser utilizado para la conexion a la DB. Entonces, debemos actualizar la API para que realize las conexiones a la DB utilizando este endpoint.

Se utilizo la instancia "db.t3.micro" presente en el free-tier, ademas de un volumen de EBS de 20Gb.

## Dominio

Para el dominio, utilizamos la plataforma [get.tech](https://get.tech/), la cual nos provee de un dominio .tech por 12 meses utilizando el Github Student Pack. Elegimos el nombre [smartpoll.tech](https://smartpoll.tech) ya que se encontraba disponible.

Debido a que deseamos utilizar HTTPS tanto para el frontend como para el backend, debiamos obtener certificados SSL.

### Certificados

Para los certificados, utilizamos el servicio ACM (AWS Certificate Manager), el cual nos provee certificados publicos (no transferibles) gratuitos para utilizar exclusivamente con servicios propios.

<img alt="image" src="https://github.com/user-attachments/assets/1a9738bb-7660-489e-8a59-20375a8a574e" />

Para poder realizar la validacion de que el dominio nos pertenece, debemos crear entradas CNAME indicadas por AWS.

<img alt="image" src="https://github.com/user-attachments/assets/61a6e486-1726-4a29-b5d6-5ab2f00ca849" />

Luego de que ACM valide nuestro dominio, podemos crear entradas CNAME que apunten a los dominios de Cloudfront para el frontend, y ELB para la API. Asi, tenemos los dominios:

- Frontend: smartpoll.tech
- API: api.smartpoll.tech

Para no poseer errores de CORS, el dominio smartpoll.tech debio ser añadido a la configuracion de CORS en la imagen de la API.

Para asegurarnos que siempre las conexiones se realizan a traves de HTTPS y no HTTP, se configuraron politicas de redireccion tanto en Cloudfront como en el ELB. Tambien, debio habilitarse un "listener" nuevo en el Load Balancer:

```terraform
resource "aws_lb_listener" "https_listener" {
  load_balancer_arn = aws_lb.web_lb.arn
  port              = "443"
  protocol          = "HTTPS"
  ssl_policy        = "ELBSecurityPolicy-2016-08"
  certificate_arn   = var.certificate_arn

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.web_tg.arn
  }
}

```

## CI/CD (Github Actions)

Para poder realizar un "build" tanto del Frontend como el Backend, se configuraron Github Actions que escuchan commits a la branch Master en los directorios *backend* y *qr-access-app*. Para el frontend, utilizamos el comando *npm run build* y sincronizamos los archivos del build con el bucket de S3, y luego invalidamos la cache de CloudFront para ver los resultados instantaneamente y no tener que esperar a que se cumpla el TTL.

Para el backend, buildeamos la imagen de Docker con el Dockerfile ya presente, y pusheamos la imagen a nuestro registro de ECR privado. Luego, actualizamos la Task de ECS para que apunte a la nueva image, la cual es "taggeada" con el hash del commit para que su nombre sea unico.

Para cumplir con el "Principle of Least Privilege", se configuro un usuario de IAM especifico, con las politicas necesarias para poder llevar a cabo estas, y solo estas acciones.

<img alt="image" src="https://github.com/user-attachments/assets/4d456d89-a975-4949-a590-b59fb8d93554" />

Las access keys de este usuario, ademas de otras variables de interes para las Actions fueron almacenadas utilizando el apartado de "Secrets" del repositorio de Github.

<img alt="image" src="https://github.com/user-attachments/assets/94a105c2-1f3c-4d0e-8d63-70f149dbff62" />

# 27/09/2025

## Avance

Se implemento un pequeño script en la Raspberry Pi que lee los QR generados en la pagina y los valida utilizando un endpoint de la API.

### Conexion inicial a la Pi

Se conecto el Pendrive proveido por la catedra, utilizando un cargador de 3A como alimentacion y la conexion a la red se realizo mediante un cable RJ45.
Para no tener que utilizar el puerto HDMI y conectarla a un monitor, se realizo la conexion a traves de SSH. Para poder descubrir la IP asignada por el server DHCP, utilicé Winbox para conectarme a mi Router y ver la IP asignada a la placa.

<img alt="image" src="https://github.com/user-attachments/assets/39574b05-39b3-450f-9bd2-58f0f64ef761" />

Alli vemos que se le asigno la IP 192.168.9.52, la cual utilizamos para acceder a traves de SSH.

### Script en Python

Utilizaremos las librerías de OpenCV, Pzybar y Requests. Para instalarlas, ejecutamos los comandos:

```bash
sudo apt update
sudo apt install python3-pip libzbar0
pip3 install opencv-python pyzbar requests
```

Una vez instaladas estas librerias, realizamos el script, el cual es muy simple. Consta de un loop que busca QRs utilizando la camara USB. Si ve un QR valido, lee el contenido asociado a este QR y realiza una request a la API pasando como query este contenido.

```python
import cv2
from pyzbar.pyzbar import decode
import requests
import time

# Inicia la camara
cap = cv2.VideoCapture(0)  # 0 = primera camara USB
api_url = "https://api.smartpoll.tech/api/qr/consume/"

if not cap.isOpened():
    raise Exception("No se pudo abrir la cámara")

print("Esperando QR...")

last_qr = None

try:
    while True:
        ret, frame = cap.read()
        if not ret:
            continue

        # decodifica QR en el frame
        codes = decode(frame)

        for code in codes:
            qr_data = code.data.decode('utf-8')
            if qr_data != last_qr:  # evita repeticiones
                print(f"QR detectado: {qr_data}")
                try:
                    url = api_url + qr_data
                    r = requests.post(url, timeout=5)
                    print(f"Request a {url} -> {r.status_code}")
                    print(r.text)
                except Exception as e:
                    print(f"Error al hacer request: {e}")

                last_qr = qr_data
                time.sleep(2)  # pausa para no saturar

except KeyboardInterrupt:
    print("Saliendo...")
finally:
    cap.release()
    cv2.destroyAllWindows()

```

Una vez terminado el script, se realizo una prueba con el Frontend y la API en local, y se valido de que funciona correctamente.


# 28/09/2025

Se hizo la conexión SSE con el backend. Permitiendo notificar al usuario cuando el código fue correctamente escaneado a través de su dispositivo.

<div align="center">
    <img width="470" height="620" alt="image" src="https://github.com/user-attachments/assets/95a815e8-991c-4f14-9d31-5eebb294540c" />
</div>

### Errores y soluciones

#### Conexión SSE llega a abrirse si el QR esta escaneado

Se contemplo el caso cuando un usuario se loguea luego de escanear el QR. Por la naturaleza del SSE el front no siempre llegaba a detectar que se abría la conexión a tiempo para recibir que el QR fue escaneado. Y se recibia el siguiente error.

<div align="center">
    <img width="1195" height="26" alt="2025-09-27_20:25:48" src="https://github.com/user-attachments/assets/6bfbf29a-131a-4d4e-a820-afefc247705a" />
</div>

#### Solución

Para solucionar este error, el front se encarga de detectar si la conexión fue abierta y aunque no reciba la información del QR scaneado, se presupone que asi fue. (Podría introducir bugs en un futuro, habría que pensar si se debería modificar el back).

```js
  useEffect(() => {
    const token = localStorage.getItem('token')
    if (!token) return

    // SSE con query param
    const eventSource = new EventSourcePolyfill(
      `${apiUrl}/api/qr`,
      {
        headers: {
          Authorization: `Bearer ${token}`,
        },
      }
    )

    let opened = false
    eventSource.onopen = () => {
      if (!opened) {
        console.log('SSE connection opened')
        opened = true
      }
    }

   //...

      } catch (err) {
        console.error('Error parseando SSE:', err)
      }
    })

    eventSource.onerror = (err) => {
      //...
      if (opened) {
        setQrCodeUrl('a')
        setIsScanned(true)
        onScanned()
      }

    }
```
--- 

# 03/10/2025

### Preguntas

- **En nuestro caso, ¿tenemos que incluir la notebook en los materiales?. De alguna forma deberíamos dejar en claro cómo implementamos físicamente el cuarto oscuro.**  
  No, no se debe incluir. Para el proyecto como tal se necesitan dos Raspberry Pi, aunque en nuestra implementación práctica utilizamos una Raspberry y una notebook.  

- **¿En el flujo completo debería incluir los objetivos secundarios (nos referimos a múltiples votaciones)? La imagen actual del flujo de trabajo de SmartPoll no lo contempla.**  
  No, no es necesario para el alcance del proyecto. Está bien especificar únicamente el flujo de una votación.  

- **¿Cuánto hay que desarrollar de los errores en el informe? ¿Todos los que están en la bitácora?**  
  No es necesario incluirlos todos en el informe. Los aspectos más técnicos como pipelines, infraestructura o manejo de excepciones se pueden agregar en un anexo.  

- **La propuesta inicial dice: “El votante presenta su QR-Pase (impreso o en dispositivo móvil).” Nosotros implementamos el del dispositivo móvil, pero para el impreso no sabemos bien si lo podemos hacer desde la Raspberry Pi de la mesa de entrada con un LCD que muestra si el escaneo es válido o no. Eso implicaría modificar el hardware necesario.**  
  Podemos trabajar bajo supuestos, por ejemplo que el votante dispone de un dispositivo móvil compatible con nuestra aplicación.  

- **¿Qué es el TAV?**  
  El TAV (Token de Autorización de Voto) se genera cuando la Raspberry de Mesa de Entrada (RME) valida el QR-Pase y comunica a la Raspberry de Cuarto Oscuro (RCO) que se puede votar. La RCO emite un TAV firmado digitalmente con validez de 10 minutos, que habilita al votante a emitir su voto. Al registrar el voto, se comprueba que el TAV siga vigente, se sube a la blockchain y la RME queda habilitada para permitir el ingreso del siguiente votante.  

---

# 04/10/2025

### Avance

Se llevó a cabo el desarrollo de la interfaz de votación que estará presente en el cuarto oscuro. Se optó por desarrollar la aplicación utilizando las mismas tecnologías de frontend que se emplearon para la interfaz del QR, con el objetivo de mantener consistencia y reusar conocimientos del equipo.

### Justificación de decisiones

Luego de discutir los requerimientos con el equipo, se decidió que la generación del Token Anónimo de Votación (TAV) sería responsabilidad de la Raspberry del cuarto oscuro. Para ello, se implementó un pequeño webserver que se conecta al frontend de votación mediante Server-Sent Events (SSE), notificando al front cuando un votante está autorizado y enviándole el TAV correspondiente.

Inicialmente se consideró implementar la aplicación con Next.js, pero tras revisar la documentación y analizar sus propósitos, se concluyó que no era la opción más adecuada para el caso de uso. Finalmente se optó por un frontend con Vite, acompañado de un webserver simple con Node.js + Express, y se utiliza Redis para almacenar los TAVs de manera temporal hasta que caduquen.

### Errores y soluciones

#### Docker cannot replace directory

Se diseñó todo el ecosistema utilizando Docker, de manera que se pueda levantar fácilmente todo lo que corre en la segunda Raspberry. Durante la configuración del docker-compose se detectó un conflicto:

<div align="center"> <img width="1289" height="362" alt="2025-10-04_11:12:04" src="https://github.com/user-attachments/assets/99b94622-2e5c-42b7-aea7-370c817cce66" /> </div>

El problema se originaba porque en el `Dockerfile` del webserver se copiaba todo el contenido de la carpeta, incluyendo dependencias locales (node_modules), lo que generaba conflictos con las dependencias instaladas dentro del contenedor. 

#### Solución 

La solución consistió en agregar un `.dockerignore`, indicando que se debía ignorar la carpeta de node_modules, evitando así la duplicación y los conflictos.

El webserver corre en red local, permitiendo que otros equipos conectados a la misma puedan hacerle peticiones. Esto se implementó específicamente para que la Raspberry de entrada pueda notificar a la del cuarto oscuro cuando un votante se presenta, iniciando automáticamente el flujo de votación.

### Pendientes:

- Implementar mecanismos de seguridad que aseguren que únicamente el dispositivo autorizado (la Raspberry de entrada) pueda comunicarse con el webserver del cuarto oscuro.

- Integración con la gestión de votos y blockchain, para asegurar la trazabilidad y permanencia de los votos emitidos.



___

# 16/10/2025

### Avance

- Se añadió la estructura base de la blockchain del proyecto.
- Se desarrolló el chaincode en TypeScript, incluyendo la lógica para prevenir TAVs duplicados, registrar nuevos votos y consultar todos los votos.
- Se creó un script que automatiza el proceso de despliegue de la red blockchain.


### Como levantar la Blockchain

1. **Bajar red existente**

   ```bash
   ./test-network/network.sh down
   ```

2. **Levantar red con canal, CA y CouchDB**

   ```bash
   ./test-network/network.sh up createChannel -ca -s couchdb
   ```

3. **Desplegar chaincode TypeScript**

   ```bash
   ./test-network/network.sh deployCC -ccn basic -ccp ../chaincode-typescript/ -ccl typescript
   ```

4. **Configurar entorno para Org1**

   ```bash
   cd test-network
   export PATH=${PWD}/../bin:$PATH
   export FABRIC_CFG_PATH=${PWD}/../config/
   export CORE_PEER_TLS_ENABLED=true
   export CORE_PEER_LOCALMSPID="Org1MSP"
   export CORE_PEER_TLS_ROOTCERT_FILE=${PWD}/organizations/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt
   export CORE_PEER_MSPCONFIGPATH=${PWD}/organizations/peerOrganizations/org1.example.com/users/Admin@org1.example.com/msp
   export CORE_PEER_ADDRESS=localhost:7051
   ```

5. **Invocar función InitLedger**

   ```bash
   peer chaincode invoke \
     -o localhost:7050 \
     --ordererTLSHostnameOverride orderer.example.com \
     --tls \
     --cafile "${PWD}/organizations/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem" \
     -C mychannel -n basic \
     --peerAddresses localhost:7051 \
     --tlsRootCertFiles "${PWD}/organizations/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt" \
     --peerAddresses localhost:9051 \
     --tlsRootCertFiles "${PWD}/organizations/peerOrganizations/org2.example.com/peers/peer0.org2.example.com/tls/ca.crt" \
     -c '{"function":"InitLedger","Args":[]}'
   ```

6. **(Opcional) Consultar datos iniciales**

   ```bash
   peer chaincode query -C mychannel -n basic -c '{"function":"GetAllVotes","Args":[]}'
   ```

> **Nota:** Todo este paso a paso puede ejecutarse automáticamente corriendo el script [init.sh](https://github.com/tpII/2025-G3-SmartPoll/blockchain/fabric-chain/init.sh).

---

# 2025-10-27

## Avance

Se desarrolló la integración entre el servidor web (basado en Express) y la red de Hyperledger Fabric, habilitando la emisión y auditoría de votos sobre una blockchain permisionada.

La red Fabric y el webserver corren en contenedores separados dentro del mismo entorno Docker, comunicándose a través de la red interna. Esta configuración permite acceder directamente a las credenciales y certificados de la organización sin depender de un sistema de identidad externo.

El webserver expone endpoints HTTP que permiten emitir un voto y consultar los resultados. Internamente utiliza un módulo cliente (“VotingClient”) que gestiona la conexión al gateway de Fabric, incluyendo la inicialización de certificados, la conexión gRPC y la ejecución de transacciones sobre el contrato inteligente.

Se desarrolló el contrato inteligente (“VoteContract”) que define las operaciones básicas del sistema: creación de votos, lectura del ledger, verificación de existencia y conteo total. Se implementó un control de permisos que restringe la creación y conteo de votos exclusivamente a la entidad administradora, mientras que el resto de las organizaciones pueden mantener nodos participantes con capacidad de lectura y verificación.

### Justificación de decisiones

- Separación de contenedores: se mantuvo el webserver y la red Fabric en entornos distintos para reproducir el esquema de despliegue real, donde el servidor de aplicación y la infraestructura blockchain pueden residir en dominios o máquinas diferentes.

- Control de acceso en el contrato: se impuso que solo el administrador pueda emitir y contar votos para preservar la integridad del proceso electoral.

- Un canal por elección: el uso de canales independientes permite aislar los procesos electorales y limitar la visibilidad entre organizaciones, evitando contaminación de datos y simplificando auditorías.

- Comunicación local: aunque actualmente todo corre en la misma máquina, el modelo de conexión es equivalente al que se usaría en un entorno distribuido, con el webserver autenticándose mediante certificados de la organización.

# 2025-11-18

## Avance

Se agregó una sincronización entre el webserver y la Raspberry Pi. Ahora el webserver cuando se inicia, se queda esperando hasta detectar una conexión de la Raspberry Pi. Además luego de emitir un voto, vuelve a habilitar a la Raspberry Pi para que pueda scanear otro QR.

# 2025-12-02

## Problemas

Al intentar levantar la red blockchain se detectaron problemas que impedían que la infraestructura iniciara correctamente. El inconveniente surgió de un día para el otro, sin que se hubieran realizado cambios en la configuración ni en el código respecto a lo que ya se tenía funcionando.

Durante el análisis se probaron distintas alternativas y configuraciones hasta identificar que el problema estaba relacionado con una actualización automática de Docker a la versión 29, la cual resultó incompatible con la infraestructura de Hyperledger Fabric utilizada.

Como solución, se realizó un downgrade de Docker a la versión 28.5.2, permitiendo levantar nuevamente la red blockchain y continuar con el desarrollo con normalidad.