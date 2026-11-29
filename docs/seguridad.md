# Cómo se protegen los viajes

No hay usuarios ni contraseñas. La llave es el código del viaje: el navegador lo
manda en cada petición, en la cabecera `x-codigo-viaje`, y la base de datos solo
te deja tocar el viaje al que pertenece ese código.

No lo vigila la app, lo vigila la propia base de datos. Todas las tablas tienen
seguridad a nivel de fila (RLS) en Supabase, y cada regla compara el viaje de la
fila con el que sale del código que traes. Si el código no vale, no ves nada.
Está todo en [`supabase/esquema.sql`](../supabase/esquema.sql).

Un par de cosas más que salen de ahí:

- La lista de viajes no se puede consultar, así que nadie puede ir pescando
  códigos.
- Con el viaje cerrado, las reglas ya no dejan añadir, cambiar ni quitar gastos.
- Hay un código de solo mirar: con ese se ven las cuentas, pero no se tocan.

Los viajes por los que has pasado se guardan en tu propio navegador, no en el
servidor. Si entras desde otro móvil, ahí no están.
