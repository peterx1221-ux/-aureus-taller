# Aureus · Taller

App de gestión de pegas para luthería. Funciona en cualquier dispositivo desde una URL.

---

## Setup en 3 pasos

### 1. Supabase (base de datos)

1. Ve a [supabase.com](https://supabase.com) → crear cuenta → New Project
2. Pon el nombre que quieras, elige una región (cualquiera)
3. Una vez creado, ve a **SQL Editor** y ejecuta esto:

```sql
create table pegas (
  id bigserial primary key,
  created_at timestamptz default now(),
  tipo text,
  cliente text,
  instrumento text,
  fecha_recibido date,
  fecha_entrega date,
  horas numeric,
  mo numeric,
  partes_inc numeric,
  partes_ref numeric,
  total numeric,
  vh numeric,
  activos jsonb,
  notas text,
  piezas jsonb,
  seccion_notas jsonb
);

-- Acceso público de lectura/escritura (solo tú usas esto)
alter table pegas enable row level security;
create policy "allow all" on pegas for all using (true) with check (true);
```

4. Ve a **Project Settings → API** y copia:
   - `Project URL`
   - `anon public` key

5. Abre `index.html` y reemplaza al principio del script:
```js
const SUPABASE_URL = 'https://xxxx.supabase.co'   // ← tu URL
const SUPABASE_KEY = 'eyJhbGc...'                   // ← tu anon key
```

---

### 2. GitHub

1. Ve a [github.com](https://github.com) → crear cuenta → New repository
2. Nombre: `aureus-taller` (o el que quieras)
3. Sube los archivos de esta carpeta (arrastra y suelta en la web de GitHub)

---

### 3. Vercel

1. Ve a [vercel.com](https://vercel.com) → crear cuenta con tu GitHub
2. New Project → importa el repo `aureus-taller`
3. Deploy → listo

Tu app queda en una URL tipo `aureus-taller.vercel.app`

---

## Actualizar la app

1. Edita `index.html` en tu PC
2. Sube el archivo actualizado a GitHub (reemplaza el anterior)
3. Vercel lo detecta y despliega automáticamente en segundos

El celu y el PC siempre cargan la última versión sin hacer nada.

---

## Estructura

```
aureus-taller/
  index.html     ← toda la app
  vercel.json    ← config de deploy
  README.md      ← este archivo
```
