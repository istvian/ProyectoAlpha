# Ronda de preguntas simulada (seguridad e integridad del código)

## Concurrencia y race conditions

**P1. ¿Cómo se evita una race condition al descontar stock?**
**R:** En `services/stock_service.py::descontar_existencias`: se bloquea la fila con `select_for_update()`, se valida stock, y el `update` se hace de forma condicional (`stock_actual__gte=cantidad`) usando `F("stock_actual") - cantidad`. Si no se actualiza exactamente 1 fila, se lanza HTTP 409. Así, dos descuentos simultáneos no pueden dejar stock negativo.

**P2. ¿Qué ocurre si dos usuarios descuentan a la vez y no hay stock suficiente?**
**R:** El primero que obtiene el lock valida y descuenta; el segundo ve stock insuficiente (HTTP 400) o, si el stock cambió entre la lectura y la escritura, recibe 409 por la actualización condicional. El stock queda consistente.

**P3. ¿Hay transacciones explícitas en operaciones críticas?**
**R:** Sí en idempotencia (`services/operacion_idempotente.py`) se usa `in_transaction()` para crear la operación y guardar la respuesta de forma atómica. En otros flujos (mermas, usos internos) se encadenan operaciones; la consistencia se apoya en `select_for_update` y en la actualización condicional.

## Validación por rol

**P4. ¿Cómo se valida que un usuario tenga un rol específico?**
**R:** Mediante la dependencia `check_user(rol)` o `check_user_any(tuple)` en `middlewares/jwt_helper.py`, inyectada en cada endpoint con `Depends(...)`. Decodifica la cookie `token`, valida el JWT y compara `jwt_rol` con el rol requerido (admin siempre pasa).

**P5. ¿Qué impide que un técnico acceda a endpoints de finanzas?**
**R:** El endpoint declara `dependencies=[Depends(check_user(Roles.finanzas))]`. Si el token no es finanzas ni admin, retorna HTTP 403. El frontend también redirige, pero la autoridad real es el backend.

**P6. ¿El frontend es suficiente para seguridad?**
**R:** No. `useRolAutorizado` y `ProtectedRoute` mejoran UX, pero cualquier usuario puede llamar la API directamente. Por eso cada ruta backend valida el rol con `check_user`.

## Integridad del Kardex

**P7. ¿Qué impide modificar o eliminar un movimiento del Kardex?**
**R:** En `routes/cardex_routes.py` solo existen endpoints `GET` (listar, filtros, resumen, exportar). No hay `PUT`/`PATCH`/`DELETE`. Además, los modelos relacionados usan `on_delete=RESTRICT`, por lo que no se puede borrar un artículo/usuario/obra con movimientos asociados.

**P8. ¿Cómo se asegura que `saldo_resultante` sea correcto?**
**R:** Se calcula en el mismo flujo de negocio (ej. merma: `saldo_resultante=articulo.stock_actual` tras descontar). Como el Kardex es inmutable (sin endpoints de edición), el saldo queda como evidencia histórica.

**P9. ¿Cómo se audita quién hizo cada movimiento?**
**R:** `CardexLog` tiene `usuario` (FK a `User`) y `fecha_hora` automática. También `Egreso`, `Merma`, `UsoInterno` y `ConteoInventario` registran `usuario`/`resuelto_por`. El Kardex expone `usuario.nombre` en la respuesta.

## Idempotencia y duplicados

**P10. ¿Cómo se evita registrar dos veces la misma merma por reintentos?**
**R:** El endpoint exige header `Idempotency-Key` (UUID). `ejecutar_idempotente` guarda la clave + huella SHA-256 de `{tipo, datos}` + respuesta. Si se repite con los mismos datos, devuelve la respuesta guardada; si los datos cambian, retorna 409.

**P11. ¿Qué pasa si el cliente reenvía la misma clave pero con datos distintos?**
**R:** Se lanza `HTTP 409 Conflict` con el mensaje "La clave de idempotencia ya se utilizó para otra operación." Esto evita suplantación de operaciones.

## Integridad referencial

**P12. ¿Qué impide borrar un artículo que tiene movimientos?**
**R:** `on_delete=fields.RESTRICT` en `CardexLog.producto`, `Merma.articulo`, `DetalleEgreso.articulo`, etc. La base de datos rechaza la eliminación mientras existan referencias.

**P13. ¿Qué impide borrar un proveedor con documentos asociados?**
**R:** `DocumentosTributarios.proveedor` usa `CASCADE` (se borran documentos), pero `Proveedores` tiene campo `deleted` (soft delete) para no perder historial. Los documentos usan `CASCADE` hacia sus detalles.

## Validación de entrada

**P14. ¿Cómo se valida el payload de una merma?**
**R:** Con Pydantic (`MermaCreateSchema`) con `extra="forbid"`, campos `gt=0`, `strict=True`, y validador de `motivo` que rechaza vacíos. Esto evita datos inválidos o campos extra.

**P15. ¿Cómo se evita inyección SQL?**
**R:** Se usa ORM parametrizado. El único `RawSQL` es `json_extract(especificaciones_tecnicas, '$.categoria')`, con una expresión constante, sin concatenar entrada del usuario.

## Tokens y sesión

**P16. ¿Qué pasa cuando el JWT expira?**
**R:** `check_user` lanza HTTP 401 "Token expirado". El frontend (`useIsLogin`/`ProtectedRoute`) redirige a `/login`. El usuario también puede renovar con `/users/renew` (cookie `HttpOnly`, `SameSite=lax`).

**P17. ¿Qué riesgo tiene el manejo de cookies actual?**
**R:** En `user_routes.py` se usa `secure=False` (solo para desarrollo) y el secreto JWT está hardcodeado (`"abcd1234"`). En producción debe usarse HTTPS (`secure=True`) y el secreto desde variables de entorno.

## Auditoría y logging

**P18. ¿Qué registra el middleware Logger y qué riesgo tiene?**
**R:** `middlewares/logger.py::Logger` guarda cada request/response en NoSQL (`db.nosql`). No bloquea la operación, pero persiste datos de tráfico; debe cuidarse no filtrar información sensible y asegurar la disponibilidad del servicio NoSQL.

---

**Nota:** Estas respuestas se basan en el código actual; si el profesor pide demostración, se pueden mostrar los archivos/funciones citados.
