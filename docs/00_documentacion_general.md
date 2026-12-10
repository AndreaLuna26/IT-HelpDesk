# Documentación de HelpDesk.java

## 1. Descripción general

`HelpDesk.java` es el archivo principal de la aplicación IT HelpDesk. Se encarga de gestionar un sistema de incidencias informáticas mediante un servidor HTTP desarrollado en Java.

La aplicación permite crear, consultar, actualizar el estado y eliminar incidencias. Además, almacena los datos en un archivo local para conservar la información aunque el servidor se detenga.

El servidor utiliza la dirección `http://localhost:8080` para permitir el acceso a la aplicación desde el navegador.

## 2. Librerías importadas

El programa utiliza diferentes librerías de Java para gestionar el servidor, los archivos, las conexiones y los datos.

- `com.sun.net.httpserver.*`: permite crear y gestionar el servidor HTTP y sus peticiones.
- `java.net.*`: proporciona herramientas para trabajar con direcciones, conexiones y parámetros de las peticiones.
- `java.nio.file.*`: permite gestionar archivos y directorios.
- `java.nio.charset.StandardCharsets`: establece la codificación UTF-8.
- `java.io.*`: permite realizar operaciones de entrada y salida.
- `java.util.*`: proporciona estructuras de datos y utilidades como mapas, listas, conjuntos y UUID.

## 3. Estructura principal

### 3.1. Clase HelpDesk

Es la clase principal del programa. Contiene toda la lógica necesaria para iniciar el servidor, gestionar las incidencias, procesar las peticiones HTTP y guardar los datos.

### 3.2. Registro Ticket

```java
record Ticket(String id, String title, String description, String priority, String status) {}
```

Define la estructura de una incidencia mediante cinco atributos:

- `id`: identificador único de la incidencia.
- `title`: título de la incidencia.
- `description`: descripción del problema.
- `priority`: prioridad asignada.
- `status`: estado actual de la incidencia.

Se utiliza un `record` para almacenar los datos de forma sencilla e inmutable.

## 4. Variables y estructuras de datos

### 4.1. Rutas de almacenamiento

```java
static final Path DATA = Path.of("data", "tickets.tsv");
static final Path WEB = Path.of("src/main/resources/web");
```

- `DATA`: indica la ubicación del archivo donde se almacenan las incidencias.
- `WEB`: indica la carpeta donde se encuentran los archivos de la interfaz web, como HTML, CSS y JavaScript.

### 4.2. Colección de incidencias

```java
static final Map<String, Ticket> tickets = new LinkedHashMap<>();
```

Almacena todas las incidencias en memoria.

Utiliza un `LinkedHashMap`, que permite acceder a cada incidencia mediante su identificador y conservar el orden de inserción.

### 4.3. Prioridades permitidas

```java
static final Set<String> priorities = Set.of("Baja", "Media", "Alta");
```

Define las tres prioridades que puede tener una incidencia:

- Baja.
- Media.
- Alta.

### 4.4. Estados permitidos

```java
static final Set<String> statuses = Set.of("Iniciando", "En proceso", "Finalizado");
```

Define los estados permitidos para actualizar una incidencia:

- Iniciando.
- En proceso.
- Finalizado.

## 5. Métodos principales

### 5.1. Método main()

```java
public static void main(String[] args) throws IOException
```

Es el punto de entrada de la aplicación.

Sus funciones son:

1. Ejecutar `load()` para cargar las incidencias guardadas.
2. Crear el servidor HTTP en la dirección `127.0.0.1` y el puerto `8080`.
3. Registrar la ruta `/api/tickets` para gestionar las peticiones de la API.
4. Registrar la ruta `/` para mostrar la interfaz web.
5. Iniciar el servidor mediante `server.start()`.

Una vez iniciado, muestra por consola la dirección de acceso:

`http://localhost:8080`

### 5.2. Método encode()

```java
static String encode(String s)
```

Convierte una cadena de texto a Base64 utilizando la codificación UTF-8.

Se utiliza para almacenar los títulos y las descripciones de las incidencias sin que los caracteres especiales interfieran con la estructura del archivo TSV.

### 5.3. Método decode()

```java
static String decode(String s)
```

Realiza la operación inversa a `encode()`.

Convierte una cadena codificada en Base64 a su texto original utilizando UTF-8.

### 5.4. Método load()

```java
static void load() throws IOException
```

Se encarga de cargar las incidencias almacenadas en el archivo `tickets.tsv`.

Su funcionamiento es:

1. Comprueba si existe el archivo.
2. Lee todas sus líneas.
3. Divide cada línea utilizando tabuladores.
4. Comprueba que cada registro tenga cinco campos.
5. Decodifica el título y la descripción.
6. Crea un objeto `Ticket`.
7. Guarda cada incidencia en el mapa `tickets`.

Este método permite recuperar la información cuando se inicia la aplicación.

### 5.5. Método save()

```java
static void save(Map<String, Ticket> next) throws IOException
```

Guarda las incidencias en el archivo `tickets.tsv`.

Sus funciones son:

1. Crear el directorio `data` si no existe.
2. Preparar una lista con todas las incidencias.
3. Codificar el título y la descripción en Base64.
4. Separar los campos mediante tabuladores.
5. Escribir la información en un archivo temporal llamado `tickets.tmp`.
6. Sustituir el archivo original por el temporal.
7. Actualizar el mapa de incidencias en memoria.

De esta manera, los cambios realizados se conservan en el almacenamiento local.

### 5.6. Método q()

```java
static String q(String s)
```

Convierte una cadena de texto en una cadena válida para JSON.

Se encarga de escapar determinados caracteres, como las comillas, las barras invertidas y los caracteres de control.

Esto permite construir respuestas JSON correctamente.

### 5.7. Método json()

```java
static String json(Ticket t)
```

Convierte un objeto `Ticket` en una representación JSON.

Incluye los cinco campos de la incidencia:

- id.
- title.
- description.
- priority.
- status.

Se utiliza para enviar las incidencias al cliente mediante la API.

### 5.8. Método form()

```java
static Map<String,String> form(HttpExchange x)
```

Procesa los datos recibidos en el cuerpo de una petición HTTP.

Sus funciones son:

1. Leer el contenido de la petición.
2. Limitar el tamaño máximo a 16.384 bytes.
3. Dividir los parámetros recibidos.
4. Decodificar sus nombres y valores.
5. Guardarlos en un `HashMap`.

Permite obtener los datos necesarios para crear incidencias o modificar su estado.

### 5.9. Método send()

```java
static void send(HttpExchange x, int code, String type, byte[] bytes)
```

Se encarga de enviar una respuesta HTTP al cliente.

Recibe:

- `x`: objeto que representa la petición HTTP.
- `code`: código de respuesta HTTP.
- `type`: tipo de contenido.
- `bytes`: contenido que se enviará.

También establece la cabecera `X-Content-Type-Options` con el valor `nosniff`.

### 5.10. Método reply()

```java
static void reply(HttpExchange x, int code, String s)
```

Envía una respuesta con contenido JSON.

Utiliza el método `send()` para establecer el código HTTP y enviar el contenido codificado en UTF-8.

### 5.11. Método error()

```java
static void error(HttpExchange x, int code, String s)
```

Se utiliza para enviar mensajes de error en formato JSON.

La respuesta contiene un atributo `error` con la descripción del problema.

## 6. Gestión de la API REST

### 6.1. Método api()

```java
static synchronized void api(HttpExchange x) throws IOException
```

Es el método encargado de gestionar las peticiones relacionadas con las incidencias.

Es un método sincronizado para evitar que varias peticiones modifiquen simultáneamente los datos compartidos.

La API utiliza diferentes métodos HTTP para realizar las operaciones CRUD.

### 6.2. Consultar incidencias (GET)

Ruta:

`GET /api/tickets`

Devuelve todas las incidencias almacenadas en el sistema en formato JSON.

Si no existen incidencias, devuelve una lista vacía.

### 6.3. Crear una incidencia (POST)

Ruta:

`POST /api/tickets`

Permite registrar una nueva incidencia.

Recibe los siguientes datos:

- `title`: título de la incidencia.
- `description`: descripción del problema.
- `priority`: prioridad de la incidencia.

Antes de crearla, comprueba que:

- El título no esté vacío y no supere los 100 caracteres.
- La descripción no esté vacía y no supere los 1.000 caracteres.
- La prioridad sea Baja, Media o Alta.

Si los datos son correctos:

1. Genera un identificador único mediante UUID.
2. Crea un nuevo objeto `Ticket`.
3. Asigna inicialmente el estado `Abierta`.
4. Añade la incidencia al mapa.
5. Guarda los cambios en el archivo.
6. Devuelve la incidencia creada con el código HTTP 201.

### 6.4. Actualizar el estado (PATCH)

Ruta:

`PATCH /api/tickets/{id}`

Permite modificar el estado de una incidencia concreta.

Recibe el nuevo estado mediante el parámetro `status`.

Comprueba que el estado pertenezca a los valores permitidos:

- Iniciando.
- En proceso.
- Finalizado.

Si es válido, crea una nueva instancia de `Ticket` conservando los demás datos y actualizando únicamente el estado.

Después guarda los cambios y devuelve la incidencia actualizada.

### 6.5. Eliminar una incidencia (DELETE)

Ruta:

`DELETE /api/tickets/{id}`

Permite eliminar una incidencia utilizando su identificador.

Si existe:

1. Elimina la incidencia del mapa.
2. Guarda los cambios en el archivo.
3. Devuelve una respuesta JSON indicando que la operación se ha realizado correctamente.

### 6.6. Gestión de errores

El método `api()` también controla diferentes situaciones:

- Código 400: datos incorrectos o inválidos.
- Código 404: incidencia o ruta no encontrada.
- Código 405: método HTTP no permitido.
- Código 500: error de almacenamiento.

Al finalizar cada petición, se cierra la conexión HTTP mediante `x.close()`.

## 7. Gestión de la interfaz web

### 7.1. Método web()

```java
static void web(HttpExchange x) throws IOException
```

Se encarga de servir los archivos necesarios para mostrar la interfaz web en el navegador.

Documento actualizado 