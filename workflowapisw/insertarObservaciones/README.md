# API insertarObservaciones

## Descripción

El servicio **insertarObservaciones** permite registrar comentarios u observaciones asociadas a un número de caso específico dentro del sistema Workflow.

La operación es procesada mediante una solicitud HTTP utilizando el método **GET**, ejecutando la lógica correspondiente en la base de datos a través del procedimiento almacenado configurado para este servicio.

---

# URL de Acceso

## Ambiente de Desarrollo

```text
http://sasweb-desa.seguroscaracas.com/workflowapiswservicios/insertarObservaciones
```

---

# Método HTTP

```http
GET
```

---

# Parámetros de Entrada

| Parámetro | Tipo | Obligatorio | Descripción |
|------------|--------|------------|-------------|
| p_nu_caso | Long | Sí | Número identificador del caso al cual se asignará la observación |
| p_observaciones | String | Sí | Texto descriptivo de la observación a registrar |

---

# Ejemplo de Invocación

```http
GET http://sasweb-desa.seguroscaracas.com/workflowapiswservicios/insertarObservaciones?p_nu_caso=885544&p_observaciones=Observacion+de+prueba+para+el+flujo+de+trabajo
```

---

# Ejemplo usando cURL

```bash
curl -X GET \
"http://sasweb-desa.seguroscaracas.com/workflowapiswservicios/insertarObservaciones?p_nu_caso=885544&p_observaciones=Observacion+de+prueba+para+el+flujo+de+trabajo"
```

---

# Parámetros de Ejemplo

```text
p_nu_caso=885544

p_observaciones=Observacion de prueba para el flujo de trabajo
```

---

# Respuesta Exitosa

```json
{
    "codigo": 0,
    "descripcion": "Observación insertada exitosamente",
    "p_error": null
}
```

---

# Respuesta por Parámetros Faltantes

```json
{
    "codigo": 2002,
    "descripcion": "Faltan parámetros: p_nu_caso y/o p_observaciones"
}
```

---

# Posibles Respuestas

| Código | Descripción |
|----------|-------------|
| 0 | Observación insertada exitosamente |
| 2002 | Faltan parámetros obligatorios |
| Otros | Error retornado por la capa de negocio o base de datos |

---

# Flujo de Ejecución

```text
Cliente
   |
   | GET insertarObservaciones
   | p_nu_caso
   | p_observaciones
   v
Workflow API
   |
   v
Validación de Parámetros
   |
   v
Base de Datos
   |
   v
Registro de Observación
   |
   v
Respuesta JSON
```

---

# Tipo de Contenido

```http
Content-Type: application/json
```

---

# Consideraciones Técnicas

## Codificación de URL

Cuando el texto de la observación contenga espacios o caracteres especiales, debe enviarse codificado.

Ejemplos:

```text
Observacion de prueba
```

Se convierte en:

```text
Observacion+de+prueba
```

o

```text
Observacion%20de%20prueba
```

### Ejemplo

```http
http://sasweb-desa.seguroscaracas.com/workflowapiswservicios/insertarObservaciones?p_nu_caso=885544&p_observaciones=Observacion+de+prueba
```

---

## Validaciones

Antes de ejecutar la operación el servicio valida:

- Que el parámetro `p_nu_caso` se encuentre presente.
- Que `p_nu_caso` sea un valor numérico válido.
- Que el parámetro `p_observaciones` se encuentre presente.
- Que `p_observaciones` no se encuentre vacío.

---

# Casos de Uso

## Registrar Observación de Gestión

```http
GET /insertarObservaciones?p_nu_caso=885544&p_observaciones=Caso+revisado+por+analista
```

## Registrar Solicitud de Información

```http
GET /insertarObservaciones?p_nu_caso=885544&p_observaciones=Pendiente+documentacion+adicional
```

## Registrar Comentario de Cierre

```http
GET /insertarObservaciones?p_nu_caso=885544&p_observaciones=Caso+aprobado+y+cerrado
```

---

# Contacto

Para incidencias o soporte relacionado con este servicio, contactar al equipo responsable de Workflow API.