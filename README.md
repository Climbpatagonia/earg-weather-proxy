# earg-weather-proxy
EARG Datos Clima

## Requisitos

- Node.js 18 o superior
- npm

## Ejecución local

```bash
npm ci
npm start
```

La aplicación escucha en `PORT` (por defecto `3000`).

## Endpoints

- `/` - Vista web del clima
- `/weather-view` - Datos JSON para Garmin
- `/weather` - Redirección a `/weather-view`
- `/healthz` - Estado del servicio
