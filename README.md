# Portal de Inventarios · Nexocorp · Santa Cruz (Supabase + GitHub + Vercel)

Proyecto nuevo e independiente: 192 bodegas de Santa Cruz (las del Excel BODEGAS), sin ninguna bodega del proyecto anterior.

1. **Supabase** (proyecto nuevo): SQL Editor → pega y ejecuta `supabase/schema.sql` y luego `supabase/usuarios.sql`.
   Authentication → Sign In / Providers → Email: desactiva *Allow new users to sign up*.
2. **config.js**: pon tu Project URL y la anon public key del Supabase nuevo.
3. **GitHub**: sube la carpeta a un repo nuevo. **Vercel**: Import Project (sin variables, sin build).

Ingreso: admin / 123456 · bodegas: usuario = código y clave = código (ej. B1MY / B1MY, B101 / B101).
Cambia las claves desde Admin → Claves.

Nueva solicitud → "Bodegas para esta solicitud": Todas, Ninguna, o por tipo (FARMACORP, AMARKET, DR.OSVALDO, CD PROXI, etc.) y también bodega por bodega.
El tipo de cada bodega sale de la columna TIPO DE TIENDA del Excel y se puede editar en Admin → Bodegas.

Eliminar una solicitud (botón en su detalle) borra en cascada todo lo asociado.
Para que el disco baje: `vacuum full public.counts; vacuum full public.articles;`
