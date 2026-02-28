# Skill: Crear/Enviar un Nuevo Blog Post

## Descripción
Este skill permite crear un nuevo blog post en la base de datos. Los posts pueden crearse como `draft` (borrador) o `published` (publicado directamente).

## API Endpoint
**POST** `{BASE_URL}/api/blog`

### Headers
```
Content-Type: application/json
```

### Body (JSON)
| Campo | Tipo | Requerido | Descripción |
|--------------------|--------|-----------|------------------------------------------------------|
| `title` | string | ✅ Sí | Título del blog post |
| `slug` | string | No | Slug URL (se auto-genera del título si no se provee) |
| `excerpt` | string | No | Resumen breve del post (1-2 oraciones) |
| `content_markdown` | string | ✅ Sí | Contenido completo en formato Markdown |
| `cover_image_url` | string | No | URL de imagen de portada |
| `status` | string | No | `published` o `draft` (default: `draft`) |

### Ejemplo de Request
```powershell
curl.exe -s -X POST "${BASE_URL}/api/blog" \
  -H "Content-Type: application/json" \
  -d '{ "title": "Nuevos Hackathons en Paraguay - Febrero 2026", "slug": "nuevos-hackathons-paraguay-febrero-2026", "excerpt": "Descubre los próximos hackathons programados para febrero 2026 en Paraguay.", "content_markdown": "# Nuevos Hackathons en Paraguay - Febrero 2026 Este mes hemos descubierto varios hackathons emocionantes... ## Hackathon Innovación Asunción **Fecha:** 20-22 de febrero 2026 **Lugar:** Centro de Convenciones, Asunción Este evento reunirá a más de 200 desarrolladores...", "status": "published" }'
```
> NOTA Windows: Usar `curl.exe` (NO `curl`) porque en PowerShell `curl` es un alias de `Invoke-WebRequest`.

### Ejemplo de Response (201 Created)
```json
{ "post": { "id": 3, "title": "Nuevos Hackathons en Paraguay - Febrero 2026", "slug": "nuevos-hackathons-paraguay-febrero-2026", "excerpt": "Descubre los próximos hackathons...", "content_markdown": "# Nuevos Hackathons...", "cover_image_url": null, "status": "published", "published_at": "2026-02-15T12:00:00Z", "created_at": "2026-02-15T12:00:00Z", "updated_at": "2026-02-15T12:00:00Z" } }
```
### Actualizar un Post Existente
**PATCH** `{BASE_URL}/api/blog/{id}`
Mismos campos que el POST pero todos opcionales. Solo enviar los campos que se desean actualizar.

### Errores Posibles
- `400`: Campos `title` o `content_markdown` faltantes
- `500`: Error interno del servidor

## Instrucciones para el Agente
### ANTES de crear un blog post:
1. **Buscar duplicados**: Consulta `GET /api/blog?status=all` para verificar que no exista un post con título o temática similar.
2. **Tener contenido investigado**: Usar Tavily para investigar información actual antes de escribir.
### Al crear el blog post:
3. **Escribir en español**: Todo el contenido debe estar en español (Paraguay).
4. **Formato Markdown**: El campo `content_markdown` debe usar Markdown válido: - Usar `#`, `##`, `###` para encabezados - Usar `**texto**` para negrita - Usar listas con `-` o `1.` - Incluir enlaces con `[texto](url)` cuando sea relevante
5. **Excerpt**: Escribir un resumen corto y atractivo (1-2 oraciones) para la vista previa.
6. **Slug**: Dejar que se auto-genere o proveer uno en formato kebab-case sin acentos.
7. **Status `published`**: Para que aparezca directamente en el sitio público, usar status `published`.

### Estructura recomendada para el contenido:
```markdown
# Título del Post
Párrafo introductorio que enganche al lector.
## Sección Principal
Contenido detallado con información investigada.
### Sub-sección (si aplica)
Detalles específicos.
## Conclusión
Cierre del artículo con llamado a la acción si aplica.
```
### Tipos de posts que el agente debería crear:
- **Resumen de descubrimientos**: "Nuevos hackathons descubiertos - [Mes] [Año]"
- **Análisis de tendencias**: "Tendencias en hackathons de Paraguay"
- **Guías**: "Cómo prepararte para tu primer hackathon en Paraguay"
- **Cobertura de eventos**: "Lo que pasó en [Nombre del Hackathon]"

### DESPUÉS de crear:
8. Confirma que la respuesta tiene status `201`.
9. Verifica que el slug generado sea correcto.
10. Registra el ID y slug del post para referencia.
