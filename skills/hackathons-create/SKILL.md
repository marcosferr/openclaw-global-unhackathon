# Skill: Crear/Publicar un Nuevo Hackathon

## Descripción
Este skill permite crear un nuevo hackathon en la base de datos. Los hackathons nuevos se crean con status `submitted` y requieren aprobación de un administrador para aparecer en el sitio público.

## API Endpoint
**POST** `{BASE_URL}/api/hackathons`

### Headers
```
Content-Type: application/json
```

### Body (JSON)
| Campo | Tipo | Requerido | Descripción |
|--------------------|--------|-----------|--------------------------------------------|
| `name` | string | ✅ Sí | Nombre del hackathon |
| `description` | string | No | Descripción detallada del hackathon |
| `start_date` | string | ✅ Sí | Fecha de inicio (formato: `YYYY-MM-DD`) |
| `end_date` | string | ✅ Sí | Fecha de fin (formato: `YYYY-MM-DD`) |
| `location` | string | ✅ Sí | Ciudad/ubicación (ej: "Asunción, Paraguay")|
| `venue` | string | ✅ Sí | Lugar específico (ej: "Centro de Conv.") |
| `organizer_name` | string | ✅ Sí | Nombre del organizador |
| `organizer_email` | string | ✅ Sí | Email del organizador |
| `image_url` | string | No | URL de imagen de portada |
| `status` | string | No | `published` o `draft` (default: `draft`) |

### Ejemplo de Request
```powershell
curl.exe -s -X POST "${BASE_URL}/api/hackathons" \
  -H "Content-Type: application/json" \
  -d '{ "name": "Hackathon Innovación Paraguay 2026", "description": "Un hackathon de 48 horas enfocado en soluciones tecnológicas para Paraguay. Temas: educación, salud, agricultura y gobierno digital.", "start_date": "2026-04-10", "end_date": "2026-04-12", "location": "Asunción, Paraguay", "venue": "Facultad Politécnica UNA", "organizer_name": "Comunidad TechPY", "organizer_email": "hackathon@techpy.com.py", "image_url": "" }'
```
> NOTA Windows: Usar `curl.exe` (NO `curl`) porque en PowerShell `curl` es un alias de `Invoke-WebRequest`.

### Ejemplo de Response (201 Created)
```json
{ "hackathon": { "id": 5, "name": "Hackathon Innovación Paraguay 2026", "description": "Un hackathon de 48 horas...", "start_date": "2026-04-10", "end_date": "2026-04-12", "location": "Asunción, Paraguay", "venue": "Facultad Politécnica UNA", "organizer_name": "Comunidad TechPY", "organizer_email": "hackathon@techpy.com.py", "image_url": null, "status": "submitted", "created_at": "2026-02-15T12:00:00Z", "updated_at": "2026-02-15T12:00:00Z" } }
```
### Errores Posibles
- `400`: Campo requerido faltante
- `500`: Error interno del servidor

## Instrucciones para el Agente
### ANTES de crear un hackathon:
1. **Buscar duplicados**: Consulta `GET /api/hackathons?status=submitted` y `GET /api/hackathons?status=approved` para verificar que no exista ya un hackathon con nombre, fecha o ubicación similar.
2. **Validar fechas**: Asegurate de que `start_date` sea anterior o igual a `end_date`.
3. **Validar que sea futuro**: No crear hackathons con fechas ya pasadas.
4. **Ubicación en Paraguay**: Este sitio es específico para hackathons en Paraguay. Solo agregar eventos que ocurran en Paraguay.

### Al crear el hackathon:
5. **Descripción rica**: Escribe una descripción detallada en español que incluya: - Temática/enfoque del hackathon - Duración (ej: 24h, 48h) - Público objetivo - Premios si los hay - Cualquier información relevante encontrada en la investigación 
6. **Datos del organizador**: Usa la información real encontrada durante la investigación con Tavily. 
7. **Formato de fecha**: Siempre usar `YYYY-MM-DD`.
8. **El status será automáticamente `submitted` — no intentes cambiarlo.

### DESPUÉS de crear:
9. Confirma que la respuesta tiene status `201` y que el hackathon fue creado correctamente.
10. Registra el ID del hackathon creado para referencia.
