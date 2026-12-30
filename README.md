# Kata 5 - Balanceo de carga dinámico con NGINX y Consul

## 1. Descripción del proyecto

Este proyecto corresponde a la práctica **Kata 5**, cuyo objetivo es implementar un sistema de balanceo de carga dinámico utilizando **NGINX y Consul**.

La aplicación está formada por dos servicios independientes:

- **Fibonacci Service:** proporciona operaciones relacionadas con la sucesión de Fibonacci.
- **Prime Service:** proporciona operaciones relacionadas con los números primos.

Cada servicio dispone de varias instancias que se registran en Consul. NGINX actúa como punto de entrada y distribuye las peticiones entre las instancias disponibles.

La configuración permite que NGINX descubra dinámicamente las instancias registradas en Consul, sin necesidad de modificar manualmente la configuración ni reiniciar NGINX cuando cambia la disponibilidad de los servicios.

## 2. Objetivos

Los objetivos principales de la práctica son:

- Implementar dos servicios independientes.
- Desplegar varias réplicas de cada servicio.
- Registrar las instancias en Consul.
- Utilizar Consul para descubrir dinámicamente los servicios disponibles.
- Configurar NGINX como balanceador de carga.
- Distribuir las peticiones entre las distintas instancias.
- Automatizar el despliegue mediante un script.
- Verificar el funcionamiento del sistema mediante clientes que realizan múltiples peticiones.

## 3. Tecnologías utilizadas

| Tecnología | Versión / uso |
|---|---|
| Java | JDK 25 |
| Maven | Gestión y compilación |
| Javalin | 7.2.4 |
| Gson | 2.14.0 |
| NGINX | Versión estable compatible con resolución dinámica |
| Consul | 2.1.0 |
| Docker | Ejecución de infraestructura |
| Docker Compose | Orquestación de contenedores |
| Git | Control de versiones |

## 4. Arquitectura del sistema

La arquitectura está formada por dos grupos de servicios, un sistema de descubrimiento y un balanceador de carga.

Cada grupo tiene tres instancias:

**Fibonacci Service**
- f1: puerto 8081.
- f2: puerto 8082.
- f3: puerto 8083.

**Prime Service**
- p1: puerto 8084.
- p2: puerto 8085.
- p3: puerto 8086.

Consul mantiene el registro de las instancias y permite que NGINX conozca los destinos disponibles.

NGINX escucha en el puerto 8080 y distribuye las peticiones según la ruta solicitada.

### Esquema de arquitectura

```text
                    CLIENTES
                       |
                       |
                 NGINX :8080
                       |
             +---------+---------+
             |                   |
       /api/v1/fibonacci/   /api/v1/primes/
             |                   |
       Fibonacci Service     Prime Service
             |                   |
       +-----+-----+        +----+----+
       |     |     |        |    |    |
      f1    f2    f3       p1   p2   p3
     8081  8082  8083     8084 8085 8086
       |     |     |        |    |    |
       +-----+-----+        +----+----+
             |                   |
             +---------+---------+
                       |
                     CONSUL
                    :8500
                    :8600
```

El puerto 8500 corresponde a la API HTTP de Consul y el puerto 8600 al servicio DNS.

## 5. Estructura del proyecto

La estructura principal del repositorio es:

```text
kata5/
│
├── fibonacci-client/
│   └── src/main/java/kata5/
│       └── Main.java
│
├── fibonacci-service/
│   └── src/main/java/kata5/
│       ├── Main.java
│       └── Webservice.java
│
├── prime-client/
│   └── src/main/java/kata5/
│       └── Main.java
│
├── prime-service/
│   └── src/main/java/kata5/
│       ├── Main.java
│       └── Webservice.java
│
├── load-balancer/
│   ├── compose.yaml
│   ├── start.sh
│   └── webservice.conf
│
└── README.md
```

### Descripción de los módulos

**fibonacci-service**

Implementa el servicio encargado de procesar las peticiones relacionadas con Fibonacci. Permite iniciar distintas instancias identificadas individualmente.

**fibonacci-client**

Cliente encargado de realizar peticiones al servicio Fibonacci a través del balanceador de carga.

**prime-service**

Implementa el servicio encargado de procesar las peticiones relacionadas con números primos. También permite iniciar varias instancias independientes.

**prime-client**

Cliente que realiza peticiones al servicio de números primos a través de NGINX.

**load-balancer**

Contiene los archivos necesarios para desplegar y configurar la infraestructura:

- `compose.yaml`: configuración de los contenedores.
- `start.sh`: script de arranque de la infraestructura y las instancias de los servicios.
- `webservice.conf`: configuración de NGINX para el balanceo y el descubrimiento dinámico mediante Consul.

## 6. Configuración del balanceador de carga

NGINX funciona como punto de entrada para los dos servicios.

Las rutas utilizadas son:

| Servicio | Ruta | Puerto de entrada |
|---|---|---|
| Fibonacci | `/api/v1/fibonacci/` | 8080 |
| Prime | `/api/v1/primes/` | 8080 |

Cada ruta está asociada a un upstream diferente.

### Descubrimiento dinámico con Consul

Las instancias se registran en Consul utilizando los siguientes nombres de servicio:

- `fibonacci_service_v1`
- `prime_service_v1`

NGINX utiliza el DNS de Consul para resolver las instancias disponibles.

La configuración emplea los mecanismos `zone`, `resolver` y `resolve`, que permiten actualizar dinámicamente los destinos del upstream.

De esta manera, cuando cambia el conjunto de instancias registradas, NGINX puede actualizar los destinos sin necesidad de editar manualmente el archivo de configuración ni reiniciar el balanceador.

También se utilizan comprobaciones de salud mediante el endpoint `/health`.

## 7. Ejecución del proyecto

### 7.1. Requisitos previos

Antes de ejecutar el proyecto es necesario disponer de:

- JDK 25 instalado.
- Maven instalado.
- Docker Desktop instalado y en ejecución.
- Docker Compose disponible.
- Git Bash en Windows, para ejecutar el script Bash.

Es importante que Docker Desktop esté iniciado antes de ejecutar el despliegue.

### 7.2. Compilación de los servicios

Desde la raíz del proyecto se deben compilar los servicios para generar los archivos JAR.

En IntelliJ IDEA:

1. Abrir el proyecto.
2. Acceder al módulo `fibonacci-service`.
3. Abrir Maven → Lifecycle.
4. Ejecutar `package`.
5. Repetir el procedimiento con `prime-service`.


Los archivos JAR generados son utilizados posteriormente por el script de arranque.

### 7.3. Arranque de la infraestructura y las instancias

Una vez compilados los servicios y con Docker Desktop en ejecución, abrir **Git Bash**.

Situarse en el directorio `load-balancer`:

```bash
cd /c/Users/su_usuario/IdeaProjects/kata5/load-balancer
```

Ejecutar el script:

```bash
bash ./start.sh
```

El script realiza las siguientes operaciones:

1. Levanta los contenedores definidos en `compose.yaml`.
2. Espera a que los servicios de infraestructura estén preparados mediante `docker compose up -d --wait`.
3. Inicia tres instancias del servicio Fibonacci.
4. Inicia tres instancias del servicio Prime.
5. Mantiene los procesos en ejecución mediante `wait`.

Las instancias se identifican de la siguiente manera:

| Servicio | Instancia | Puerto |
|---|---|---|
| Fibonacci | f1 | 8081 |
| Fibonacci | f2 | 8082 |
| Fibonacci | f3 | 8083 |
| Prime | p1 | 8084 |
| Prime | p2 | 8085 |
| Prime | p3 | 8086 |

**Importante:** el script debe ejecutarse desde el directorio `load-balancer`, ya que utiliza rutas relativas para localizar los archivos JAR.

### 7.4. Ejecución de los clientes

Con la infraestructura y las instancias en funcionamiento, se pueden ejecutar los clientes desde IntelliJ IDEA.

Para probar Fibonacci:

1. Abrir el módulo `fibonacci-client`.
2. Ejecutar la clase `Main`.

Para probar números primos:

1. Abrir el módulo `prime-client`.
2. Ejecutar la clase `Main`.

Los clientes realizan peticiones al balanceador de carga, que las distribuye entre las instancias disponibles del servicio correspondiente.

## 8. Verificación del balanceo de carga

Para comprobar el funcionamiento del sistema se pueden ejecutar múltiples peticiones desde los clientes.

La respuesta permite identificar la instancia que ha atendido cada petición mediante la información de identificación del backend.

NGINX incluye las cabeceras:

- `X-Backend`
- `X-Node`

Estas cabeceras permiten identificar el backend y la instancia que han procesado la petición.

La verificación del balanceo consiste en observar las respuestas de varias peticiones consecutivas y comprobar que son atendidas por distintas instancias del mismo servicio.

### Verificación de Fibonacci

Ejecutar `fibonacci-client` y observar las respuestas generadas.

Se debe comprobar que las peticiones llegan al servicio Fibonacci y que las respuestas identifican las instancias que las procesan.

### Verificación de Prime

Ejecutar `prime-client` y observar las respuestas generadas.

Se debe comprobar que las peticiones llegan al servicio Prime y que las respuestas identifican las instancias que las procesan.

### Estado de las instancias

Consul permite consultar los servicios registrados y sus comprobaciones de salud desde su interfaz web o mediante su API HTTP.

La interfaz de Consul está disponible en:

```text
http://localhost:8500
```

Desde ella se pueden consultar los servicios registrados y el estado de sus instancias.

**Nota sobre las pruebas de disponibilidad:** en esta entrega se describe la configuración de descubrimiento y balanceo. No se documentan como realizadas pruebas específicas de apagado y recuperación de réplicas.

## 9. Historial de desarrollo e iteraciones

El desarrollo del proyecto se ha realizado en tres iteraciones, cada una representada por una rama independiente del repositorio:

- `first-attempt`: primera iteración del ejercicio.
- `second-attempt`: segunda iteración del ejercicio.
- `master`: tercera iteración y versión final del proyecto.

En cada una de las tres ramas se desarrolla el mismo ejercicio, siguiendo los mismos pasos y realizando los tres commits correspondientes.

### Commits realizados en cada iteración

**1. Creación del proyecto**

Se realiza el commit inicial para crear la estructura del proyecto y establecer la base de trabajo.

**2. Incorporación de Fibonacci y del balanceador de carga**


Mensaje:

```text
Added fibonacci-client, fibonacci-service and load balancer
```

En este commit se incorporan:

- `fibonacci-client`.
- `fibonacci-service`.
- Los componentes necesarios para el balanceador de carga.

**3. Incorporación del servicio de números primos y actualización de la configuración**



Mensaje:

```text
Added prim-client and prim-service, and updated start.sh and webservice.conf.
```

En este commit se incorporan:

- `prime-client`.
- `prime-service`.
- Las actualizaciones del script `start.sh`.
- Las actualizaciones de la configuración `webservice.conf`.

### Resumen de las iteraciones

| Rama | Iteración | Desarrollo |
|---|---|---|
| `first-attempt` | Primera | Los tres commits del ejercicio |
| `second-attempt` | Segunda | Los tres commits del ejercicio |
| `master` | Tercera | Los tres commits del ejercicio |

La rama `master` contiene la tercera iteración y corresponde a la versión final que se entrega.

El objetivo de mantener las tres ramas es reflejar las tres repeticiones del ejercicio, permitiendo observar el desarrollo de cada iteración de forma independiente.

## 10. Vídeo de demostración

En el siguiente vídeo se muestra el funcionamiento del proyecto y su ejecución:

[Ver video de la kata 5](https://youtu.be/MT1otAQzhFQ)



## 12. Conclusión

Con esta práctica se ha desarrollado una arquitectura distribuida formada por dos servicios independientes, varias instancias de cada uno, Consul como sistema de descubrimiento de servicios y NGINX como balanceador de carga.

La solución permite centralizar las peticiones en un único punto de entrada y distribuirlas entre las instancias registradas, utilizando descubrimiento dinámico mediante Consul.

Además, el uso de Docker Compose y del script `start.sh` facilita el despliegue de la infraestructura y el arranque de las distintas instancias, haciendo que el entorno sea más sencillo de reproducir.