# Steam Library - Mini App

Una aplicación web que simula una librería de Steam con sistema de usuarios, tienda de juegos y favoritos.

## Características

- 🔐 **Sistema de Autenticación** con Supabase
  - Login/Register con email y password
  - Modo Guest para probar sin registro
  - Persistencia de sesión
  - Modo demo sin configurar Supabase

- 🎮 **8 Juegos Indie Clásicos**:
  - **ULTRAKILL** - Fast-paced retro FPS ($24.99)
  - **Undertale** - RPG donde no necesitas matar ($9.99)
  - **Hollow Knight** - Metroidvania souls-like ($14.99)
  - **Alice: Madness Returns** - Dark fantasy action ($19.99)
  - **Sifu** - Kung-fu action con mecánica de envejecimiento ($39.99)
  - **Hotline Miami** - Top-down violence con estética 80s ($9.99)
  - **Cuphead** - Run-and-gun con arte de los años 30 ($19.99)
  - **The Binding of Isaac** - Roguelike shooter ($14.99)

- 👤 **Sistema de Usuarios**:
  - Perfiles personalizados con avatares
  - Historial de compras
  - Sistema de favoritos
  - Tracking de horas jugadas
- ⭐ **Sistema de favoritos** - Marca juegos como favoritos
- 🛒 **Sistema de compra** - Compra juegos para añadirlos a tu librería
- 📊 **Estadísticas de usuario** - Visualiza tus horas jugadas y juegos
- 🎨 **Diseño neumórfico** - Inspirado en el archivo de diseño proporcionado

## Tecnologías

- **Frontend**: React 18 + Vite
- **Routing**: React Router DOM
- **Estilos**: Tailwind CSS con efectos neumórficos
- **Backend**: Node.js + Express
- **Base de datos**: Mock data (JSON)

## Instalación

1. Instalar dependencias:
```bash
npm install
```

2. Configurar Supabase (opcional):
```bash
# Copiar archivo de ejemplo
cp .env.example .env

# Editar .env con tus credenciales de Supabase
# Si no configuras Supabase, la app funcionará en modo demo
```

Ver [SUPABASE_SETUP.md](./SUPABASE_SETUP.md) para guía completa de configuración.

3. Iniciar el servidor y la aplicación:
```bash
npm start
```

Esto iniciará:
- Servidor backend en `http://localhost:3001`
- Aplicación React en `http://localhost:5173`

## Scripts disponibles

- `npm run dev` - Inicia solo el frontend
- `npm run server` - Inicia solo el backend
- `npm start` - Inicia ambos simultáneamente
- `npm run build` - Compila para producción

## Estructura del proyecto

```
steam-library/
├── server/
│   ├── index.js          # Servidor Express
│   └── data.js           # Base de datos mock
├── src/
│   ├── components/
│   │   ├── Header.jsx
│   │   ├── Sidebar.jsx
│   │   └── GameCard.jsx
│   ├── context/
│   │   └── AuthContext.jsx
│   ├── pages/
│   │   ├── Home.jsx
│   │   ├── Store.jsx
│   │   ├── Library.jsx
│   │   ├── Favorites.jsx
│   │   └── GameDetail.jsx
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
└── package.json
```

## Funcionalidades principales

### Autenticación

**Modo Demo (Sin Supabase configurado)**:
- Click en "Sign In"
- Usa cualquier email y password
- O click en "Continue as Guest"

**Con Supabase configurado**:
- Crea una cuenta nueva con email y password
- O inicia sesión con una cuenta existente
- Los datos se guardan en Supabase

### Navegación
- **Home**: Vista principal con juegos destacados
- **Store**: Todos los juegos disponibles para comprar
- **Library**: Juegos que posees
- **Favorites**: Juegos marcados como favoritos

### Interacciones
- **Login/Logout**: Usa el botón en el header (dropdown del avatar)
- Click en un juego para ver detalles completos
- Click en el corazón (♥) para agregar/quitar de favoritos
- Click en "Buy Now" para comprar un juego

## API Endpoints

- `GET /api/games` - Todos los juegos
- `GET /api/games/:id` - Detalles de un juego
- `GET /api/users/:id` - Información del usuario
- `POST /api/users/:userId/favorites/:gameId` - Toggle favorito
- `POST /api/users/:userId/purchase/:gameId` - Comprar juego
