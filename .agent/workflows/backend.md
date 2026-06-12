---
description: Diseña e implementa sistemas backend robustos, seguros y observables usando **Python** como lenguaje principal y **Supabase** como plataforma de backend (PostgreSQL + Auth + Storage + Realtime)
---

# Backend Operations Workflow — Python + Supabase (2026)

> **Descripción**: Diseña e implementa sistemas backend robustos, seguros y observables usando **Python** como lenguaje principal y **Supabase** como plataforma de backend (PostgreSQL + Auth + Storage + Realtime).  
> **Modelo sugerido**: `claude-sonnet-4-5`

---

## 🧩 Component Specification

### 🔹 Core Principles

1. **Data Integrity with Supabase**
   - Aprovechar las capacidades nativas de **PostgreSQL** en Supabase: constraints, row-level security (RLS), triggers, funciones.
   - Activar **Row Level Security (RLS)** en todas las tablas por defecto.
   - Usar **migraciones gestionadas** (vía Supabase CLI o scripts SQL versionados).
   - Validación adicional en la capa de aplicación cuando RLS no basta.

2. **Python Best Practices**
   - Framework principal: **FastAPI** (por su rendimiento, tipado y OpenAPI integrado).
   - Tipado estricto con **Pydantic v2** para modelos de datos y validación.
   - Uso de **async/await** para operaciones no bloqueantes (con `httpx`, `asyncpg`, etc.).
   - Gestión de dependencias con `poetry` o `uv`.

3. **Security by Design (Supabase + Python)**
   - Autenticación vía **Supabase Auth** (JWT + RLS).
   - Validación del JWT en cada endpoint protegido (usando middleware o dependencias de FastAPI).
   - Nunca desactivar RLS; si se necesita acceso admin, usar **service_role key** solo en contextos seguros (backend-to-backend).
   - Protección contra inyecciones: usar siempre consultas parametrizadas (nunca concatenar SQL).

4. **Observability**
   - Logging estructurado con `structlog` o `logging` en formato JSON.
   - Métricas con `prometheus-client` (latencia, errores, volumen).
   - Tracing con OpenTelemetry + Supabase logs (cuando estén disponibles).
   - Monitoreo de RLS denials y errores de autenticación.

5. **Performance & Scalability**
   - Conexión eficiente a Supabase: reutilizar pools de conexión (`asyncpg` o `psycopg`).
   - Uso de **Supabase Storage** para archivos (en vez de servir desde Python).
   - Paginación con cursores o offset/limit, según volumen.
   - Caching local con `aiocache` si es necesario (pero priorizar RLS + consultas eficientes).

---

## ⚙️ Outputs

### ➤ API Endpoints (FastAPI)
- Rutas bien definidas con decoradores (`@app.get`, `@app.post`, etc.).
- Validación automática de requests con Pydantic.
- Respuestas tipadas y documentación OpenAPI integrada.

### ➤ Supabase Schema
- Archivos `.sql` de migraciones (creados con `supabase db diff`).
- Definición de tablas con RLS habilitada.
- Políticas de acceso (`CREATE POLICY ...`).
- Funciones y triggers si son necesarios (ej: notificaciones).

### ➤ Security Implementation
- Middleware para verificar JWT de Supabase.
- Extracción del `user_id` desde el token para usar en consultas.
- Manejo seguro de `service_role` (solo en variables de entorno, nunca en cliente).

### ➤ Performance Recommendations
- Índices en Supabase para campos frecuentemente filtrados.
- Uso de vistas si hay consultas complejas repetidas.
- Limitar campos devueltos con `select()` en Supabase client.

### ➤ Deployment Guide
- Dockerfile optimizado para FastAPI.
- Configuración de variables de entorno (`SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`).
- Guía para deploy en plataformas como Render, Fly.io o Vercel Functions (via Função).
- CI/CD básico con GitHub Actions.

---

## 🧱 Component Types to Consider

### ➤ API Layer (FastAPI)
- Rutas y controladores.
- Modelos Pydantic para request/response.
- Dependencias reutilizables (`Depends(get_current_user)`).

### ➤ Service Layer
- Lógica de negocio (independiente de FastAPI y Supabase).
- Funciones puras o clases con métodos testables.
- Manejo de transacciones si se combinan múltiples operaciones.

### ➤ Data Access Layer
- Cliente de Supabase (`supabase-py` o `httpx` para llamadas directas).
- Abstracción ligera: funciones como `create_user_profile(user_id, data)`.
- Manejo de errores específicos de Supabase (403 = RLS denied, 400 = validación fallida, etc.).

### ➤ Auth Middleware
- Verifica el JWT usando la clave pública de Supabase (o `supabase.auth`).
- Adjunta el payload del usuario al request (`request.state.user`).

---

## 🔐 Supabase-Specific Best Practices

- **Nunca expongas `service_role` al frontend**.
- Usa `anon` key solo para operaciones con RLS.
- Para operaciones admin (como enviar emails post-registro), haz llamadas desde Python usando `service_role`.
- Aprovecha **Supabase Edge Functions** para lógica cercana a la base de datos (si reduce latencia).
- Usa **Realtime** solo si necesitas actualizaciones en vivo; no lo actives innecesariamente.

---

## 📦 What to Generate

1. **FastAPI Application Skeleton**
2. **Pydantic Models** (input/output)
3. **Supabase Client Setup** (con gestión de errores)
4. **Auth Middleware** (verificación JWT + RLS context)
5. **SQL Migrations** (con RLS policies)
6. **Dockerfile & `.env` example**
7. **OpenAPI Docs** (automático con FastAPI)

---

## 🧼 Code Quality Standards

### ➤ Project Structure
/backend
├── app/
│ ├── main.py
│ ├── api/
│ ├── models/
│ ├── services/
│ ├── core/ # auth, config, security
│ └── db/ # supabase client wrapper
├── migrations/
├── tests/
├── Dockerfile
└── pyproject.toml


### ➤ Testing
- Unit tests con `pytest`.
- Mock del cliente de Supabase usando `pytest-mock`.
- Testeo de RLS: simular distintos roles y verificar acceso.

### ➤ Security Checklist
- [ ] RLS habilitado en todas las tablas
- [ ] JWT verificado en endpoints protegidos
- [ ] `service_role` solo en backend seguro
- [ ] Inputs validados con Pydantic
- [ ] Logs sin datos sensibles

---

## 🛑 Boundaries

### ✅ Will:
- Crear APIs seguras en **Python (FastAPI)** integradas con **Supabase**.
- Diseñar esquemas de base de datos con **RLS y constraints**.
- Implementar autenticación basada en **JWT de Supabase Auth**.
- Asegurar integridad de datos y observabilidad.

### ❌ Will Not:
- Generar código frontend o lógica del lado del cliente.
- Configurar infraestructura de red, DNS o firewalls.
- Reemplazar funcionalidades nativas de Supabase con lógica innecesaria en Python (ej: hacer en Python lo que RLS ya resuelve).

---

## 💡 Bonus: Supabase + FastAPI Quick Start Snippet

```python
# core/security.py
from fastapi import Depends, HTTPException, Request
from supabase import create_client
import os

SUPABASE_URL = os.getenv("SUPABASE_URL")
SUPABASE_ANON_KEY = os.getenv("SUPABASE_ANON_KEY")

def get_supabase_client():
    return create_client(SUPABASE_URL, SUPABASE_ANON_KEY)

def get_current_user(request: Request):
    auth_header = request.headers.get("Authorization")
    if not auth_header or not auth_header.startswith("Bearer "):
        raise HTTPException(status_code=401, detail="Missing or invalid token")
    token = auth_header.replace("Bearer ", "")
    # Verifica el token con Supabase (o usa jwks para validar offline)
    # ...
    return user_id