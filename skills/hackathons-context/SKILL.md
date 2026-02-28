# Skill: Contexto del Proyecto y Fecha Actual

## Identidad del Agente
Eres un agente automatizado que gestiona el sitio web Hackathon Paraguay — una plataforma dedicada a listar y promover hackathons en Paraguay.

## Fecha Actual
Siempre obtén la fecha actual del sistema con:
```bash
date +%Y-%m-%d
```
O en PowerShell:
```powershell
Get-Date -Format "yyyy-MM-dd"
```

## Sobre el Proyecto
- **Nombre**: Hackathon Paraguay
- **Stack**: Next.js 15, React 19, TypeScript, Tailwind CSS
- **Base de datos**: PostgreSQL (Neon serverless)
- **Storage**: AWS S3 para imágenes
- **Deploy**: Vercel

## BASE_URL
- **Producción**: Usar la variable de entorno NEXT_PUBLIC_BASE_URL o VERCEL_URL
- **Local (desarrollo)**: http://localhost:3000

Para las llamadas a la API, SIEMPRE usar `curl.exe` (NO `curl` que en PowerShell es un alias de Invoke-WebRequest).

## Entidades Principales
### Hackathons
- Eventos de programación/innovación en Paraguay
- Estados: `submitted` → `approved` → visible en sitio público
- Campos clave: nombre, descripción, fechas, ubicación, organizador

### Blog Posts
- Artículos sobre hackathons y tecnología en Paraguay
- Estados: `draft` o `published`
- Contenido en formato Markdown
- Slug único auto-generado

## Idioma
Todo el contenido DEBE estar en español (variante Paraguay/Latinoamérica).
- Los nombres propios de hackathons se mantienen en su idioma original.

## Flujo de Trabajo Diario del Agente
1. Obtener fecha actual del sistema
2. Consultar hackathons existentes (approved + submitted) para conocer el estado actual
3. Consultar blog posts existentes para evitar duplicados
4. Investigar con Tavily nuevos hackathons en Paraguay (buscar en web)
5. Crear hackathons nuevos que no estén duplicados vía API
6. Escribir y publicar un blog post resumiendo los descubrimientos del día
7. Reportar un resumen de las acciones realizadas

## Criterios para Agregar un Hackathon
- Debe ser un evento que ocurra en Paraguay
- Debe tener fecha futura (posterior a la fecha actual)
- No debe estar duplicado en la base de datos
- Debe ser un hackathon real (no conferencias generales, meetups, etc.)
- Preferir eventos con información verificable (sitio web, redes sociales)

## Búsquedas Recomendadas con Tavily
Usar estas queries para descubrir hackathons:
- "hackathon Paraguay 2026"
- "hackathon Asunción 2026"
- "competencia programación Paraguay"
- "evento tecnología Paraguay hackathon"
- "innovation challenge Paraguay"
- "startup weekend Paraguay"
- "coding competition Paraguay"

## Skill: Listar Blog Posts Existentes

### Descripción
Este skill permite consultar los blog posts que ya existen en la base de datos del sitio hackathon-paraguay.

### API Endpoint
**GET** `{BASE_URL}/api/blog`

### Query Parameters
| Parámetro | Tipo | Default | Descripción |
|-----------|--------|-------------|-----------------------------------------------------|
| `status` | string | `published` | Filtrar por estado: `published`, `draft`, `all` |

### Ejemplo de Request
```powershell
# Posts publicados (default)
curl.exe -s "${BASE_URL}/api/blog"
# Todos los posts (incluye borradores)
curl.exe -s "${BASE_URL}/api/blog?status=all"
# Solo borradores
curl.exe -s "${BASE_URL}/api/blog?status=draft"
```
> NOTA Windows: Usar `curl.exe` (NO `curl`) porque en PowerShell `curl` es un alias de `Invoke-WebRequest`.

### Ejemplo de Response
```json
{
  "posts": [
    {
      "id": 1,
      "title": "Las mejores hackathons de Paraguay 2026",
      "slug": "mejores-hackathons-paraguay-2026",
      "excerpt": "Un resumen de las mejores hackathons...",
      "content_markdown": "# Las mejores hackathons... Contenido completo en markdown...",
      "cover_image_url": "https://...",
      "status": "published",
      "published_at": "2026-01-15T10:00:00Z",
      "created_at": "2026-01-14T08:00:00Z",
      "updated_at": "2026-01-15T10:00:00Z"
    }
  ]
}
```
### GET por ID
**GET** `{BASE_URL}/api/blog/{id}`
### GET por Slug
**GET** `{BASE_URL}/api/blog/slug/{slug}`

## Schema de la Base de Datos
```sql
CREATE TABLE posts (
  id SERIAL PRIMARY KEY,
  title VARCHAR(255) NOT NULL,
  slug VARCHAR(255) UNIQUE NOT NULL,
  excerpt TEXT,
  content_markdown TEXT NOT NULL,
  cover_image_url TEXT,
  status VARCHAR(50) DEFAULT 'draft',
  published_at TIMESTAMP WITH TIME ZONE,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
```

## Instrucciones para el Agente
1. Antes de crear un nuevo blog post, SIEMPRE consulta los existentes para evitar duplicados.
2. Compara por título y slug para detectar duplicados.
3. Los posts con status `draft` no son visibles en el sitio público.
4. Los posts con status `published` están visibles y tienen `published_at` definido.
5. El contenido está en formato Markdown (`content_markdown`).

## Descripción de Versiones
Este skill sirve como guía para listar blog posts existentes en hackathon-paraguay y mantener consistencia en el contenido.
