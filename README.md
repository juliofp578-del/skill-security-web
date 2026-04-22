# SkillSecurity — Seguridad Web con Claude Code

Una skill de prompts listos para usar con Claude Code que cubre las tres capas de seguridad web esenciales: **RLS** (para que cada usuario solo acceda a sus datos en Supabase), **CORS** (para controlar qué dominios pueden hablar con tu API) y **Security Headers** (para proteger el navegador contra XSS, clickjacking y otros ataques). Incluye SQL completo, ejemplos de código para Next.js y Express, y guías de verificación.

---

## Contenido

| Capa | Qué protege |
|---|---|
| Row-Level Security (RLS) | Que cada usuario solo acceda a sus propios datos en la base de datos |
| CORS | Qué dominios pueden hacer peticiones a tu API desde el navegador |
| Security Headers | Comportamiento del navegador ante XSS, clickjacking y otros ataques |

---

## Cómo usarlo

Abre [SkillSecurity.md](./SkillSecurity.md), copia el prompt de la sección que necesites y pégalo en Claude Code. Cada sección incluye:

- Prompt listo para usar
- Código de implementación completo
- Guía para verificar que funciona

---

## Requisitos

- [Claude Code](https://claude.ai/code) para usar los prompts
- Supabase (sección RLS)
- Node.js con Express o Next.js (secciones CORS y Security Headers)
