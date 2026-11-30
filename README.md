# SIS-UNEXO: Sistema de información web para la gestión académica de UNEXO

Proyecto #2 de la materia INF513 – Tecnología Web, UAGRM – FICCT.
Docente: M. Sc. Evans Balcázar Veizaga · Grupo 06 (grupo06sc) · Gestión 2026-2

**Integrantes:** Franco Martinez Andres · Fuentes Daniela Alejandra · Sibaute Manrrique Juan

## Descripción

Sistema web para gestionar programas, módulos, cohortes, grupos, matrículas, notas y pagos de la formación continua de UNEXO. Incluye inscripción y pago en línea con Stripe (modo de prueba) e integración con el CRM de ventas mediante una API REST.

## Arquitectura de tres capas

| Capa | Tecnología | Ubicación en el código |
|---|---|---|
| Presentación | React 19 + TypeScript + Vite (SPA) | `frontend/` |
| Lógica de negocio | Laravel 13, API REST `/api/v1`, Sanctum | `routes/api/`, `app/Http/Controllers/Api/V1/`, `app/Actions/`, `app/Services/` |
| Persistencia | PostgreSQL | `database/migrations/`, `db_grupo06sc.sql` |

La SPA consume la API con tokens Bearer de Sanctum. El CRM usa la misma API con tokens por permiso.

## Funcionalidades

- Usuarios y roles (RBAC): administrador, docente y estudiante. El menú cambia según los permisos del rol, definidos en `config/acceso.php`.
- Catálogo de programas y módulos, y oferta académica.
- Planificación de cohortes, que genera un grupo por módulo, con docente, horario y enlace de Meet, y detección de cruces de horario.
- Matrículas con control de cupos, registro de notas y la sección "Mis cursos" para estudiantes.
- Pagos en línea con Stripe Checkout (modo de prueba), métodos de pago, pagos únicos y planes en cuotas.
- Bitácora de auditoría de accesos.
- Panel de estadísticas, búsqueda global en la cabecera y contador de visitas en el pie de página.
- Temas Niños, Jóvenes y Adultos; modo día, noche o automático; tamaño de letra y alto contraste.
- Validaciones en cliente y servidor, con mensajes en español.
- Integración con el CRM mediante `GET /api/v1/catalogo` y `POST /api/v1/matriculas`.

## Tecnologías

- **Backend:** PHP 8.3 o superior, Laravel 13, Laravel Sanctum, Stripe
- **Frontend:** React 19, React Router 7, Axios, TypeScript, Vite
- **Base de datos:** PostgreSQL
- **Pruebas:** PHPUnit

## Estructura principal

```
frontend/                      SPA en React (src/ organizado por funcionalidad)
app/Http/Controllers/Api/V1/   Controladores de la API
app/Actions/                   Reglas de negocio que afectan varias tablas
app/Services/                  Pasarela de pago y procesador de pagos
app/Models/                    Modelos Eloquent
config/acceso.php              Matriz de acceso por rol
routes/api.php, routes/api/    Rutas de la API
database/migrations/           Migraciones
database/seeders/              Datos iniciales y usuarios de prueba
tests/                         Pruebas PHPUnit
db_grupo06sc.sql               Volcado de la base de datos
```

## Instalación local

Requisitos: PHP 8.3 o superior, Composer, Node.js 22 o superior y PostgreSQL.

```bash
git clone https://github.com/DanielaFuentes26/inf513-proyecto2.git
cd inf513-proyecto2

composer install
cp .env.example .env
php artisan key:generate
```

Configura en `.env` la conexión a PostgreSQL y las claves de prueba de Stripe. Luego:

```bash
php artisan migrate --seed

npm install
php artisan serve     # en una terminal
npm run dev           # en otra terminal, para el frontend
```

Para compilar el frontend de producción usa `npm run build`.

## Pruebas

```bash
php artisan test
```

## Usuarios de prueba

Creados por el seeder. Solo para el entorno de prueba.

| Rol | Correo | Documento | Contraseña |
|---|---|---|---|
| Administrador | admin@unexo.test | 10000001 | password |
| Docente | docente@unexo.test | 10000002 | password |
| Estudiante | estudiante@unexo.test | 10000003 | password |

Para pagar en Stripe (modo de prueba) usa la tarjeta `4242 4242 4242 4242`, cualquier fecha futura y cualquier CVC.

## API para el CRM

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/v1/catalogo` | Programas y módulos abiertos, con sus cohortes y grupos |
| POST | `/api/v1/matriculas` | Crea la matrícula de un lead del CRM |

Para generar el token del CRM usa `php artisan crm:token`. En producción activa `CRM_API_REQUIERE_TOKEN=true`. La documentación completa está en `API_CRM.md`.

## Despliegue

- Aplicación: https://www.tecnoweb.org.bo/inf513/grupo06sc/proyecto2
- Base de datos: PostgreSQL en `db.tecnoweb.org.bo`, esquema `db_grupo06sc`

## Documentación técnica

La documentación técnica completa (requisitos, casos de uso, análisis, diseño, base de datos y anexos) está en el archivo `Documentacion_Tecnica_INF513-P2_grupo06sc.docx`, incluido en el tarball de entrega.
