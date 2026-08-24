# API UpdateCaso

## Descripción

El servicio **updateCaso** permite consultar la información detallada de un caso específico y ejecutar la lógica de actualización definida en el paquete de base de datos:

`PCK_WORKFLOW_CTAS_X_PAGAR_WEB`

El servicio retorna un objeto JSON con el código de respuesta, descripción y un listado de datos.

---

# URL de Acceso

## Ambiente de Desarrollo

```text
http://sasweb-desa.seguroscaracas.com/workflowapiswservicios/updateCaso
```

## Ambiente de Pruebas (TEST)

```text
https://sasweb-test.seguroscaracas.com/workflowapiswservicios/updateCaso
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
| p_nu_caso | String | Sí | Número del caso a procesar |

---

# Ejemplo de Invocación

```http
GET http://sasweb-desa.seguroscaracas.com/workflowapiswservicios/updateCaso?p_nu_caso=20240001
```

---

# Ejemplo usando cURL

```bash
curl -X GET \
"http://sasweb-desa.seguroscaracas.com/workflowapiswservicios/updateCaso?p_nu_caso=20240001"
```

---

# Respuesta Exitosa

```json
{
  "codigo": 0,
  "descripcion": "Consulta exitosa",
  "datos": [
    {
      "COLUMNA1": "VALOR1",
      "COLUMNA2": "VALOR2"
    }
  ]
}
```

---

# Respuesta con Error

```json
{
  "codigo": 2001,
  "descripcion": "Mensaje detallado del error ocurrido"
}
```

---

# Códigos de Respuesta

| Código | Descripción |
|----------|-------------|
| 0 | Operación exitosa |
| 2001 | Error general en la ejecución del servicio |
| 2002 | Falta parámetro obligatorio (p_nu_caso) |
| Otros | Error retornado por el Stored Procedure |

---

# Flujo de Ejecución

```text
Cliente
   |
   | GET updateCaso?p_nu_caso=XXXX
   v
Workflow API
   |
   v
PCK_WORKFLOW_CTAS_X_PAGAR_WEB
   |
   v
Base de Datos Oracle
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

- El servicio utiliza protocolo HTTP.
- El método soportado es GET.
- El parámetro p_nu_caso es obligatorio.
- La respuesta siempre es emitida en formato JSON.
- La ejecución queda registrada en los logs del servidor bajo la categoría `UpdateCaso`.
- Los códigos de error específicos pueden ser retornados directamente desde el Stored Procedure.

---

# Contacto

En caso de incidencias o soporte durante la integración, contactar al equipo responsable de Workflow API.