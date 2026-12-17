# domiciloRepartidor
Sitio estatico (sin build) + Supabase. Varios restaurantes en una sola plataforma.
- `/r/<nombre-del-negocio>` carta del cliente (sin registro). `/` lista los restaurantes activos.
- `/panel/` login unico: administrador de plataforma, restaurantes (dueños) y repartidores.
- Restaurante nuevo: "Registrarme" en /panel/ -> queda Pendiente -> el administrador lo activa en la pestaña Plataforma.
- `vercel.json` reescribe /r/<slug> hacia index.html. Claves publicas en `config.js`.
# domiciloRepartidor
