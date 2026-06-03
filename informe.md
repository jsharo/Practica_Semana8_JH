# Práctica N°8: Automatización y Optimización de Microservicios Backend con Docker Multi-stage y Compose

## 1. Título
Automatización del ciclo de construcción, empaquetado y orquestación de un microservicio Spring Boot con persistencia PostgreSQL utilizando Docker Compose y arquitecturas Multi-stage.

## 2. Tiempo de duración
120 minutos

## 3. Fundamentos

En esta práctica trabajamos con Docker Compose y Multi-stage builds. Para entender bien lo que hicimos, primero hay que saber qué es cada cosa.

### ¿Qué es Docker Compose y por qué se usa?

Según Fernández (s.f.), "Docker Compose es una extensión de Docker que permite trabajar con varios contenedores de forma simultánea haciendo que estos se conecten y relacionen entre sí de la forma en la que tú decidas". Esto es súper útil porque muchas aplicaciones necesitan más de un microservicio (por ejemplo, un backend, una base de datos y un panel de administración). La idea de Docker es que cada contenedor ejecute un único proceso, entonces si tenemos varios servicios, necesitamos varios contenedores. Docker Compose nos ayuda a manejar todos juntos.

El mismo autor explica que si no usamos Docker Compose, podríamos poner varios servicios en un mismo contenedor, pero eso es muy delicado: "si uno de los dos servicios fallase, fallarían todos los servicios. Además, sería poco escalable". Con Docker Compose, en cambio, podemos definir cómo se relacionan los contenedores y, si uno falla, los otros pueden seguir funcionando.

### ¿Cómo funciona Docker Compose?

Para usar Docker Compose necesitamos crear un archivo `compose.yaml` (o `docker-compose.yml`). Fernández (s.f.) indica que este archivo tiene varias secciones importantes:

- **Servicios (Requerido)**: Aquí definimos cada contenedor. Para cada servicio podemos especificar cosas como la imagen, los puertos, las variables de entorno, las dependencias (`depends_on`), etc.
- **Redes**: Es la capa que permite conectar los servicios entre sí. Por ejemplo, el backend necesita comunicarse con la base de datos. Con las redes, Docker crea un DNS interno para que los servicios se encuentren usando su nombre (como `postgres-db`) en lugar de una IP.
- **Volúmenes**: Sirven para persistir la información. Si no usamos volúmenes, cuando el contenedor se elimina se pierden todos los datos. Con un volumen, la base de datos guarda su información de forma segura.

### Inyección segura de credenciales

Algo muy importante que aprendimos es que no debemos escribir contraseñas directamente en el código. Fernández (s.f.) recomienda usar archivos `.env` porque "facilita mucho no filtrar las contraseñas a lugares sensibles, como puede ser Docker. Añadir las contraseñas directamente en el código no es una buena práctica". El flujo que usamos fue:

1. Creamos un archivo `.env` con las credenciales.
2. En `docker-compose.yml` referenciamos esas variables.
3. La aplicación Spring Boot las recibe como variables de entorno.

### Multi-stage Builds (Construcción Multi-etapa)

Para la parte del backend, usamos una técnica llamada Multi-stage builds. Según la guía de Walker (2025), "las compilaciones multietapa permiten utilizar recursos de varias imágenes base en una única compilación de Docker, como un sistema de compilación, herramientas de prueba y, posteriormente, un entorno de ejecución independiente".

¿Qué significa esto en la práctica? Que podemos tener un Dockerfile con varias etapas:
- Una primera etapa (builder) usa una imagen pesada con Maven y JDK para compilar el código y generar el archivo `.jar`.
- Una segunda etapa (final) usa una imagen liviana solo con JRE, y copia únicamente el `.jar` de la etapa anterior.

El beneficio principal es que la imagen final es mucho más pequeña y segura, porque no incluye herramientas de compilación que no hacen falta en producción. Como dice Walker (2025), "la imagen final puede usar una imagen base ligera y luego copiar selectivamente los archivos necesarios de las etapas de compilación anteriores".

## 4. Conocimientos previos
Para hacer esta práctica necesitaba saber:
- Comandos básicos de Linux y Docker.
- Qué es YAML y cómo se estructura.
- Cómo funciona Spring Boot y la inyección de variables de entorno.
- Idea general de qué es un Dockerfile.

## 5. Objetivos a alcanzar
- Crear un `docker-compose.yml` con 3 servicios: PostgreSQL, pgAdmin y el backend Spring Boot.
- Usar un archivo `.env` para manejar las credenciales de forma segura.
- Aplicar Multi-stage builds en el Dockerfile para reducir el tamaño de la imagen.
- Aprender a depurar errores comunes de redes y ejecución en Docker.

## 6. Equipo necesario
- Mi computadora portátil.
- Docker Desktop instalado y funcionando.
- Terminal Warp conectada a Ubuntu en WSL 2.

## 7. Material de apoyo
- Fernández, A. (s.f.). *Tutorial Docker Compose*. AnderFernandez. https://anderfernandez.com/blog/tutorial-docker-compose/
- Walker, J. (2025). Docker Multistage Builds: How to Optimize Your Images. Spacelift.https://spacelift.io/blog/docker-multistage-builds#what-are-multistage-docker-image-builds
- Código base del microservicio: `tendencias-mar22-security`.

## 8. Procedimiento

### Paso 1: Preparar el entorno
Abrí la terminal Warp en Ubuntu y me ubiqué en la carpeta del proyecto de la Semana 8 (`~/Practica_Semana8/tendencias-mar22-security`). Verifiqué que estuviera todo bien con Git.

### Paso 2: Crear el archivo `.env`
En la raíz del proyecto creé un archivo llamado `.env` para guardar todas las credenciales. Esto es importante para no tener contraseñas escritas directamente en el código. El archivo quedó así:

``env
POSTGRES_USER=postgres_user
POSTGRES_PASSWORD=secure_password_2026
POSTGRES_DB=security_db

DB_SERVER=postgres-db
DB_PORT=5432
DB_NAME=security_db
DB_USER=postgres_user
DB_PASSWORD=secure_password_2026

### Paso 4:Primer error - Problema con la red
Quise probar compilar la aplicación usando un contenedor efímero de Maven con este comando:
docker run -it --rm --name my-maven-project --network db_default -v .:/usr/src/mymaven -w /usr/src/mymaven maven:3.9-eclipse-temurin-21 mvn clean package

Error: Me salió network db_default not found.
<div align="center">
  <img src="Captura1.png" width="800px" alt="Error Red" />
  <p><em>Figura 2. Validación de la interfaz en React compilada nativamente en el navegador.</em></p>
</div>

**Evidencia de la captura:** En esta imagen se ve la terminal mostrando el mensaje de error. El problema fue que intenté usar una red llamada db_default que no existía. Las redes de Docker Compose no se crean hasta que ejecutamos docker compose up. Para resolverlo, más adelante dejé que Docker Compose creara la red automáticamente. 

### Paso 5: Segundo error - Problema con Java
Forcé la creación de una imagen local llamada myapp y luego intenté ejecutar el contenedor del backend por separado:
docker run -d --name security-backend --network practica_semana8_red-security --env-file ../.env -p 8081:8081 myapp

Error: El contenedor falló con stat /usr/bin/java: no such file or directory.

<div align="center">
  <img src="Captura2.png" width="800px" alt="Error con Java" />
  <p><em>Figura 2. Validación de la interfaz en React compilada nativamente en el navegador.</em></p>
</div>

**Evidencia de la captura:** Esta captura muestra el error que indica que no encuentra el ejecutable de Java. Esto pasó porque mi imagen base no tenía un JRE instalado. El ENTRYPOINT del contenedor intentaba ejecutar java pero ese binario no existía en la imagen. Esto me hizo entender que necesitaba una imagen que sí incluyera Java.

### Paso 6: Solución con Dockerfile Multi-stage
Para corregir los problemas anteriores, creé un Dockerfile usando Multi-stage build. Usé una imagen liviana con Java 21 para la etapa final. El archivo quedó así:

# --- ETAPA 1: Compilación de Código Fuente ---
FROM maven:3.9-eclipse-temurin-21-alpine AS builder
WORKDIR /build

# Copiar el POM y descargar dependencias en caché
COPY pom.xml .
RUN mvn dependency:go-offline -B

# Copiar código fuente y compilar el binario .jar
COPY src ./src
RUN mvn clean package -DskipTests

# --- ETAPA 2: Entorno de Ejecución Ligero y Seguro ---
FROM eclipse-temurin:21-alpine
WORKDIR /app

# Copiar únicamente el binario compilado de la etapa anterior
COPY --from=builder /build/target/security-0.0.1-SNAPSHOT.jar app.jar

EXPOSE 8081
ENTRYPOINT ["java", "-jar", "app.jar"]


### Paso 7: Crear el archivo docker-compose.yml

Luego creé el archivo docker-compose.yml en la raíz del proyecto. Definí tres servicios: la base de datos PostgreSQL, pgAdmin para administrarla visualmente, y mi backend. También definí una red llamada red-security y dos volúmenes para persistir los datos.

version: '3.8'

services:
  postgres-db:
    image: postgres:15-alpine
    container_name: postgres-db
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - red-security
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $$POSTGRES_USER -d $$POSTGRES_DB"]
      interval: 5s
      timeout: 5s
      retries: 5

  pgadmin:
    image: dpage/pgadmin4
    container_name: pgadmin-web
    environment:
      PGADMIN_DEFAULT_EMAIL: admin@empresa.com
      PGADMIN_DEFAULT_PASSWORD: admin_password
    ports:
      - "8080:80"
    volumes:
      - pgadmin_data:/var/lib/pgadmin
    networks:
      - red-security
    depends_on:
      - postgres-db

  security-backend:
    build:
      context: ./tendencias-mar22-security
      dockerfile: Dockerfile
    container_name: security-backend
    ports:
      - "8081:8081"
    environment:
      DB_SERVER: ${DB_SERVER}
      DB_PORT: ${DB_PORT}
      DB_NAME: ${DB_NAME}
      DB_USER: ${DB_USER}
      DB_PASSWORD: ${DB_PASSWORD}
    networks:
      - red-security
    depends_on:
      postgres-db:
        condition: service_healthy

volumes:
  postgres_data:
  pgadmin_data:

networks:
  red-security:
    name: red-security


### Paso 8: Desplegar todo con Docker Compose
Finalmente, ejecuté el comando para construir y levantar todos los servicios en segundo plano:
docker compose up --build -d


<div align="center">
  <img src="Captura3.png" width="800px" alt="Despliegue de los servicios" />
  <p><em>Despliegue de los servicios.</em></p>
</div>

**Evidencia de la captura:** En esta imagen se ve la terminal después de ejecutar el comando. Se puede observar cómo Docker Compose empieza a construir la imagen del backend (usando el Multi-stage build), luego levanta los tres contenedores y todos cambian a estado "Started". Fue muy gratificante ver que todo funcionaba después de los errores anteriores.


<div align="center">
  <img src="Captura4.png" width="800px" alt="Logs del Backend" />
  <p><em>Logs del Backend</em></p>
</div>

**Evidencia de la captura:** Esta captura muestra los logs del contenedor security-backend cuando ejecuté docker compose logs -f security-backend. Se ven las líneas de Spring Boot donde la aplicación inicia, se conecta a la base de datos (después de que el healthcheck de PostgreSQL pasó), y queda escuchando en el puerto 8081. Ver los mensajes en verde de "Started" me dio la tranquilidad de que todo estaba bien.



## 9. Resultados esperados
Después de seguir todos los pasos, pude comprobar que todo funcionaba correctamente. Estos fueron los resultados:
<div align="center">
  <img src="Captura5.png" width="800px" alt="Interfaz pgAdmin" />
  <p><em>Interfaz pgAdmin</em></p>
</div>

**Evidencia de la captura:** En esta imagen se ve el navegador en http://localhost:8080 mostrando el panel de pgAdmin. Inicié sesión con las credenciales que configuré (admin@empresa.com / admin_password) y luego registré un nuevo servidor. Para conectarme a la base de datos usé el host postgres-db (el nombre del servicio en Docker Compose) en lugar de una IP. ¡Funcionó a la primera! Eso muestra que el DNS interno de Docker estaba resolviendo correctamente.

<div align="center">
  <img src="Captura6.png" width="800px" alt="Interfaz pgAdmin" />
  <p><em>Interfaz pgAdmin</em></p>
</div>

**Evidencia de la captura:** La última captura muestra el navegador en http://localhost:8081/users. El backend respondió con un JSON mostrando una lista de usuarios. Esto confirma que:

- La aplicación se levantó correctamente.

- Las credenciales se inyectaron bien desde el .env.

- La comunicación con PostgreSQL funcionó sin problemas.

- El Multi-stage build produjo una imagen funcional.

## 10. Bibliografía
Fernández, A. (s.f.). Tutorial Docker Compose. AnderFernandez. https://anderfernandez.com/blog/tutorial-docker-compose/

Walker, J. (2025). Docker Multistage Builds: How to Optimize Your Images. Spacelift. https://spacelift.io/blog/docker-multistage-builds#what-are-multistage-docker-image-builds
