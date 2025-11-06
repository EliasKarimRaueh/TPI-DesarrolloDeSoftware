# 🎮 Video Game Management System
🇺🇸 English | 🇪🇸 Español

## 📋 Project Description
Full-stack video game management system developed with Node.js (backend) and React (frontend). Implements a complete architecture for managing games, developers, genres, and platforms, with user authentication and data management.

## 🏗️ System Architecture

### 🚀 Features
#### 🔐 Security
- User authentication
- Protected routes
- Session management
- CORS configured for development

#### 📊 Services
- **Backend (Node.js)**:
  - RESTful API
  - SQLite database
  - User management
  - Complete CRUD for all entities

- **Frontend (React)**:
  - Modern user interface
  - State management
  - Validated forms
  - Responsive design

### 🛠️ Technologies
- **Backend**:
  - Node.js
  - Express.js
  - SQLite
  - Jest (Testing)
  
- **Frontend**:
  - React
  - Vite
  - CSS Modules
  - React Router

## ⚙️ Initial Setup

### 1️⃣ Prerequisites
```bash
# Node.js installed
node --version

# Git to clone repository
git --version
```

### 2️⃣ Clone and Configure
```bash
# Clone repository
git clone https://github.com/EliasKarimRaueh/TPI-DesarrolloDeSoftware.git
cd TPI-DesarrolloDeSoftware

# Install backend dependencies
cd backend
npm install

# Install frontend dependencies
cd ../frontend
npm install
```

### 🚀 Installation and Execution

#### Option 1: Development execution
Terminal 1 - Backend:
```bash
cd backend
npm run dev
```

Terminal 2 - Frontend:
```bash
cd frontend
npm run dev
```

### 🔌 Ports and Endpoints

| Service | Port | Base URL | Documentation |
|----------|---------|-----------|---------------|
| Backend | 3000 | http://localhost:3000 | /api |
| Frontend | 5173 | http://localhost:5173 | N/A |

### 🛣️ Backend Routes

#### Games
- GET /api/juegos - List games
- POST /api/juegos - Create game
- PUT /api/juegos/:id - Update game
- DELETE /api/juegos/:id - Delete game

#### Developers
- GET /api/desarrolladores - List developers
- POST /api/desarrolladores - Create developer
- PUT /api/desarrolladores/:id - Update developer
- DELETE /api/desarrolladores/:id - Delete developer

#### Genres
- GET /api/generos - List genres
- POST /api/generos - Create genre
- PUT /api/generos/:id - Update genre
- DELETE /api/generos/:id - Delete genre

#### Platforms
- GET /api/plataformas - List platforms
- POST /api/plataformas - Create platform
- PUT /api/plataformas/:id - Update platform
- DELETE /api/plataformas/:id - Delete platform

### 🧪 Testing
```bash
# Run backend tests
cd backend
npm test
```

## 📁 Project Structure
```
project/
├── backend/                    # 🖥️ Node.js Server
│   ├── base-orm/              # ORM Configuration
│   ├── routes/                # API Routes
│   ├── seguridad/             # Authentication
│   └── tests/                 # Tests
├── frontend/                   # 🎨 React Client
│   ├── src/
│   │   ├── components/        # React Components
│   │   ├── services/          # API Services
│   │   └── assets/           # Static Resources
```

## 📊 Main Features

### 🎮 Game Management
- Complete game CRUD
- Developer association
- Genre assignment
- Platform compatibility
- Prices and release dates

### 👨‍💻 Developer Management
- Developer registration
- Game history
- Detailed information
- Active/inactive status

### 🎯 Genre Management
- Game categorization
- Filter by genre
- Genre statistics

### 🖥️ Platform Management
- Platform registration
- Game compatibility
- Filter by platform

## 🐛 Troubleshooting

### Common Issues

**Error: Port 3000 in use**
```bash
# Check which process is using the port
netstat -ano | findstr :3000
# Change port in config.js if needed
```

**Error: Database**
```bash
# Check database file
ls backend/.data/
# Recreate database if needed
cd backend
node base-orm/sqlite-init.js
```

## 📈 Monitoring and Development

### Manual Testing
1. Start backend and frontend
2. Register new user
3. Test CRUD for each entity
4. Verify relationships

### Commit Structure
- feat: new functionality
- fix: bug fixes
- docs: documentation
- refactor: code refactoring
- test: add tests

## 📞 Contact and Support

- **Developer**: Elias Karim Raueh
- **University**: UTN Facultad Regional Córdoba
- **Subject**: Software Development
- **Repository**: TPI-DesarrolloDeSoftware

## 🎓 National Technological University - Córdoba Regional Faculty
Software Development - TPI 2025

---

# 🎮 Sistema de Gestión de Videojuegos
🇪🇸 Español | 🇺🇸 English

## 📋 Descripción del Proyecto
Sistema full-stack para gestión de videojuegos desarrollado con Node.js (backend) y React (frontend). Implementa una arquitectura completa para la administración de juegos, desarrolladores, géneros y plataformas, con autenticación de usuarios y gestión de datos.

## 🏗️ Arquitectura del Sistema

### 🚀 Características
#### 🔐 Seguridad
- Autenticación de usuarios
- Protección de rutas
- Gestión de sesiones
- CORS configurado para desarrollo

#### 📊 Servicios
- **Backend (Node.js)**:
  - API RESTful
  - Base de datos SQLite
  - Gestión de usuarios
  - CRUD completo para todas las entidades

- **Frontend (React)**:
  - Interfaz de usuario moderna
  - Gestión de estado
  - Formularios validados
  - Diseño responsive

### 🛠️ Tecnologías
- **Backend**:
  - Node.js
  - Express.js
  - SQLite
  - Jest (Testing)
  
- **Frontend**:
  - React
  - Vite
  - CSS Modules
  - React Router

## ⚙️ Configuración Inicial

### 1️⃣ Prerrequisitos
```bash
# Node.js instalado
node --version

# Git para clonar el repositorio
git --version
```

### 2️⃣ Clonar y Configurar
```bash
# Clonar el repositorio
git clone https://github.com/EliasKarimRaueh/TPI-DesarrolloDeSoftware.git
cd TPI-DesarrolloDeSoftware

# Instalar dependencias del backend
cd backend
npm install

# Instalar dependencias del frontend
cd ../frontend
npm install
```

### 🚀 Instalación y Ejecución

#### Opción 1: Ejecución en desarrollo
Terminal 1 - Backend:
```bash
cd backend
npm run dev
```

Terminal 2 - Frontend:
```bash
cd frontend
npm run dev
```

### 🔌 Puertos y Endpoints

| Servicio | Puerto | URL Base | Documentación |
|----------|---------|-----------|---------------|
| Backend | 3000 | http://localhost:3000 | /api |
| Frontend | 5173 | http://localhost:5173 | N/A |

### 🛣️ Rutas del Backend

#### Juegos
- GET /api/juegos - Lista de juegos
- POST /api/juegos - Crear juego
- PUT /api/juegos/:id - Actualizar juego
- DELETE /api/juegos/:id - Eliminar juego

#### Desarrolladores
- GET /api/desarrolladores - Lista de desarrolladores
- POST /api/desarrolladores - Crear desarrollador
- PUT /api/desarrolladores/:id - Actualizar desarrollador
- DELETE /api/desarrolladores/:id - Eliminar desarrollador

#### Géneros
- GET /api/generos - Lista de géneros
- POST /api/generos - Crear género
- PUT /api/generos/:id - Actualizar género
- DELETE /api/generos/:id - Eliminar género

#### Plataformas
- GET /api/plataformas - Lista de plataformas
- POST /api/plataformas - Crear plataforma
- PUT /api/plataformas/:id - Actualizar plataforma
- DELETE /api/plataformas/:id - Eliminar plataforma

### 🧪 Testing
```bash
# Ejecutar tests del backend
cd backend
npm test
```

## 📁 Estructura del Proyecto
```
proyecto/
├── backend/                    # 🖥️ Servidor Node.js
│   ├── base-orm/              # Configuración ORM
│   ├── routes/                # Rutas API
│   ├── seguridad/             # Autenticación
│   └── tests/                 # Tests
├── frontend/                   # 🎨 Cliente React
│   ├── src/
│   │   ├── components/        # Componentes React
│   │   ├── services/          # Servicios API
│   │   └── assets/           # Recursos estáticos
```

## 📊 Funcionalidades Principales

### 🎮 Gestión de Juegos
- CRUD completo de juegos
- Asociación con desarrolladores
- Asignación de géneros
- Compatibilidad con plataformas
- Precios y fechas de lanzamiento

### 👨‍💻 Gestión de Desarrolladores
- Registro de desarrolladores
- Historial de juegos
- Información detallada
- Estado activo/inactivo

### 🎯 Gestión de Géneros
- Categorización de juegos
- Filtrado por género
- Estadísticas por género

### 🖥️ Gestión de Plataformas
- Registro de plataformas
- Compatibilidad de juegos
- Filtrado por plataforma

## 🐛 Troubleshooting

### Problemas Comunes

**Error: Puerto 3000 ocupado**
```bash
# Verificar qué proceso usa el puerto
netstat -ano | findstr :3000
# Cambiar puerto en config.js si es necesario
```

**Error: Base de datos**
```bash
# Verificar archivo de base de datos
ls backend/.data/
# Recrear base de datos si es necesario
cd backend
node base-orm/sqlite-init.js
```

## 📈 Monitoreo y Desarrollo

### Testing Manual
1. Iniciar backend y frontend
2. Registrar usuario nuevo
3. Probar CRUD de cada entidad
4. Verificar relaciones

### Estructura de Commits
- feat: nueva funcionalidad
- fix: corrección de bugs
- docs: documentación
- refactor: refactoring de código
- test: agregar tests

## 📞 Contacto y Soporte

- **Desarrollador**: Elias Karim Raueh
- **Universidad**: UTN Facultad Regional Córdoba
- **Materia**: Desarrollo de Software
- **Repositorio**: TPI-DesarrolloDeSoftware

## 🎓 Universidad Tecnológica Nacional - Facultad Regional Córdoba
Desarrollo de Software - TPI 2025

---

# 🎮 Video Game Management System
🇺🇸 English | 🇪🇸 Español
