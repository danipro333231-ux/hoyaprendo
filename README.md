# HoyAprendo — Slideshow Generator

## Estructura del proyecto

```
hoyaprendo-vercel/
├── api/
│   └── generate.js      ← Proxy serverless (oculta la API key)
├── public/
│   └── index.html       ← La app
├── vercel.json          ← Configuración de Vercel
└── README.md
```

## Cómo desplegar en Vercel (paso a paso)

### 1. Crea cuenta en Vercel
Ve a vercel.com y regístrate con GitHub, GitLab o email.

### 2. Sube el proyecto
**Opción A — Sin GitHub (más rápido):**
1. Instala Vercel CLI: `npm i -g vercel`
2. Entra en la carpeta del proyecto: `cd hoyaprendo-vercel`
3. Ejecuta: `vercel`
4. Sigue las instrucciones en pantalla

**Opción B — Con GitHub:**
1. Sube esta carpeta a un repositorio de GitHub
2. En vercel.com → "Add New Project" → importa el repo
3. Vercel detecta la configuración automáticamente

### 3. Añade la API key como variable de entorno
Una vez creado el proyecto en Vercel:
1. Ve a tu proyecto → **Settings** → **Environment Variables**
2. Nombre: `ANTHROPIC_API_KEY`
3. Valor: tu API key de console.anthropic.com
4. Haz clic en **Save**

### 4. Redespliega
Después de añadir la variable, ve a **Deployments** → clic en los tres puntos del último deploy → **Redeploy**.

¡Listo! Tu app estará en una URL tipo `hoyaprendo-xxx.vercel.app`

## Coste estimado
- Vercel: **gratis** (plan hobby)
- Anthropic API: ~0,002€ por generación
  - 100 generaciones/mes ≈ 0,20€
  - 1.000 generaciones/mes ≈ 2€
