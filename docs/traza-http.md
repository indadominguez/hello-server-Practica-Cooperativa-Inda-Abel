# Traza HTTP — `GET /api/info` (parte de Inda)

Capturada con `curl` contra el servidor local (`http://localhost:8080`).

## Petición

```http
GET /api/info HTTP/1.1
Host: localhost:8080
User-Agent: curl/8.x
Accept: */*
```

## Respuesta

```http
HTTP/1.1 200 
Content-Type: application/json
Content-Length: 67
Date: Sun, 13 Dec 2026 19:45:36 GMT

{"purpose":"observe-server-execution","application":"hello-server"}
```

## Explicación

- **Método:** `GET`
- **Ruta:** `/api/info`
- **Estado:** `200 OK`
- **Cabeceras:** `Content-Type: application/json`, `Content-Length: 67`, `Date`
- **Cuerpo:** JSON con `application` = `hello-server` y `purpose` = `observe-server-execution`
- **Cookies / token / `Authorization`:** ninguno (no aplica; valores sensibles irían como `<REDACTED>`)
