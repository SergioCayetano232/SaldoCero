# SaldoCero

[![Comprobaciones](https://github.com/SergioCayetano232/SaldoCero/actions/workflows/comprobaciones.yml/badge.svg)](https://github.com/SergioCayetano232/SaldoCero/actions/workflows/comprobaciones.yml)

Vuelves de un finde fuera y empieza el lío: que si yo pagué la cena, que si tú
pusiste la gasolina, que si el hotel lo adelantó aquel. SaldoCero lleva esa
cuenta por ti.

Creas el viaje, pasas el código a los demás y cada uno va apuntando gastos desde
su móvil. La app te dice cuánto ha puesto cada uno, a quién le toca pagar la
próxima y, al volver, quién le tiene que dar dinero a quién.

Pruébala aquí: https://saldo-cero-eight.vercel.app/

<img src="docs/captura.png" alt="Quién paga a quién en un viaje de ejemplo" width="420">

## Qué hace

- Creas un viaje y te da un código; con ese código entran los demás, sin
  cuentas ni contraseñas. O los invitas con un enlace o un QR.
- Todos apuntáis gastos a la vez, cada uno desde su móvil.
- Al final te dice quién paga a quién para quedar todos a cero.
- Puedes pagar en otra moneda y te lo convierte a la del viaje
  ([cómo](docs/monedas.md)).
- Le haces una foto al ticket, se queda con el gasto y te lee el total.
- O lo dictas: "cena 45 euros, pagó Ana", y se rellena solo.
- Se instala en el móvil como una app más.

Hace bastante más: la [lista completa](docs/funciones.md) y los
[atajos de teclado](docs/atajos.md).

## Con qué está hecha

React 19 y Vite, con JavaScript y CSS sin librerías de estilos. Aparte, `qrcode`
para el QR y `tesseract.js` para leer el ticket en el propio móvil. Los viajes
se guardan en Supabase (PostgreSQL), y es una PWA para poder instalarla.

No hay usuarios ni contraseñas: la llave es el código del viaje, y es la propia
base de datos la que solo te deja tocar el viaje de ese código
([cómo](docs/seguridad.md)).

## Ejecutarla en tu ordenador

Necesitas una cuenta de Supabase, que es gratis.

```bash
git clone https://github.com/SergioCayetano232/SaldoCero.git
cd SaldoCero
npm install
cp .env.example .env
```

En `.env` pones la URL y la clave pública de tu proyecto, que están en Supabase
en Project Settings > API Keys (la que empieza por `sb_publishable_`, nunca la
secreta). Después pegas todo `supabase/esquema.sql` en el SQL Editor y le das a
Run: eso te crea las tablas y los permisos.

```bash
npm run dev
```

Y abres la dirección que salga, normalmente http://localhost:5173. Si ya tenías
la base de datos de antes, o quieres que Supabase no te pause el proyecto, mira
[docs/instalacion.md](docs/instalacion.md).

## Las pruebas

Las cuentas son lo que más duele si se rompe, así que hay más de 1.800 tests
con Vitest. Se pasan con `npm test`.

## Licencia

MIT. Úsalo, cámbialo y compártelo sin problema.
