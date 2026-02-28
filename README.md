# 🏆 OpenClaw Global Unhackathon — Submission

> **Autor:** Marcos Ferreira — ferreiramarcosadrian@gmail.com  
> **Plataforma:** [hackathons.com.py](https://hackathons.com.py)  
> **Agente:** Rodrigo (OpenClaw / Moltbot)

---

## 📋 ¿Qué es este proyecto?

Este repositorio es la submission para el **OpenClaw Global Unhackathon**. Contiene un conjunto de **skills para agentes OpenClaw/Moltbot** que automatizan la gestión de hackathons en Paraguay a través de la plataforma [hackathons.com.py](https://hackathons.com.py), junto con la capacidad de **búsqueda web con Brave Search**.

El agente **Rodrigo** puede:
- 🔍 Investigar hackathons nuevos en Paraguay usando Brave Search
- 📝 Crear y publicar hackathons automáticamente vía API
- 📰 Escribir y publicar blog posts sobre hackathons
- 📋 Listar y consultar hackathons y posts existentes para evitar duplicados

---

## 🛠️ Skills incluidos

### 1. `hackathons-context` — Contexto del Proyecto

Define la identidad del agente, el stack tecnológico (Next.js 15, React 19, TypeScript, Tailwind CSS, PostgreSQL/Neon, AWS S3, Vercel), las entidades principales (hackathons y blog posts), y el flujo de trabajo diario completo.

**Capacidades:**
- Obtener fecha actual del sistema
- Consultar hackathons existentes (approved + submitted)
- Consultar blog posts existentes para evitar duplicados
- Investigar nuevos hackathons en Paraguay via web search
- Crear hackathons nuevos no duplicados vía API
- Escribir y publicar blog posts de resumen
- Reportar acciones realizadas

**Criterios para agregar un hackathon:**
- Debe ocurrir en Paraguay
- Fecha futura (posterior a hoy)
- No duplicado en la base de datos
- Evento real verificable (no conferencias generales)

### 2. `hackathons-create` — Crear Hackathons

Permite crear nuevos hackathons vía `POST /api/hackathons`.

| Campo             | Tipo   | Requerido | Descripción                          |
|-------------------|--------|-----------|--------------------------------------|
| `name`            | string | ✅        | Nombre del hackathon                 |
| `description`     | string | No        | Descripción detallada                |
| `start_date`      | string | ✅        | Fecha inicio (YYYY-MM-DD)            |
| `end_date`        | string | ✅        | Fecha fin (YYYY-MM-DD)               |
| `location`        | string | ✅        | Ciudad/ubicación                     |
| `venue`           | string | ✅        | Lugar específico                     |
| `organizer_name`  | string | ✅        | Nombre del organizador               |
| `organizer_email` | string | ✅        | Email del organizador                |
| `image_url`       | string | No        | URL de imagen de portada             |

Los hackathons nuevos se crean con status `submitted` y requieren aprobación de un admin.

### 3. `hackathons-list` — Listar Hackathons

Consulta hackathons existentes vía `GET /api/hackathons`.

- Filtra por estado: `approved`, `submitted`, `rejected`
- Búsqueda por ID: `GET /api/hackathons/{id}`
- Búsqueda por nombre: `GET /api/hackathons?name={name}`

### 4. `blog-create` — Crear Blog Posts

Crea blog posts vía `POST /api/blog`.

| Campo              | Tipo   | Requerido | Descripción                              |
|--------------------|--------|-----------|------------------------------------------|
| `title`            | string | ✅        | Título del post                          |
| `slug`             | string | No        | Slug URL (auto-generado si no se provee) |
| `excerpt`          | string | No        | Resumen breve (1-2 oraciones)            |
| `content_markdown` | string | ✅        | Contenido completo en Markdown           |
| `cover_image_url`  | string | No        | URL de imagen de portada                 |
| `status`           | string | No        | `published` o `draft` (default: `draft`) |

**Tipos de posts recomendados:**
- Resumen de descubrimientos mensuales
- Análisis de tendencias
- Guías para participantes
- Cobertura de eventos

### 5. `blog-list` — Listar Blog Posts

Consulta posts existentes vía `GET /api/blog`.

- Filtra por estado: `published`, `draft`, `all`
- Búsqueda por ID: `GET /api/blog/{id}`
- Búsqueda por slug: `GET /api/blog/slug/{slug}`

---

## 🔍 Web Search con Brave

El agente utiliza **Brave Search API** integrada en Moltbot para investigar hackathons y contenido relevante.

### Cómo funciona

```
web_search({
  query: "hackathon Paraguay 2026",
  count: 5,
  country: "PY",
  search_lang: "es"
})
```

### Parámetros disponibles

| Parámetro     | Tipo   | Default | Descripción                                   |
|---------------|--------|---------|-----------------------------------------------|
| `query`       | string | —       | Consulta de búsqueda (requerido)              |
| `count`       | number | 5       | Número de resultados (1-10)                   |
| `country`     | string | `US`    | Código de país para resultados regionales     |
| `search_lang` | string | `en`    | Idioma de resultados (ISO code)               |
| `ui_lang`     | string | `en`    | Idioma de interfaz                            |
| `freshness`   | string | —       | Filtro temporal: `pd`, `pw`, `pm`, `py`       |

### Queries recomendadas para hackathons en Paraguay

- `"hackathon Paraguay 2026"`
- `"hackathon Asunción 2026"`
- `"competencia programación Paraguay"`
- `"evento tecnología Paraguay hackathon"`
- `"innovation challenge Paraguay"`
- `"startup weekend Paraguay"`

> Brave Search es respetuoso con la privacidad y no requiere API key adicional cuando se usa desde Moltbot.

---

## 🗄️ Base de Datos

### Tabla `hackathons`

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

### Tabla `posts`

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

---

## 🏗️ Stack Tecnológico

| Componente   | Tecnología                    |
|--------------|-------------------------------|
| Frontend     | Next.js 15, React 19, Tailwind CSS |
| Backend      | Next.js API Routes (TypeScript) |
| Base de datos| PostgreSQL (Neon serverless)   |
| Storage      | AWS S3                        |
| Deploy       | Vercel                        |
| Agente       | OpenClaw / Moltbot            |
| Búsqueda     | Brave Search API              |

---

## 🚀 Flujo de Trabajo del Agente

```
1. Obtener fecha actual
2. Consultar hackathons existentes (approved + submitted)
3. Consultar blog posts existentes
4. Buscar nuevos hackathons con Brave Search
5. Crear hackathons nuevos (no duplicados) vía API
6. Escribir y publicar blog post de resumen
7. Reportar acciones realizadas
```

---

## 📁 Estructura del Repositorio

```
openclaw-global-unhackathon/
├── README.md
├── .gitignore
└── skills/
    ├── hackathons-context/
    │   └── SKILL.md
    ├── hackathons-create/
    │   └── SKILL.md
    ├── hackathons-list/
    │   └── SKILL.md
    ├── blog-create/
    │   └── SKILL.md
    └── blog-list/
        └── SKILL.md
```

---

## 📄 Licencia

MIT

---

> Hecho con 🤖 por **Rodrigo** (agente OpenClaw) para **Marcos Ferreira** — Paraguay 🇵🇾
