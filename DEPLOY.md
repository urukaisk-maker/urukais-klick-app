# Despliegue público

La aplicación se despliega en dos servicios:

- **Render:** API NestJS + PostgreSQL.
- **Netlify:** frontend React/Vite.

## URLs previstas

- Frontend: `https://urukais-klick.netlify.app`
- API: `https://urukais-klick-app.onrender.com/api`
- Health check: `https://urukais-klick-app.onrender.com/api/health`

Si Netlify o Render asignan nombres diferentes, actualiza:

- `FRONTEND_URL` en `render.yaml`.
- `VITE_API_URL` en `netlify.toml`.

## Render

1. Crear una cuenta en Render y conectar GitHub.
2. Seleccionar **New → Blueprint**.
3. Elegir el repositorio `urukaisk-maker/urukais-klick-app`.
4. Render detectará `render.yaml` y creará el servicio web y la base de datos.
5. Aplicar el blueprint y esperar a que el health check `/api/health` pase.

## Netlify

1. Crear una cuenta en Netlify y conectar GitHub.
2. Seleccionar **Add new site → Import an existing project**.
3. Elegir el repositorio `urukaisk-maker/urukais-klick-app`.
4. Netlify usará automáticamente `netlify.toml`:
   - Base: `frontend`
   - Build: `npm run build`
   - Publicación: `dist`
   - `VITE_API_URL`: URL pública de la API en Render.
5. Desplegar el sitio.

## Datos iniciales

Después del primer despliegue, ejecuta el seed una sola vez desde la shell de Render o desde una terminal autenticada:

```bash
npx prisma db seed
```

La cuenta demo es:

- Email: `demo@urukais.kl`
- Contraseña: `demo1234`

## Comprobaciones

```bash
curl https://urukais-klick-app.onrender.com/api/health
```

La respuesta debe ser similar a:

```json
{"status":"ok","timestamp":"2026-12-07T00:00:00.000Z"}
```
