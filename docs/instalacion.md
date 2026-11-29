# Instalación: lo que no cabe en el README

Los pasos básicos para ejecutarla están en el [README](../README.md#ejecutarla-en-tu-ordenador).
Esto es lo de después.

## Si ya tenías la base de datos montada

Si ya tenías la base de datos montada de antes, al final de `esquema.sql` están
apuntados los cambios que han ido llegando después, para que los apliques sueltos
sin rehacerlo todo.

## Que Supabase no pause el proyecto

El plan gratis de Supabase pausa el proyecto si pasa una semana sin uso. Para
evitarlo hay un workflow que lo toca cada día: en GitHub, en Settings > Secrets >
Actions, añade `SUPABASE_URL` y `SUPABASE_ANON_KEY` con los mismos valores del
`.env`.
