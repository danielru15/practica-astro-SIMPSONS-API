# Simpsons API con Astro

Aplicación creada con Astro para listar personajes de *Los Simpsons* consumiendo la API pública [thesimpsonsapi.com](https://thesimpsonsapi.com/api/characters). Cada tarjeta muestra la imagen, ocupación, edad, género e incluye un botón para generar frases aleatorias del personaje seleccionado.

## Requisitos

- Node.js 18+
- pnpm (recomendado) o npm

## Puesta en marcha

```sh
pnpm install
pnpm dev
```

La aplicación queda disponible en `http://localhost:4321`.

## Scripts disponibles

| Script         | Descripción                                 |
| -------------- | ------------------------------------------- |
| `pnpm dev`     | Inicia el servidor de desarrollo.           |
| `pnpm build`   | Genera la versión de producción en `dist/`. |
| `pnpm preview` | Sirve la compilación ya generada.           |

## Estructura actual

```text
/
├── public/
├── src/
│   ├── components/
│   │   ├── CharacterCard.astro
│   │   ├── GenerarFrase.astro
│   │   └── GeneroEdad.astro
│   ├── layout/
│   │   └── Layout.astro
│   ├── pages/
│   │   └── index.astro
│   └── styles/
│       └── global.css
├── package.json
└── tsconfig.json
```

- `index.astro`: página principal que obtiene la lista de personajes desde la API.
- `CharacterCard.astro`: tarjeta con imagen, ocupación y datos adicionales.
- `GenerarFrase.astro`: botón que muestra una frase aleatoria al hacer clic.
- `GeneroEdad.astro`: despliega iconos y etiquetas para edad y género.
- `Layout.astro`: layout base que inyecta estilos globales y metadatos.

## Estilos y utilidades

El proyecto utiliza Tailwind CSS mediante la integración oficial para Astro (`@tailwindcss/vite`). Los estilos globales se importan desde `src/styles/global.css`.

## Datos y API

- Endpoint consumido: `https://thesimpsonsapi.com/api/characters`
- Campos utilizados: `id`, `name`, `portrait_path`, `occupation`, `phrases`, `age`, `gender`
- Las frases se muestran de forma aleatoria al presionar el botón de cada tarjeta.

## Próximos pasos sugeridos

- Añadir manejo de estados de carga y error en la llamada a la API.
- Incorporar paginación o filtros por ocupación/género.
- Implementar pruebas para componentes clave.
