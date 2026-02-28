# Skill: Listar Blog Posts Existentes

## Descripción
Este skill permite consultar los blog posts que ya existen en la base de datos del sitio hackathon-paraguay.

## API Endpoint
**GET** `{BASE_URL}/api/blog`

### Query Parameters
| Parámetro | Tipo | Default | Descripción |
|-----------|--------|-------------|-----------------------------------------------------|
| `status` | string | `published` | Filtrar por estado: `published`, `draft`, `all` |

### Ejemplo de Request
```bash
# Posts publicados (default)
curl -s "https://hackathons.com.py/api/blog"

# Todos los posts (incluye borradores)
curl -s "https://hackathons.com.py/api/blog?status=all"

# Solo borradores
curl -s "https://hackathons.com.py/api/blog?status=draft"
```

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
**GET** `https://hackathons.com.py/api/blog/{id}`

### GET por Slug
**GET** `https://hackathons.com.py/api/blog/slug/{slug}`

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
