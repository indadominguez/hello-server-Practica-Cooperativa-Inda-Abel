# Evidencia TDD — endpoint `GET /api/info` (parte de Inda)

## Paso ROJO (test antes de implementar)

Se añadió el test `servesInfo` en `HelloControllerTest.java` antes de implementar la ruta.

Resultado al ejecutar `./mvnw test`:

```
Tests run: 4, Failures: 1, Errors: 0, Skipped: 0
...
[ERROR] HelloControllerTest.servesInfo:45 Status expected:<200> but was:<404>
...
BUILD FAILURE
```

El test falla con `404` (ruta aún no implementada), **no por error de compilación**. Los otros 3 tests pasan.

## Paso VERDE (cambio mínimo)

Se añadió en `HelloController.java`:

```java
@GetMapping("/api/info")
Map<String, String> info() {
    return Map.of("application", "hello-server", "purpose", "observe-server-execution");
}
```

Resultado al ejecutar `./mvnw test`:

```
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0
...
BUILD SUCCESS
```

Contrato mínimo cumplido: JSON con `application` = `hello-server` y `purpose` = `observe-server-execution`.
