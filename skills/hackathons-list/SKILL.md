# Skill: Listar Hackathons Existentes

## Descripción
Este skill permite consultar los hackathons que ya existen en la base de datos del sitio hackathon-paraguay.

## API Endpoint
**GET** `{BASE_URL}/api/hackathons`

### Query Parameters
| Parámetro | Tipo | Default | Descripción |
|-----------|--------|------------|--------------------------------------------------|
| `status` | string | `approved` | Filtrar por estado: `approved`, `submitted`, `rejected` |

### Ejemplo de Request
```powershell
# Hackathons aprobados (default)
curl.exe -s "${BASE_URL}/api/hackathons"
# Hackathons pendientes de aprobación
curl.exe -s "${BASE_URL}/api/hackathons?status=submitted"
```

> NOTA Windows: Usar `curl.exe` (NO `curl`) porque en PowerShell `curl` es un alias de `Invoke-WebRequest`.

### Ejemplo de Response
```json
{
  "hackathons": [
    {
      "id": 1,
      "name": "Hackathon Asunción 2026",
      "description": "Gran hackathon en Asunción",
      "start_date": "2026-03-15",
      "end_date": "2026-03-17",
      "location": "Asunción, Paraguay",
      "venue": "Centro de Convenciones",
      "organizer_name": "TechPY",
      "organizer_email": "info@techpy.com.py",
      "image_url": "https://...",
      "link": "https://...",
      "status": "approved",
      "created_at": "2026-01-10T12:00:00Z",
      "updated_at": "2026-01-10T12:00:00Z"
    }
  ]
}
```
### GET por ID
**GET** `{BASE_URL}/api/hackathons/{id}`

### GET por Nombre
**GET** `{BASE_URL}/api/hackathons?name={name}`

## Schema de la Base de Datos
```sql
CREATE TABLE hackathons (
  id SERIAL PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  description TEXT,
  start_date DATE NOT NULL,
  end_date DATE NOT NULL,
  location VARCHAR(255) NOT NULL,
  venue VARCHAR(255) NOT NULL,
  organizer_name VARCHAR(255) NOT NULL,
  organizer_email VARCHAR(255) NOT NULL,
  image_url VARCHAR(255),
  link TEXT,
  status VARCHAR(50) DEFAULT 'submitted',
  created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
```

## Instrucciones para el Agente
1. Antes de crear un nuevo hackathon, SIEMPRE consulta los existentes para evitar duplicados.
2. Compara por nombre, fecha y ubicación para detectar duplicados.
3. Los hackathons con status `submitted` están pendientes de aprobación por un administrador.
4. Los hackathons con status `approved` ya están visibles en el sitio público.
