# Pedidos360-MS-Login — Identidad y perfil de usuario

> **FullSport360 / Pedidos360** · Microservicio backend · Puerto predeterminado: **8083**

## Descripción

Expone los datos del perfil autenticado a partir del token JWT validado. La autenticación interactiva del usuario se realiza con Microsoft Entra ID; este microservicio no implementa un proveedor de contraseñas propio.

Este repositorio forma parte de una arquitectura de microservicios de comercio electrónico. Documentación elaborada a partir del código incluido en la entrega del proyecto; no implica por sí sola que una instancia AWS esté actualmente desplegada.

## Tecnologías

- **Java 21** y **Spring Boot 4.1.1**.
- Spring Security OAuth2 Resource Server.
- Microsoft Entra ID / JWT.
- Spring Web.

- **Maven** para construcción y **Dockerfile** para contenerización.

## Funcionalidades principales

Expone los datos del perfil autenticado a partir del token JWT validado. La autenticación interactiva del usuario se realiza con Microsoft Entra ID; este microservicio no implementa un proveedor de contraseñas propio.

## API

Ruta base y contratos identificados en los controladores del repositorio:

| Método | Endpoint | Responsabilidad |
|---|---|---|
| `GET` | `/api/profile/me` | Obtener información del usuario autenticado |

> Para verificar formatos exactos de solicitud, respuesta y códigos HTTP, consultar los DTO y controladores correspondientes en `src/main/java/`. Las rutas pueden requerir autorización.

## Datos y persistencia

No se identificó una base de datos propia ni entidades JPA en el código incluido.

## Comunicación con otros servicios

Recibe solicitudes autenticadas desde el frontend y comprueba el token mediante Spring Security.

## Seguridad

El endpoint `/api/profile/me` requiere un token JWT válido; el inicio de sesión se gestiona en Microsoft Entra ID y el frontend MSAL.

## Arquitectura del código

```text
src/main/
├── java/          # Controladores, servicios, configuración e integraciones
└── resources/
    └── application.properties
pom.xml           # Dependencias y construcción Maven
Dockerfile        # Imagen de contenedor
```

Los paquetes específicos disponibles varían según el servicio; el repositorio contiene las implementaciones de negocio y comunicación mencionadas anteriormente.

## Configuración para despliegue en AWS

El proyecto incluye un `Dockerfile` y configuraciones en `application.properties` que pueden adaptarse a la infraestructura oficial. Para el despliegue es necesario proporcionar las direcciones de otros servicios, credenciales y conexiones externas según el entorno.

**Propiedades relevantes observadas en el proyecto:** `spring.datasource.url`, `spring.datasource.username`, `spring.datasource.password`.

- Gestionar contraseñas, tokens y secretos fuera del repositorio (por ejemplo, variables de entorno o un gestor de secretos).
- Utilizar direcciones accesibles desde la red de los microservicios para MySQL, RabbitMQ, Kafka u otros servicios que correspondan.
- Configurar correctamente IAM, permisos y conectividad para recursos de AWS cuando apliquen.
- Confirmar el despliegue en EC2 u otros servicios con evidencia operativa; el `Dockerfile` no demuestra por sí mismo que un servicio esté publicado.

**Nota:** no se incluyen valores de contraseñas, claves ni URLs privadas en este documento.

## Mantenimiento

Mantener este README actualizado cuando cambien los endpoints, reglas de negocio, dependencias o arquitectura desplegada. Las pruebas de integración y la configuración operativa de AWS deben verificarse en cada entorno.
