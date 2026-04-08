# qa-automation-roadmap

Estructura inicial para automatización de pruebas E2E con **Playwright + TypeScript** aplicando **Page Object Model (POM)**.

## Estructura

```
.
├── pages/
│   ├── InventoryPage.ts
│   └── LoginPage.ts
├── tests/
│   └── login.spec.ts
├── playwright.config.ts
├── .env.example
├── package.json
└── tsconfig.json
```

## Configuración rápida

1. Instalar dependencias:

```bash
npm install
```

2. Instalar navegadores de Playwright:

```bash
npx playwright install
```

3. Crear archivo `.env` basado en el ejemplo:

```bash
cp .env.example .env
```

## Ejecutar pruebas

```bash
npm test
```

Opciones útiles:

- `npm run test:headed`
- `npm run test:ui`
- `npm run report`

## Buenas prácticas incluidas

- POM para separar lógica de página y escenarios.
- Configuración preparada para CI (`retries`, `forbidOnly`, `workers`).
- Reportes HTML y evidencias en fallo (screenshot/video/trace).
