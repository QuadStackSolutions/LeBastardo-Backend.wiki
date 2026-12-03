# Dependencias del proyecto

El proyecto utiliza Java 21 y Spring Boot 4.2.0. Las versiones no indicadas están gestionadas por Spring Boot.

## Núcleo del backend

- **Spring Boot:** configura y pone en marcha la aplicación; su proyecto padre gestiona las versiones de muchas dependencias.
- **Spring Web MVC:** permite crear controladores y endpoints para la API web.
- **Spring Data JPA:** facilita la persistencia de datos y el uso de repositorios.
- **PostgreSQL Driver:** conecta la aplicación con PostgreSQL durante la ejecución.
- **Flyway:** gestiona y ejecuta las migraciones de la base de datos.
- **Flyway para PostgreSQL:** añade a Flyway soporte para migraciones en PostgreSQL.
- **Spring Security:** gestiona la autenticación y los permisos de acceso.
- **OAuth2 Resource Server:** protege recursos mediante la validación de tokens de acceso OAuth 2.0.
- **Spring Validation:** valida datos mediante reglas y anotaciones.
- **Spring Boot Actuator:** proporciona información sobre el estado y las métricas de la aplicación.
- **Spring Boot Maven Plugin:** facilita el empaquetado y la ejecución de la aplicación.
- **Maven Compiler Plugin:** compila el código y ejecuta los procesadores de anotaciones.

## Testing

Estas dependencias tienen ámbito de pruebas, salvo JaCoCo, que es un plugin de cobertura.

- **Actuator Test:** proporciona herramientas para probar Actuator.
- **Data JPA Test:** ayuda a probar la persistencia y los repositorios JPA.
- **Flyway Test:** proporciona soporte para probar migraciones de base de datos.
- **Mail Test:** facilita las pruebas relacionadas con el correo electrónico.
- **OAuth2 Resource Server Test:** ayuda a probar la seguridad de los recursos OAuth 2.0.
- **Security Test:** proporciona herramientas para probar autenticación y permisos.
- **Validation Test:** ayuda a probar las reglas de validación.
- **Web MVC Test:** facilita las pruebas de controladores y de la capa web.
- **WebSocket Test:** proporciona herramientas para probar WebSocket.
- **Spring Boot Testcontainers:** integra contenedores de prueba con Spring Boot.
- **Testcontainers JUnit Jupiter:** integra el ciclo de vida de los contenedores con JUnit.
- **Testcontainers PostgreSQL:** permite usar un contenedor temporal de PostgreSQL en las pruebas.
- **JaCoCo (0.8.15):** genera informes de cobertura de pruebas y excluye los mapeadores generados.

## Limpieza de código

- **Lombok:** reduce el código repetitivo generando, por ejemplo, getters y constructores durante la compilación.
- **MapStruct (1.6.3):** genera conversiones entre objetos a partir de mapeos definidos en el código.
- **MapStruct Processor (1.6.3):** genera las implementaciones de los mapeos durante la compilación.
- **Lombok MapStruct Binding (0.2.0):** coordina Lombok y MapStruct durante la generación de código.

## Integraciones externas y documentación

- **Spring Mail:** permite enviar correos electrónicos.
- **Spring WebSocket:** permite la comunicación bidireccional en tiempo real.
- **Springdoc OpenAPI (3.2.1):** genera documentación OpenAPI y ofrece Swagger UI para consultar la API.
- **SumUp SDK (0.0.7):** facilita la integración con los servicios de pago de SumUp.
