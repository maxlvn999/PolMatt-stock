# PolMatt Stock

Aplicacion web Vite para manejar productos, categorias, stock, precios y cotizaciones imprimibles en PDF para PolMatt.

## Conectar Supabase

1. Crea un proyecto en Supabase y, desde **SQL Editor**, ejecuta `supabase/schema.sql`.
2. Copia `.env.example` con el nombre `.env` y completa la URL y la clave publica (**anon**) de tu proyecto.
3. Instala dependencias con `npm.cmd install` y ejecuta `npm.cmd run dev`.

La clave `anon` se puede usar en una aplicacion web: el control de acceso esta definido por las politicas de seguridad del script SQL. Para una aplicacion publica o con multiples usuarios, agrega autenticacion y restringe esas politicas antes de publicar.

Al seleccionar **Guardar PDF**, la cotizacion y sus productos se guardan en Supabase y se abre el cuadro de impresion del navegador. Elige **Guardar como PDF**.

Si ya habias ejecutado el esquema anterior, usa primero `supabase/migration_from_v1.sql` en vez de volver a crear las tablas.
