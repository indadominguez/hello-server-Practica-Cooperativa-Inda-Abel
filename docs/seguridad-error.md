# Seguridad y error controlado (parte de Abel)

## 1. Prueba de ruta inexistente (`GET /api/no-existe`)

Se probó una ruta que no existe con `curl` contra el servidor en local (`http://localhost:8080/api/no-existe`) y se añadió el test `returnsNotFoundForUnknownRoute` en `HelloControllerTest.java`.

### Petición

```http
GET /api/no-existe HTTP/1.1
Host: localhost:8080
User-Agent: curl/8.x
Accept: */*
```

### Respuesta

```http
HTTP/1.1 404 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Sun, 13 Dec 2026 20:09:09 GMT

{"timestamp":"2026-12-13T20:09:09.182Z","status":404,"error":"Not Found","path":"/api/no-existe"}
```

El servidor controla bien el error: responde con un `404 Not Found` y un JSON corto, sin sacar errores internos de Java (stack trace) ni rutas del ordenador.

## 2. Medida HTTP justificada

- **Sanitizar las trazas:** si una petición llevara `Authorization`, `Cookie` o algún token, hay que cambiar su valor por `<REDACTED>` antes de subirla a GitHub. Así evitamos filtrar sesiones o claves sin querer.
- **Respuestas de error mínimas:** al devolver `404` sin detalles internos ni cabeceras con versiones del servidor, el cliente sabe que la ruta no existe pero no se da información útil a un posible atacante.

## 3. Límites del proyecto

Este proyecto es solo un starter básico de Spring Boot para la práctica de UD1. **No** implementa autenticación, ni roles de usuario, ni base de datos, ni una API REST completa.
