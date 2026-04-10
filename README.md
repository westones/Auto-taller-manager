# Taller App

Sistema de gestión para talleres mecánicos desarrollado con Laravel 12 + Inertia.js + React.

## Descripción

Taller App es una aplicación web profesional para la gestión integral de talleres mecánicos. Permite administrar clientes, vehículos, órdenes de trabajo, inventario de repuestos y facturación.

## Tecnologías

| Tecnología | Versión | Descripción |
|------------|---------|-------------|
| Laravel | 12.x | Framework PHP backend |
| PHP | 8.2+ | Lenguaje de programación |
| Inertia.js | - | SPA sin API |
| React | 18.x | Frontend UI |
| MySQL/MariaDB | 8.x/10.x | Base de datos |
| Tailwind CSS | 3.x | Estilos |
| Vite | 5.x | Build tool |

## Características Principales

### Gestión de Usuarios y Roles
- Sistema de autenticación completo (Laravel Breeze)
- Roles: Administrador, Recepcionista, Mecánico
- Control de acceso basado en roles

### Funcionalidades
- Dashboard con métricas en tiempo real
- Gestión de clientes y vehículos
- Órdenes de trabajo
- Inventario de repuestos
- Facturación
- Reportes y estadísticas

## Requisitos del Sistema

- PHP >= 8.2
- Composer >= 2.x
- Node.js >= 18.x
- NPM >= 9.x
- MySQL >= 8.0 o MariaDB >= 10.4
- Extensiones PHP: pdo_mysql, mbstring, xml, curl

## Instalación

### 1. Clonar el repositorio
```bash
git clone https://github.com/tu-usuario/taller-app.git
cd taller-app
```

### 2. Instalar dependencias PHP
```bash
composer install
```

### 3. Instalar dependencias JavaScript
```bash
npm install
```

### 4. Configurar entorno
```bash
# Copiar archivo de configuración
copy .env.example .env

# Generar clave de aplicación
php artisan key:generate
```

### 5. Configurar base de datos

Edita el archivo `.env` con tus credenciales:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=taller_app
DB_USERNAME=tu_usuario
DB_PASSWORD=tu_password
```

### 6. Ejecutar migraciones
```bash
php artisan migrate
```

### 7. Compilar assets
```bash
npm run build
```

### 8. Iniciar el servidor
```bash
php artisan serve
```

La aplicación estará disponible en: `http://localhost:8000`

## Configuración Rápida (Composer)

```bash
composer run setup
```

Este comando ejecuta automáticamente:
- `composer install`
- `php artisan key:generate`
- `php artisan migrate`
- `npm install`
- `npm run build`

## Desarrollo

### Iniciar entorno de desarrollo
```bash
composer run dev
```

Esto inicia simultáneamente:
- Servidor PHP (`php artisan serve`)
- Cola de trabajos (`php artisan queue:listen`)
- Logs en tiempo real (`php artisan pail`)
- Vite para hot-reload (`npm run dev`)

### Ejecutar tests
```bash
composer run test
# o
php artisan test
```

## Estructura del Proyecto

```
taller-app/
├── app/
│   ├── Http/Controllers/     # Controladores
│   ├── Models/               # Modelos Eloquent
│   └── Providers/            # Service Providers
├── bootstrap/
├── config/                   # Archivos de configuración
├── database/
│   ├── migrations/           # Migraciones de BD
│   └── seeders/              # Semillas de datos
├── public/                   # Archivos públicos
├── resources/
│   ├── js/                   # Componentes React
│   └── views/                # Vistas Inertia
├── routes/
│   └── web.php               # Rutas web
├── storage/                  # Almacenamiento
├── tests/                    # Tests PHPUnit
├── .env.example              # Variables de entorno ejemplo
├── composer.json             # Dependencias PHP
├── package.json              # Dependencias JS
└── vite.config.js            # Configuración Vite
```

## Variables de Entorno

| Variable | Descripción | Valor por defecto |
|----------|-------------|-------------------|
| `APP_NAME` | Nombre de la aplicación | Laravel |
| `APP_ENV` | Entorno | local |
| `APP_DEBUG` | Modo debug | true |
| `APP_URL` | URL de la aplicación | http://localhost |
| `DB_CONNECTION` | Driver de BD | mysql |
| `DB_HOST` | Host de BD | 127.0.0.1 |
| `DB_PORT` | Puerto de BD | 3306 |
| `DB_DATABASE` | Nombre de BD | taller_app |

## Seguridades Implementadas

- CSRF Protection
- XSS Prevention
- SQL Injection Protection (Eloquent ORM)
- Authentication & Authorization
- Password Hashing (bcrypt)
- Session Security

## Licencia

Este proyecto está bajo la Licencia MIT.

## Autor

Desarrollado como proyecto de práctica para gestión de talleres mecánicos.

---

<p align="center">
  <a href="https://laravel.com" target="_blank">
    <img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="200" alt="Laravel Logo">
  </a>
</p>
