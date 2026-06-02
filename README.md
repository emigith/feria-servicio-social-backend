# Feria de Servicio Social Backend

Backend para administrar una feria de servicio social: registro de estudiantes, autenticacion por roles, periodos, oportunidades, inscripciones, check-in por QR, carga de proyectos por CSV, dashboards administrativos y vistas para socios formadores.

El proyecto esta construido con **FastAPI**, **PostgreSQL**, **SQLAlchemy** y **Alembic**, siguiendo una organizacion por capas para mantener rutas, servicios, repositorios, modelos y schemas separados.

## Tabla de Contenido

- [Que resuelve](#que-resuelve)
- [Stack tecnico](#stack-tecnico)
- [Arquitectura](#arquitectura)
- [Modelo de datos](#modelo-de-datos)
- [Requisitos](#requisitos)
- [Configuracion local](#configuracion-local)
- [Hagalo Usted Mismo Paso A Paso](#hagalo-usted-mismo-paso-a-paso)
- [Variables de entorno](#variables-de-entorno)
- [Base de datos y migraciones](#base-de-datos-y-migraciones)
- [Ejecutar el servidor](#ejecutar-el-servidor)
- [Usuarios de prueba](#usuarios-de-prueba)
- [Autenticacion y roles](#autenticacion-y-roles)
- [Endpoints principales](#endpoints-principales)
- [Carga de proyectos por CSV](#carga-de-proyectos-por-csv)
- [Scripts utiles](#scripts-utiles)
- [Flujos del sistema](#flujos-del-sistema)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Troubleshooting](#troubleshooting)
- [Notas de seguridad](#notas-de-seguridad)

## Que Resuelve

Este backend centraliza el ciclo completo de una feria de servicio social:

- Estudiantes se registran e inician sesion con matricula o correo.
- El sistema envia correos de confirmacion y genera QR de acceso.
- Becarios o administradores escanean el QR para registrar check-in.
- Administradores crean periodos, cargan oportunidades, administran cupos y consultan estadisticas.
- Socios formadores consultan sus proyectos, inscritos y dashboard propio.
- Cada estudiante puede tener solo una inscripcion por periodo.
- Las oportunidades respetan capacidad disponible y estado activo/inactivo.

## Stack Tecnico

| Area | Tecnologia |
| --- | --- |
| API | FastAPI |
| Servidor ASGI | Uvicorn |
| Base de datos | PostgreSQL 16 |
| ORM | SQLAlchemy 2 |
| Migraciones | Alembic |
| Validacion | Pydantic 2 |
| Auth | JWT con `python-jose` |
| Password hashing | bcrypt |
| Configuracion | pydantic-settings + `.env` |
| Contenedores | Docker Compose para PostgreSQL |

## Arquitectura

La aplicacion sigue una arquitectura por capas:

```mermaid
flowchart TD
    Client[Frontend / Swagger / Scripts] --> API[FastAPI Routes]
    API --> Deps[Auth Dependencies]
    API --> Services[Services]
    Services --> Repositories[Repositories]
    Repositories --> Models[SQLAlchemy Models]
    Models --> DB[(PostgreSQL)]
    Alembic[Alembic Migrations] --> DB
```

Responsabilidades principales:

| Capa | Responsabilidad |
| --- | --- |
| `app/api/routes` | Define endpoints HTTP, dependencias y codigos de respuesta. |
| `app/services` | Contiene reglas de negocio: registro, login, inscripcion, check-in, dashboards, emails. |
| `app/repositories` | Encapsula queries y operaciones contra la base de datos. |
| `app/models` | Define tablas SQLAlchemy y relaciones. |
| `app/schemas` | Define contratos de entrada/salida con Pydantic. |
| `app/core` | Configuracion, conexion a DB y utilidades de seguridad. |
| `alembic/versions` | Historial de cambios del esquema de base de datos. |
| `scripts` | Seeds, pruebas manuales y utilidades de desarrollo. |

## Modelo De Datos

```mermaid
erDiagram
    STUDENTS ||--o{ ENROLLMENTS : has
    PERIODS ||--o{ OPPORTUNITIES : contains
    PERIODS ||--o{ ENROLLMENTS : groups
    OPPORTUNITIES ||--o{ ENROLLMENTS : receives
    USERS ||--o{ OPPORTUNITIES : owns
    STUDENTS ||--o| CHECKINS : performs
    STUDENTS ||--o{ OTP_CODES : receives

    STUDENTS {
        uuid id PK
        string matricula UK
        string nombre
        string apellido
        string email UK
        string hashed_password
        datetime created_at
    }

    USERS {
        uuid id PK
        string email UK
        string username UK
        string hashed_password
        string plain_password
        enum role
        datetime created_at
    }

    PERIODS {
        uuid id PK
        string name UK
        datetime starts_at
        datetime ends_at
        boolean is_active
    }

    OPPORTUNITIES {
        uuid id PK
        uuid period_id FK
        uuid partner_user_id FK
        string project_code
        string title
        string company
        string modality
        int credit_hours
        int capacity
        boolean is_active
    }

    ENROLLMENTS {
        uuid id PK
        uuid student_id FK
        uuid opportunity_id FK
        uuid period_id FK
        string status
        datetime created_at
    }

    CHECKINS {
        uuid id PK
        uuid student_id FK
        datetime checked_in_at
        string method
        string device
    }
```

Reglas importantes:

- `students.matricula` es unica.
- `students.email` es unico.
- `users.email` y `users.username` son unicos.
- `periods.name` es unico.
- `enrollments` evita duplicados por estudiante y oportunidad.
- `enrollments` limita a un estudiante a una inscripcion por periodo.
- `checkins` permite un solo check-in por estudiante.
- Al eliminar periodos u oportunidades, las relaciones usan cascadas donde corresponde.

## Requisitos

- Python 3.11 o superior recomendado.
- Docker Desktop.
- Git.
- PowerShell, Windows Terminal o una terminal compatible.

## Configuracion Local

Clona el repositorio y entra al directorio:

```powershell
git clone https://github.com/emigith/feria-servicio-social-backend.git
cd feria-servicio-social-backend
```

Crea y activa el entorno virtual:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Si PowerShell bloquea la activacion del entorno:

```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

Instala dependencias:

```powershell
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

## Hagalo Usted Mismo Paso A Paso

Esta guia es el camino corto para levantar el proyecto desde cero y comprobar que todo funciona.

### 1. Abrir una terminal en la carpeta del proyecto

Si ya tienes el repositorio abierto en VS Code, abre una terminal integrada:

```powershell
Ctrl + `
```

Confirma que estas en la raiz del proyecto:

```powershell
pwd
```

Deberias estar en una ruta parecida a:

```text
feria-servicio-social-backend
```

### 2. Crear el entorno virtual

```powershell
python -m venv .venv
```

Activalo:

```powershell
.\.venv\Scripts\Activate.ps1
```

Si aparece un error de permisos de PowerShell, ejecuta:

```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

Y vuelve a activar:

```powershell
.\.venv\Scripts\Activate.ps1
```

Cuando este activo, la terminal deberia mostrar algo como:

```text
(.venv) PS C:\...\feria-servicio-social-backend>
```

### 3. Instalar dependencias

```powershell
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 4. Crear el archivo `.env`

En la raiz del proyecto, crea un archivo llamado `.env` con este contenido:

```env
DATABASE_URL=postgresql+psycopg://feria:feria@localhost:5433/feria

JWT_SECRET=change_me_super_secret
JWT_ALG=HS256
JWT_EXPIRES_MIN=60

MAIL_ENABLED=False
MAIL_FROM=
MAIL_HOST=
MAIL_PORT=587
MAIL_USERNAME=
MAIL_PASSWORD=
MAIL_STARTTLS=True
MAIL_SSL_TLS=False
APP_NAME=Feria de Servicio Social Backend
```

### 5. Levantar PostgreSQL con Docker

Asegurate de que Docker Desktop este abierto. Luego ejecuta:

```powershell
docker compose up -d
```

Verifica que el contenedor este corriendo:

```powershell
docker compose ps
```

### 6. Crear las tablas con Alembic

```powershell
alembic upgrade head
```

Este comando aplica todas las migraciones y deja lista la base de datos.

### 7. Crear datos iniciales

Primero crea admin y becario:

```powershell
python scripts\seed_user.py
```

Despues crea un periodo y oportunidades iniciales:

```powershell
python scripts\seed_periods_opportunities.py
```

Opcionalmente, crea socios formadores:

```powershell
python scripts\seed_partner_users.py
```

Si quieres una base mas llena para demo, agrega estudiantes e inscripciones:

```powershell
python scripts\seed_full.py
```

### 8. Arrancar la API

```powershell
python -m uvicorn app.main:app --reload
```

Si todo salio bien, veras que Uvicorn corre en:

```text
http://127.0.0.1:8000
```

### 9. Abrir Swagger

En el navegador abre:

```text
http://127.0.0.1:8000/docs
```

Swagger es la interfaz visual para probar la API.

### 10. Probar que la API vive

En Swagger, busca:

```text
GET /api/v1/health
```

Ejecutalo. La respuesta correcta es:

```json
{
  "ok": true
}
```

### 11. Iniciar sesion como admin

En Swagger, ejecuta:

```text
POST /api/v1/users/auth/login
```

Body:

```json
{
  "username": "admin",
  "password": "admin12345"
}
```

Copia el `access_token` de la respuesta.

### 12. Autorizar Swagger

Arriba a la derecha, presiona **Authorize**.

Pega el token en el campo de autorizacion. Si Swagger pide el valor completo, usa:

```text
Bearer TU_ACCESS_TOKEN
```

Si solo pide token, pega unicamente el `access_token`.

### 13. Probar un endpoint protegido

Con el token de admin, prueba:

```text
GET /api/v1/admin/stats
```

Si responde con datos del dashboard, el backend ya esta funcionando con autenticacion, base de datos y permisos.

### 14. Registrar un estudiante

Ejecuta:

```text
POST /api/v1/students/auth/register
```

Body:

```json
{
  "matricula": "A01234567",
  "correo": "alumno.demo@tec.mx",
  "password": "Demo1234!",
  "nombre": "Alumno",
  "apellido": "Demo"
}
```

### 15. Iniciar sesion como estudiante

Ejecuta:

```text
POST /api/v1/students/auth/login
```

Body:

```json
{
  "matricula": "A01234567",
  "password": "Demo1234!"
}
```

Copia el token del estudiante y autorizalo en Swagger igual que antes.

### 16. Consultar oportunidades

Con token de estudiante, prueba:

```text
GET /api/v1/opportunities?period=active
```

Si ves una lista de oportunidades, ya puedes probar el flujo de inscripcion.

### 17. Inscribir al estudiante

Copia el `id` de una oportunidad y ejecuta:

```text
POST /api/v1/opportunities/{opportunity_id}/enroll
```

Si la oportunidad tiene cupo y el estudiante no esta inscrito en ese periodo, la API creara la inscripcion.

### 18. Consultar la inscripcion activa

```text
GET /api/v1/students/me/enrollment
```

Este endpoint confirma en que proyecto quedo inscrito el estudiante autenticado.

### 19. Apagar el servidor y la base

Para detener Uvicorn:

```powershell
Ctrl + C
```

Para apagar PostgreSQL:

```powershell
docker compose down
```

Si quieres conservar los datos, usa solo `docker compose down`. No borres el volumen `feria_pgdata` a menos que quieras reiniciar la base desde cero.

### Checklist Rapido

Cuando termines, deberias haber logrado esto:

- Entorno virtual activo.
- Dependencias instaladas.
- `.env` creado.
- PostgreSQL corriendo en Docker.
- Migraciones aplicadas.
- Usuarios seed creados.
- API corriendo en `http://127.0.0.1:8000`.
- Swagger funcionando.
- Login admin exitoso.
- Login estudiante exitoso.
- Consulta de oportunidades exitosa.
- Inscripcion de estudiante creada.

## Variables De Entorno

Crea un archivo `.env` en la raiz del proyecto:

```env
DATABASE_URL=postgresql+psycopg://feria:feria@localhost:5433/feria

JWT_SECRET=change_me_super_secret
JWT_ALG=HS256
JWT_EXPIRES_MIN=60

MAIL_ENABLED=False
MAIL_FROM=
MAIL_HOST=
MAIL_PORT=587
MAIL_USERNAME=
MAIL_PASSWORD=
MAIL_STARTTLS=True
MAIL_SSL_TLS=False
APP_NAME=Feria de Servicio Social Backend
```

Para desarrollo local, `MAIL_ENABLED=False` permite trabajar sin configurar SMTP. Si se habilitan correos, completa los campos `MAIL_*` con las credenciales del proveedor.

## Base De Datos Y Migraciones

Levanta PostgreSQL con Docker:

```powershell
docker compose up -d
```

El contenedor expone PostgreSQL en:

```text
localhost:5433
database: feria
user: feria
password: feria
```

Aplica migraciones:

```powershell
alembic upgrade head
```

Para crear una nueva migracion despues de modificar modelos:

```powershell
alembic revision --autogenerate -m "describe_change"
alembic upgrade head
```

## Ejecutar El Servidor

Arranca la API en modo desarrollo:

```powershell
python -m uvicorn app.main:app --reload
```

URLs principales:

| Recurso | URL |
| --- | --- |
| API root | `http://127.0.0.1:8000/` |
| Health check | `http://127.0.0.1:8000/api/v1/health` |
| Swagger UI | `http://127.0.0.1:8000/docs` |
| OpenAPI JSON | `http://127.0.0.1:8000/openapi.json` |

Respuesta esperada del root:

```json
{
  "message": "Feria Servicio Social API running"
}
```

Respuesta esperada del health check:

```json
{
  "ok": true
}
```

## Usuarios De Prueba

Crea usuarios administrativos:

```powershell
python scripts\seed_user.py
```

Credenciales generadas por el seed:

| Rol | Username | Email | Password |
| --- | --- | --- | --- |
| Admin | `admin` | `admin@feria.mx` | `admin12345` |
| Becario | `intern` | `intern@feria.mx` | `intern12345` |

Crea periodo y oportunidades iniciales:

```powershell
python scripts\seed_periods_opportunities.py
```

Opcionalmente crea usuarios socio formadores de prueba:

```powershell
python scripts\seed_partner_users.py
```

## Autenticacion Y Roles

La API usa JWT Bearer tokens. Incluye el token en cada request protegido:

```http
Authorization: Bearer <access_token>
```

Existen dos tipos de token:

| Tipo | `type` en JWT | Uso |
| --- | --- | --- |
| Estudiante | `student` | Perfil, oportunidades, inscripciones, QR. |
| Usuario interno | `user` | Admin, becario y socio formador. |

Roles de usuarios internos:

| Rol | Valor | Capacidades principales |
| --- | --- | --- |
| Administrador | `admin` | Gestiona oportunidades, socios formadores, estudiantes, estadisticas y carga CSV. |
| Becario | `intern` | Puede participar en flujos operativos como check-in por QR. |
| Socio formador | `socioformador` | Consulta sus oportunidades, inscritos y dashboard. |

Login de usuario interno:

```http
POST /api/v1/users/auth/login
Content-Type: application/json

{
  "username": "admin",
  "password": "admin12345"
}
```

Tambien se puede iniciar sesion con email:

```json
{
  "email": "admin@feria.mx",
  "password": "admin12345"
}
```

Login de estudiante:

```http
POST /api/v1/students/auth/login
Content-Type: application/json

{
  "matricula": "A01234567",
  "password": "password123"
}
```

## Endpoints Principales

Todos los endpoints viven bajo el prefijo:

```text
/api/v1
```

### Salud

| Metodo | Ruta | Auth | Descripcion |
| --- | --- | --- | --- |
| GET | `/health` | Publica | Verifica que la API responde. |

### Autenticacion de estudiantes

| Metodo | Ruta | Auth | Descripcion |
| --- | --- | --- | --- |
| POST | `/students/auth/register` | Publica | Registra estudiante y envia confirmacion. |
| POST | `/students/auth/login` | Publica | Inicia sesion de estudiante. |

### Autenticacion de usuarios internos

| Metodo | Ruta | Auth | Descripcion |
| --- | --- | --- | --- |
| POST | `/users/auth/login` | Publica | Inicia sesion de admin, becario o socio formador. |

### Estudiantes

| Metodo | Ruta | Auth | Descripcion |
| --- | --- | --- | --- |
| GET | `/students/me` | Estudiante | Consulta perfil propio. |
| PATCH | `/students/me` | Estudiante | Actualiza perfil propio. |
| GET | `/students/me/checkin-status` | Estudiante | Consulta si ya hizo check-in. |
| GET | `/students/me/enrollment` | Estudiante | Consulta inscripcion activa. |
| GET | `/students/me/history` | Estudiante | Consulta historial de inscripciones. |
| POST | `/students/verify-info` | Estudiante | Verifica informacion y envia QR. |
| GET | `/students/verify-email-link` | Publica con token | Confirma correo desde link y muestra QR. |
| POST | `/students/becario/scan-qr` | Admin/Becario | Registra check-in escaneando QR. |

### Oportunidades para estudiantes

| Metodo | Ruta | Auth | Descripcion |
| --- | --- | --- | --- |
| GET | `/opportunities?period=active` | Estudiante | Lista oportunidades del periodo activo. |
| GET | `/opportunities?period=<period_uuid>` | Estudiante | Lista oportunidades de un periodo especifico. |
| GET | `/opportunities/{opportunity_id}` | Estudiante | Consulta detalle de oportunidad. |
| POST | `/opportunities/{opportunity_id}/enroll` | Estudiante | Inscribe al estudiante autenticado. |

### Periodos

| Metodo | Ruta | Auth | Descripcion |
| --- | --- | --- | --- |
| GET | `/periods` | Cualquier JWT valido | Lista periodos. |
| GET | `/periods/active` | Admin/Becario | Consulta periodo activo. |
| POST | `/periods` | Admin/Becario | Crea periodo. |

### Administracion

| Metodo | Ruta | Auth | Descripcion |
| --- | --- | --- | --- |
| GET | `/admin/stats` | Admin | KPIs generales del dashboard. |
| GET | `/admin/students/search?q=<texto>` | Admin | Busca estudiantes por nombre, apellido o matricula. |
| GET | `/admin/students/export` | Admin | Exporta inscripciones activas. |
| GET | `/admin/opportunities` | Admin | Lista todas las oportunidades. |
| POST | `/admin/opportunities` | Admin | Crea oportunidad. |
| PUT | `/admin/opportunities/{id}` | Admin | Edita oportunidad. |
| PATCH | `/admin/opportunities/{id}/activate` | Admin | Activa oportunidad. |
| PATCH | `/admin/opportunities/{id}/deactivate` | Admin | Desactiva oportunidad. |
| GET | `/admin/opportunities/{id}/enrollments` | Admin | Lista inscritos de una oportunidad. |
| GET | `/admin/opportunities/count/by-period/{period_id}` | Admin | Cuenta oportunidades por periodo. |
| DELETE | `/admin/opportunities/enrollments/{enrollment_id}` | Admin | Elimina una inscripcion. |
| DELETE | `/admin/opportunities/by-period/{period_id}` | Admin | Elimina oportunidades de un periodo. |
| DELETE | `/admin/opportunities` | Admin | Elimina todas las oportunidades y socios formadores. |
| POST | `/admin/socioformadores/upload` | Admin | Carga CSV de proyectos y crea socios formadores. |
| GET | `/admin/socioformadores` | Admin | Lista socios formadores, credenciales y proyectos. |

### Socio formador

| Metodo | Ruta | Auth | Descripcion |
| --- | --- | --- | --- |
| GET | `/partner/dashboard` | Socio formador | Dashboard general del socio formador. |
| GET | `/partner/opportunities` | Socio formador | Lista oportunidades asignadas. |
| GET | `/partner/opportunities/{id}/enrollments` | Socio formador | Consulta inscritos de una oportunidad propia. |
| GET | `/partner/opportunities/{id}/dashboard` | Socio formador | Dashboard de una oportunidad propia. |

### Debug de auth

| Metodo | Ruta | Auth | Descripcion |
| --- | --- | --- | --- |
| GET | `/debug-auth/student-me` | Estudiante | Inspecciona token de estudiante. |
| GET | `/debug-auth/user-me` | Usuario interno | Inspecciona token de usuario. |
| GET | `/debug-auth/admin-or-intern` | Admin/Becario | Verifica permisos internos. |

## Carga De Proyectos Por CSV

El endpoint:

```text
POST /api/v1/admin/socioformadores/upload
```

recibe un archivo `.csv`, agrupa los proyectos por empresa, crea un usuario `socioformador` por empresa y vincula sus proyectos al periodo activo.

Columnas esperadas por el parser:

| Columna | Uso |
| --- | --- |
| `id` | Codigo del proyecto, guardado como `project_code`. |
| `company` | Empresa o socio formador. Se usa para agrupar proyectos. |
| `title` | Nombre del proyecto. |
| `description` | Descripcion del proyecto. |
| `location` | Ubicacion. |
| `modality` | Modalidad original. Se traduce a `Presencial`, `Mixto` o `Remoto`. |
| `capacity` | Cupos disponibles. Si falta o es invalida, se usa `10`. |
| `credit_hours` | Horas de servicio. |
| `is_active` | `TRUE`, `1`, `YES` o `SI` activan la oportunidad. |

Ejemplo minimo:

```csv
id,company,title,description,location,modality,capacity,credit_hours,is_active
PRJ-001,Fundacion Aliada,Apoyo comunitario,Acompanamiento en actividades sociales,CDMX,PSP | Proyecto Solidario Presencial,20,80,TRUE
PRJ-002,Fundacion Aliada,Analisis de datos,Limpieza y analisis de bases,Remoto,CLIN | Proyecto Solidario Linea,10,60,TRUE
```

Respuesta esperada:

```json
{
  "total_companies": 1,
  "period": "2026_S1",
  "credentials": [
    {
      "company": "Fundacion Aliada",
      "username": "fundacion_aliada",
      "plain_password": "SF-AB12-CD34",
      "projects_count": 2
    }
  ]
}
```

## Scripts Utiles

| Script | Proposito |
| --- | --- |
| `scripts/seed_user.py` | Crea usuarios admin e intern. |
| `scripts/seed_periods_opportunities.py` | Crea un periodo activo y oportunidades base. |
| `scripts/seed_partner_users.py` | Crea socios formadores de prueba. |
| `scripts/seed_full.py` | Crea estudiantes realistas e inscripciones distribuidas. |
| `scripts/test_api.py` | Prueba manual de login admin y busqueda de estudiantes. |
| `scripts/test_search.py` | Prueba directa de query de busqueda en DB. |
| `check_duplicates.py` | Utilidad para detectar duplicados. |

Orden sugerido para una base local de demo:

```powershell
docker compose up -d
alembic upgrade head
python scripts\seed_user.py
python scripts\seed_periods_opportunities.py
python scripts\seed_partner_users.py
python scripts\seed_full.py
python -m uvicorn app.main:app --reload
```

## Flujos Del Sistema

### Flujo de estudiante

```mermaid
sequenceDiagram
    participant E as Estudiante
    participant API as API
    participant DB as PostgreSQL
    participant Mail as Email

    E->>API: POST /students/auth/register
    API->>DB: Crea estudiante con password hasheado
    API->>Mail: Envia confirmacion
    E->>API: POST /students/auth/login
    API-->>E: JWT de estudiante
    E->>API: GET /opportunities?period=active
    API-->>E: Oportunidades disponibles
    E->>API: POST /opportunities/{id}/enroll
    API->>DB: Crea inscripcion
    API->>Mail: Envia confirmacion de inscripcion
```

### Flujo de check-in

```mermaid
sequenceDiagram
    participant E as Estudiante
    participant B as Becario/Admin
    participant API as API
    participant DB as PostgreSQL

    E->>API: Verifica info y obtiene QR
    B->>API: POST /students/becario/scan-qr
    API->>DB: Valida estudiante y registra check-in
    API-->>B: Check-in confirmado
```

### Flujo de administracion

```mermaid
sequenceDiagram
    participant A as Admin
    participant API as API
    participant DB as PostgreSQL

    A->>API: POST /users/auth/login
    API-->>A: JWT de usuario admin
    A->>API: POST /periods
    API->>DB: Crea periodo
    A->>API: POST /admin/socioformadores/upload
    API->>DB: Crea socios formadores y oportunidades
    A->>API: GET /admin/stats
    API-->>A: KPIs del dashboard
```

## Estructura Del Proyecto

```text
.
|-- alembic/
|   |-- env.py
|   |-- script.py.mako
|   `-- versions/
|-- app/
|   |-- api/
|   |   |-- router.py
|   |   `-- routes/
|   |-- core/
|   |   |-- config.py
|   |   |-- db.py
|   |   `-- security.py
|   |-- models/
|   |-- repositories/
|   |-- schemas/
|   |-- services/
|   `-- main.py
|-- docs/
|-- scripts/
|-- docker-compose.yml
|-- requirements.txt
|-- alembic.ini
`-- README.md
```

## Troubleshooting

### `DATABASE_URL` no existe

Verifica que `.env` exista en la raiz y tenga:

```env
DATABASE_URL=postgresql+psycopg://feria:feria@localhost:5433/feria
```

### PostgreSQL no responde

Confirma que Docker este corriendo:

```powershell
docker compose ps
```

Reinicia el servicio:

```powershell
docker compose down
docker compose up -d
```

### Las tablas no existen

Ejecuta migraciones:

```powershell
alembic upgrade head
```

### No puedo activar `.venv` en PowerShell

Habilita scripts para tu usuario:

```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

Despues activa de nuevo:

```powershell
.\.venv\Scripts\Activate.ps1
```

### Swagger carga, pero endpoints protegidos regresan 401

1. Haz login en `/api/v1/users/auth/login` o `/api/v1/students/auth/login`.
2. Copia el `access_token`.
3. En Swagger, presiona **Authorize**.
4. Pega el token como Bearer token.

### Una ruta regresa 403

El token es valido, pero el rol no tiene permisos para ese endpoint. Revisa si estas usando token de estudiante, admin, intern o socio formador.

## Notas De Seguridad

- Nunca subir `.env` al repositorio.
- Cambiar `JWT_SECRET` antes de usar el sistema fuera de desarrollo.
- Las contrasenas se guardan hasheadas con bcrypt.
- Los JWT estan firmados; no estan cifrados. No guardar informacion sensible dentro del payload.
- En produccion, reemplazar `allow_origins=["*"]` por dominios especificos.
- La columna `plain_password` existe para entregar credenciales generadas de socios formadores; debe tratarse como informacion sensible.
- Revisar configuracion SMTP antes de habilitar `MAIL_ENABLED=True`.

## Estado Actual

El backend ya cubre los modulos centrales:

- Auth de estudiantes.
- Auth de usuarios internos.
- Roles: admin, intern y socioformador.
- Periodos.
- Oportunidades.
- Inscripciones.
- Check-in por QR.
- Dashboards.
- Carga masiva por CSV.
- Seeds para demo.
- Migraciones Alembic.

Siguiente paso natural: agregar pruebas automatizadas con `pytest`, separar configuracion de desarrollo/produccion y endurecer CORS, logging y manejo de secretos para despliegue.
