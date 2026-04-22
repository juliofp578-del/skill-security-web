# SkillSecurity — Guía de Seguridad Web con Claude Code

Tres capas de seguridad que toda aplicación web debería tener configuradas desde el inicio: **RLS (Row-Level Security)**, **CORS** y **Security Headers**. Esta guía incluye prompts listos para usar con Claude Code y ejemplos de implementación.

---

## 1. Row-Level Security (RLS) con Supabase

RLS es el sistema que garantiza que cada usuario solo pueda acceder a sus propios datos dentro de la base de datos. Sin RLS, cualquier usuario autenticado podría leer o modificar datos de otros usuarios.

### Prompt para Claude Code

```
Necesito que configures Row-Level Security (RLS) para que:
1. Cada usuario solo pueda VER sus propios posts
2. Cada usuario solo pueda CREAR posts con su propio user_id
3. Cada usuario solo pueda EDITAR sus propios posts
4. Cada usuario solo pueda BORRAR sus propios posts
5. Los comentarios se puedan ver todos, pero solo editar/borrar los propios

Por favor:
- Activa RLS en todas las tablas
- Crea políticas separadas para SELECT, INSERT, UPDATE y DELETE
- Usa auth.uid() para identificar al usuario autenticado
- No uses user_metadata en las políticas
- Agrega índices en user_id
- Muéstrame cómo probarlo desde el SDK de JavaScript de Supabase
- Dame el SQL completo para pegarlo en el SQL Editor
```

### SQL completo — pegar en el SQL Editor de Supabase

```sql
-- ============================================================
-- ACTIVAR RLS EN LAS TABLAS
-- ============================================================
ALTER TABLE posts    ENABLE ROW LEVEL SECURITY;
ALTER TABLE comments ENABLE ROW LEVEL SECURITY;

-- ============================================================
-- ÍNDICES EN user_id (mejora rendimiento de las políticas)
-- ============================================================
CREATE INDEX IF NOT EXISTS idx_posts_user_id    ON posts    (user_id);
CREATE INDEX IF NOT EXISTS idx_comments_user_id ON comments (user_id);

-- ============================================================
-- POLÍTICAS PARA LA TABLA posts
-- ============================================================

-- SELECT: cada usuario solo ve sus propios posts
CREATE POLICY "posts_select_own"
  ON posts FOR SELECT
  USING (auth.uid() = user_id);

-- INSERT: solo puede crear posts con su propio user_id
CREATE POLICY "posts_insert_own"
  ON posts FOR INSERT
  WITH CHECK (auth.uid() = user_id);

-- UPDATE: solo puede editar sus propios posts
CREATE POLICY "posts_update_own"
  ON posts FOR UPDATE
  USING (auth.uid() = user_id)
  WITH CHECK (auth.uid() = user_id);

-- DELETE: solo puede borrar sus propios posts
CREATE POLICY "posts_delete_own"
  ON posts FOR DELETE
  USING (auth.uid() = user_id);

-- ============================================================
-- POLÍTICAS PARA LA TABLA comments
-- ============================================================

-- SELECT: todos pueden ver todos los comentarios
CREATE POLICY "comments_select_all"
  ON comments FOR SELECT
  USING (true);

-- INSERT: solo puede crear comentarios con su propio user_id
CREATE POLICY "comments_insert_own"
  ON comments FOR INSERT
  WITH CHECK (auth.uid() = user_id);

-- UPDATE: solo puede editar sus propios comentarios
CREATE POLICY "comments_update_own"
  ON comments FOR UPDATE
  USING (auth.uid() = user_id)
  WITH CHECK (auth.uid() = user_id);

-- DELETE: solo puede borrar sus propios comentarios
CREATE POLICY "comments_delete_own"
  ON comments FOR DELETE
  USING (auth.uid() = user_id);
```

### Cómo probarlo desde el SDK de JavaScript de Supabase

```javascript
import { createClient } from '@supabase/supabase-js'

const supabase = createClient(SUPABASE_URL, SUPABASE_ANON_KEY)

// 1. Autenticar al usuario
const { data: { user } } = await supabase.auth.signInWithPassword({
  email: 'usuario@ejemplo.com',
  password: 'contraseña'
})

// 2. Intentar leer posts — solo devuelve los propios
const { data: posts, error } = await supabase
  .from('posts')
  .select('*')

// 3. Insertar un post (user_id se valida automáticamente con auth.uid())
const { error: insertError } = await supabase
  .from('posts')
  .insert({ title: 'Mi post', content: 'Contenido', user_id: user.id })

// 4. Intentar editar un post de otro usuario → debe devolver error o 0 filas
const { error: updateError } = await supabase
  .from('posts')
  .update({ title: 'Intento de hackeo' })
  .eq('id', 'id-de-post-ajeno')
```

**Reglas a recordar:**
- Usa siempre `auth.uid()`, nunca `user_metadata`.
- `USING` controla qué filas son visibles/modificables.
- `WITH CHECK` controla qué valores se pueden escribir.
- Sin política activa, RLS bloquea todo por defecto.

---

## 2. CORS — Control de acceso entre dominios

CORS (Cross-Origin Resource Sharing) es el filtro que decide qué dominios pueden hacer peticiones a tu API desde el navegador. Dejarlo abierto con `*` es uno de los errores más comunes y peligrosos.

### Prompt para Claude Code

```
Estoy construyendo una aplicación web. Mi frontend está en https://miapp.com
y mi backend/API está en https://api.miapp.com.

Necesito que configures CORS correctamente para que:
1. Solo acepte requests que vengan de mi dominio exacto
2. Permita los métodos GET, POST, PUT y DELETE
3. Permita los headers estándar más Authorization y Content-Type
4. Soporte cookies y tokens de autenticación
5. Maneje correctamente los preflight requests (OPTIONS)

Reglas importantes:
- No uses wildcards (*)
- No copies automáticamente el Origin del request al response
- Solo permite HTTPS
- Si usas credentials, el origin tiene que ser exacto

También necesito que:
- Me expliques qué es un preflight request
- Me muestres cómo verificar que CORS está bien configurado en DevTools
- Me des un ejemplo de qué pasa si alguien intenta acceder desde un dominio no autorizado

Mi stack es: [pon aquí tu stack]
```

### Ejemplo de implementación (Node.js / Express)

```javascript
const cors = require('cors')

const ALLOWED_ORIGINS = ['https://miapp.com']

const corsOptions = {
  origin: (origin, callback) => {
    // Bloquear requests sin origin (herramientas de servidor) o de dominios no permitidos
    if (!origin || !ALLOWED_ORIGINS.includes(origin)) {
      return callback(new Error('Bloqueado por CORS'))
    }
    callback(null, true)
  },
  methods: ['GET', 'POST', 'PUT', 'DELETE'],
  allowedHeaders: ['Content-Type', 'Authorization'],
  credentials: true,           // Permite cookies y tokens
  optionsSuccessStatus: 200    // Para compatibilidad con navegadores antiguos
}

app.use(cors(corsOptions))

// Manejar preflight explícitamente
app.options('*', cors(corsOptions))
```

### ¿Qué es un preflight request?

Antes de enviar una petición "no simple" (con métodos como PUT/DELETE o headers como Authorization), el navegador envía automáticamente una petición `OPTIONS` para preguntar al servidor si el request real está permitido. Si el servidor no responde correctamente a ese preflight, el navegador bloquea la petición sin ni siquiera enviarla.

### Verificar en DevTools

1. Abre DevTools → pestaña **Network**.
2. Busca peticiones de tipo `OPTIONS` — son los preflights.
3. Revisa los headers de respuesta: deben aparecer `Access-Control-Allow-Origin`, `Access-Control-Allow-Methods` y `Access-Control-Allow-Headers`.
4. Si ves `CORS error` en consola y la petición aparece en rojo, el servidor no está respondiendo correctamente al preflight.

**Errores comunes a evitar:**
- `Access-Control-Allow-Origin: *` con `credentials: true` → los navegadores lo rechazan.
- Reflejar el `Origin` del request directamente sin validarlo → abre la puerta a cualquier dominio.
- Olvidar manejar las peticiones `OPTIONS` → los preflights fallan silenciosamente.

---

## 3. Security Headers

Los Security Headers son instrucciones que el servidor envía al navegador para que adopte comportamientos seguros por defecto: impedir clickjacking, reducir riesgos de XSS, forzar HTTPS y controlar qué recursos puede cargar la página.

### Prompt para Claude Code

```
Estoy construyendo una aplicación web con [pon aquí tu stack].
Mi dominio es https://miapp.com.

Necesito que agregues todos los Security Headers de producción:

1. X-Frame-Options: SAMEORIGIN
2. Content-Security-Policy (CSP):
   - default-src 'self'
   - script-src 'self'
   - img-src 'self' https:
   - style-src 'self' 'unsafe-inline'
   - connect-src 'self' https://api.miapp.com
   - font-src 'self'
   - object-src 'none'
3. X-Content-Type-Options: nosniff
4. Strict-Transport-Security: max-age=31536000; includeSubDomains
5. Referrer-Policy: strict-origin-when-cross-origin
6. Permissions-Policy: geolocation=(), microphone=(), camera=()

Por favor:
- Configura todo en el archivo correcto de mi framework
- Si uso Next.js, ponlo en next.config.js en la sección headers
- Muéstrame cómo verificar que los headers están funcionando
- Explícame qué hace cada header en una frase simple
- Si uso servicios externos como Google Analytics o Stripe, dime qué ajustar en el CSP
```

### Implementación en Next.js (`next.config.js`)

```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
  async headers() {
    return [
      {
        source: '/(.*)',
        headers: [
          {
            key: 'X-Frame-Options',
            value: 'SAMEORIGIN',
          },
          {
            key: 'Content-Security-Policy',
            value: [
              "default-src 'self'",
              "script-src 'self'",
              "img-src 'self' https:",
              "style-src 'self' 'unsafe-inline'",
              "connect-src 'self' https://api.miapp.com",
              "font-src 'self'",
              "object-src 'none'",
            ].join('; '),
          },
          {
            key: 'X-Content-Type-Options',
            value: 'nosniff',
          },
          {
            key: 'Strict-Transport-Security',
            value: 'max-age=31536000; includeSubDomains',
          },
          {
            key: 'Referrer-Policy',
            value: 'strict-origin-when-cross-origin',
          },
          {
            key: 'Permissions-Policy',
            value: 'geolocation=(), microphone=(), camera=()',
          },
        ],
      },
    ]
  },
}

module.exports = nextConfig
```

### Implementación en Express (Node.js)

```javascript
app.use((req, res, next) => {
  res.setHeader('X-Frame-Options', 'SAMEORIGIN')
  res.setHeader('Content-Security-Policy',
    "default-src 'self'; script-src 'self'; img-src 'self' https:; " +
    "style-src 'self' 'unsafe-inline'; connect-src 'self' https://api.miapp.com; " +
    "font-src 'self'; object-src 'none'"
  )
  res.setHeader('X-Content-Type-Options', 'nosniff')
  res.setHeader('Strict-Transport-Security', 'max-age=31536000; includeSubDomains')
  res.setHeader('Referrer-Policy', 'strict-origin-when-cross-origin')
  res.setHeader('Permissions-Policy', 'geolocation=(), microphone=(), camera=()')
  next()
})
```

### Qué hace cada header

| Header | Protección |
|---|---|
| `X-Frame-Options: SAMEORIGIN` | Impide que tu página sea cargada dentro de un `<iframe>` de otro dominio (previene clickjacking). |
| `Content-Security-Policy` | Define exactamente de dónde puede cargar recursos el navegador (scripts, imágenes, estilos). Reduce drásticamente el riesgo de XSS. |
| `X-Content-Type-Options: nosniff` | Impide que el navegador "adivine" el tipo de archivo y ejecute algo que no debería (MIME sniffing). |
| `Strict-Transport-Security` | Fuerza HTTPS durante un año. El navegador no intentará conectarse por HTTP. |
| `Referrer-Policy` | Controla qué información de la URL actual se envía al navegar a otro sitio. |
| `Permissions-Policy` | Desactiva APIs del navegador que no necesitas: geolocalización, micrófono, cámara. |

### Ajustes del CSP si usas servicios externos

```
# Google Analytics
script-src 'self' https://www.googletagmanager.com https://www.google-analytics.com
connect-src 'self' https://www.google-analytics.com

# Stripe
script-src 'self' https://js.stripe.com
frame-src https://js.stripe.com
connect-src 'self' https://api.stripe.com

# Google Fonts
style-src 'self' 'unsafe-inline' https://fonts.googleapis.com
font-src 'self' https://fonts.gstatic.com
```

### Cómo verificar que los headers funcionan

1. **DevTools**: Abre cualquier petición en la pestaña Network → Headers → Response Headers. Comprueba que aparecen todos los headers configurados.
2. **Herramientas externas**: Usa [securityheaders.com](https://securityheaders.com) para obtener una puntuación y ver qué falta.
3. **curl desde terminal**:
   ```bash
   curl -I https://miapp.com
   ```

---

## Resumen ejecutivo

| Capa | Qué protege | Error más común |
|---|---|---|
| **RLS** | Que cada usuario solo acceda a sus datos | No activarlo o usar `user_metadata` en las políticas |
| **CORS** | Qué dominios pueden hablar con tu API | Usar `*` o reflejar el Origin sin validar |
| **Security Headers** | Comportamiento del navegador ante ataques | No configurarlos en producción o dejar el CSP vacío |

Estas tres capas son complementarias. RLS protege la base de datos, CORS protege la API y los Security Headers protegen el navegador. Una aplicación sin las tres va desnuda a producción.
