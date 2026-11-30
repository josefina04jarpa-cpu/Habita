# Habita en internet (Vercel + Supabase)

Esta carpeta es Habita lista para publicar. **Supabase** guarda las reseñas, las fotos, los reportes y los comentarios. **Vercel** muestra la página con un link normal.

Los estudiantes no crean cuenta: Supabase les da una sesión anónima en su navegador. Con ella pueden publicar, editar y borrar **sus** reseñas (desde el mismo dispositivo). Solo tú entras con tu correo, para moderar.

Tiempo estimado: 20–30 minutos. Todo es gratis en los planes básicos.

---

## 1. Crear la base de datos (Supabase)

1. Entra a **supabase.com** → *Start your project* → crea una cuenta (puedes usar GitHub).
2. *New project* → nombre `habita` → elige una contraseña (guárdala) → región **West EU (Paris)** o la más cercana a Barcelona → *Create*.
3. Espera 1–2 minutos a que termine de crearse.
4. Menú izquierdo → **SQL Editor** → *New query* → abre `supabase/schema.sql` de esta carpeta, copia **todo** el texto, pégalo y pulsa **Run**. Debe decir *Success*.
5. Menú izquierdo → **Authentication** → *Sign In / Providers* → activa **Allow anonymous sign-ins** → *Save*.

## 2. Conectar la página con la base

1. En Supabase: **Project Settings** → **API** (o *Data API*).
2. Copia **Project URL** y la clave **anon public**.
3. Abre `config.js` de esta carpeta y reemplaza los dos textos:

```js
window.HABITA_SUPABASE = {
  url: "https://xxxxxxxx.supabase.co",
  anonKey: "eyJhbGciOi..."
};
```

La clave *anon* está hecha para ir en la página: es segura porque los permisos los controla la base de datos. **Nunca** pegues la clave *service_role*.

## 3. Subir a GitHub

1. Entra a **github.com** → *New repository* → nombre `habita` → **Private** o Public → *Create repository*.
2. En la página del repositorio vacío: *uploading an existing file* → arrastra **todo el contenido** de esta carpeta (index.html, config.js, img, supabase, thumb.png, LEEME.md) → *Commit changes*.

## 4. Publicar en Vercel

1. Entra a **vercel.com** → inicia sesión con GitHub.
2. *Add New…* → *Project* → elige el repositorio `habita` → *Import*.
3. *Framework Preset*: **Other**. No cambies nada más → **Deploy**.
4. En un minuto tendrás un link tipo `habita-xxxx.vercel.app`. Ese es el link para compartir.

Cada vez que cambies un archivo en GitHub, Vercel publica la nueva versión solo.

## 5. Avisarle a Supabase cuál es tu link

En Supabase → **Authentication** → **URL Configuration**:
1. *Site URL*: pega tu link de Vercel (ej. `https://habita-xxxx.vercel.app`) → *Save*.
2. *Redirect URLs* → *Add URL* → pega el mismo link → *Save*.

Sin esto, el enlace de tu correo de administradora te mandaría a una página que no existe.

## 6. Volverte administradora

1. Abre tu link → **Cómo funciona** → sección **Administración** → escribe tu correo → *Enviar enlace*.
2. Abre el correo de Supabase («Your sign-in link») **en el mismo navegador** y pulsa *Sign in*. Vuelves a Habita con la sesión iniciada.
3. En Supabase → **SQL Editor** → ejecuta (con tu correo):

```sql
insert into public.admins (user_id)
select id from auth.users where email = 'tu@correo.com'
on conflict do nothing;
```

4. Recarga la página. Ahora ves los reportes, los comentarios del piloto y el botón para eliminar reseñas.

---

## Bueno saber

- **Correos:** el envío de correos incluido en Supabase solo llega a las personas del equipo del proyecto (tú) y tiene un límite bajo por hora. Para la administradora alcanza. Si algún día otras personas necesitan entrar con correo, hay que conectar un servicio como Resend en *Authentication → Emails → SMTP*.
- **Pausa por inactividad:** en el plan gratis, Supabase pausa el proyecto si pasa una semana sin uso. Se reactiva con un clic desde el panel; los datos no se pierden.
- **Editar una reseña** solo se puede desde el mismo navegador donde se publicó (la sesión anónima vive ahí). Si alguien borra los datos del navegador, su reseña sigue publicada, pero ya no puede editarla; tú sí puedes eliminarla.
- **Fotos:** se guardan en Supabase → *Storage* → `fotos`, máximo 5 MB cada una (la página ya las reduce antes de subirlas).
- **Ver los datos:** Supabase → *Table Editor* → tablas `resenas`, `alojamientos_usuario`, `reportes`, `comentarios`.
- Si `config.js` queda sin completar, la página igual funciona, pero guarda todo solo en el navegador de cada persona y lo avisa.
