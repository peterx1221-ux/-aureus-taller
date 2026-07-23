# Aureus · Taller + Cotizador

Dos apps conectadas a la misma base de datos Supabase.

---

## SQL a ejecutar en Supabase (copiar todo y ejecutar de una vez)

```sql
create table pegas (
  id bigserial primary key,
  created_at timestamptz default now(),
  tipo text, cliente text, instrumento text,
  fecha_recibido date, fecha_entrega date,
  horas numeric, mo numeric, partes_inc numeric,
  partes_ref numeric, total numeric, vh numeric,
  activos jsonb, notas text, piezas jsonb, seccion_notas jsonb
);

create table cotizaciones (
  id bigserial primary key,
  created_at timestamptz default now(),
  tipo text, modo text, servicios jsonb,
  min_total numeric, max_total numeric,
  estado text default 'pendiente'
);

create table configuracion (
  clave text primary key,
  valor jsonb,
  updated_at timestamptz default now()
);

alter table pegas enable row level security;
alter table cotizaciones enable row level security;
alter table configuracion enable row level security;

create policy "allow all" on pegas for all using (true) with check (true);
create policy "allow all" on cotizaciones for all using (true) with check (true);
create policy "allow all" on configuracion for all using (true) with check (true);
```

---

## Deploy

### 1. Supabase
1. supabase.com → New Project
2. SQL Editor → pegar y ejecutar el SQL de arriba
3. Settings → API → copiar Project URL y anon key
4. Reemplazar en ambos index.html (ya vienen con las credenciales correctas si las configuraste antes)

### 2. GitHub + Vercel (repetir para cada carpeta)

**aureus-taller:**
1. GitHub → New repo → `aureus-taller`
2. Subir los 3 archivos de la carpeta
3. Vercel → New Project → importar repo → Deploy

**aureus-cotizador:**
1. GitHub → New repo → `aureus-cotizador`
2. Subir los 2 archivos de la carpeta
3. Vercel → New Project → importar repo → Deploy

### 3. Configurar desde el taller
Una vez desplegado, entra al taller → tab **Editor** → completa:
- WhatsApp (tu número real)
- Instagram (tu @)
- Textos del hero y CTA
- Colores si quieres cambiarlos
- Servicios del cotizador

Los cambios se guardan en Supabase y el cotizador los muestra al instante.

---

## Actualizar

Edita el archivo → sube a GitHub → Vercel deploya automático en segundos.
