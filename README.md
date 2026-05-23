# EconoTruth AR — Dashboard Económico Argentina

Panel económico interactivo con análisis IA (fact-check y simulación de discurso político).

## Setup

### 1. Instalar dependencias
```bash
npm install
```

### 2. Agregar la API key de Anthropic
```bash
cp .env.example .env
```
Editá `.env` y reemplazá `tu_key_aqui` con tu API key real:
```
ANTHROPIC_API_KEY=sk-ant-...
```

### 3. Correr el servidor
```bash
npm start
```

### 4. Abrir en el browser
```
http://localhost:3000
```

## Comandos

| Comando | Descripción |
|---------|-------------|
| `npm start` | Inicia el servidor en producción |
| `npm run dev` | Inicia con hot-reload (Node 18+) |

## Estructura

```
.
├── server.js          # Servidor Express + proxy a la API de Anthropic
├── public/
│   └── index.html     # Frontend completo (dashboard + chat IA)
├── .env               # Tu API key (no commitear)
├── .env.example       # Plantilla
└── package.json
```

## Requisitos

- Node.js 18 o superior
- API key de Anthropic ([console.anthropic.com](https://console.anthropic.com))
