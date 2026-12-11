# VóleyStats Pro

Aplicación web para gestionar resultados, estadísticas, entrenamientos y asistencias de un equipo de voleibol. Funciona como una aplicación local-first: guarda los datos en el navegador, permite crear copias de seguridad JSON y puede instalarse como PWA para trabajar sin conexión.

## Funciones principales

- Resumen de temporada con indicadores y gráficos.
- Partido en vivo con marcador, auto-marcador, estadísticas por jugador y deshacer acciones.
- Reglas de voleibol para sets al mejor de 3 y 5, incluyendo el set decisivo a 15 puntos.
- Rotación de cancha automática por side-out y corrección manual en sentido contrario.
- Alineación en las seis zonas con validación de jugadores duplicados y del líbero.
- Historial de partidos y box score.
- Entrenamientos con evaluación de técnica, físico, táctica y actitud.
- Control de asistencia.
- Plantilla con estadísticas acumuladas y eficiencia de ataque.
- Reportes PDF descargables con alcance general, por partido, fecha o entrenamiento.
- Exportación e importación de copias de seguridad en JSON.
- Instalación como PWA y funcionamiento offline.

## Requisitos

- Node.js 20.19+ o 22.12+ (probado también con Node.js 24).
- npm 10 o superior.

No se requiere una clave de Gemini ni ninguna otra variable de entorno para usar la aplicación actual.

## Instalación

```powershell
cd "C:\ruta\al\proyecto\voleystats-pro"
npm install
```

## Desarrollo

```powershell
npm run dev
```

La aplicación queda disponible normalmente en:

```text
http://localhost:3000
```

Si el puerto está ocupado, Vite mostrará el puerto alternativo en la terminal.

## Comandos de calidad

```powershell
# TypeScript en modo estricto
npm run typecheck

# TypeScript + ESLint
npm run lint

# Corregir problemas automáticos de ESLint
npm run lint:fix

# Pruebas unitarias
npm run test

# Pruebas en modo interactivo
npm run test:watch

# Validación completa
npm run check
```

## Compilación de producción

```powershell
npm run build
npm run preview
```

La salida se genera en `dist/`. `npm run preview` sirve la compilación normalmente en `http://localhost:4173`.

Para limpiar la compilación en Windows, macOS o Linux:

```powershell
npm run clean
```

## Datos y copias de seguridad

La información se guarda en `localStorage` con la clave `voleystats_pro_data_v1`. El formato interno incluye un número de versión y valida/migra los datos al cargarlos.

- Los datos no se envían a ningún servidor.
- Limpiar los datos de navegación elimina la información local.
- En **Plantilla → Copia de seguridad local** puedes exportar e importar un archivo JSON.
- La importación reemplaza todos los datos actuales, por lo que conviene exportar una copia antes.

Para colaboración multidispositivo o control de acceso se necesitaría un backend, una base de datos y autenticación; la versión actual está diseñada deliberadamente como local-first.

## Estructura

```text
src/
├── components/       Componentes de las diferentes secciones
├── data/             Datos de demostración iniciales
├── lib/              Reglas de voleibol, estadísticas, PDF y persistencia
├── App.tsx           Estado global y composición principal
├── index.css         Tailwind CSS y estilos globales
└── types.ts          Tipos de dominio
```

## Despliegue

`dist/` es una aplicación estática y puede publicarse en Netlify, Vercel, Cloud Storage, Firebase Hosting, GitHub Pages con el ajuste de SPA correspondiente o cualquier servidor estático.

La PWA utiliza un service worker propio (`public/sw.js`) que precarga el shell y almacena en caché los recursos visitados.
