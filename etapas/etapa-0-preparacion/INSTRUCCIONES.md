# Etapa 0 — Preparación

**Objetivo de la etapa:** confirmar que Git, VSCode y tu cuenta de GitHub están listos para trabajar, antes de tocar código.

**Tiempo estimado:** 12 minutos

---

## Paso 1 — Verifica que Git esté instalado

Abre una terminal dentro de VSCode: menú **Terminal → New Terminal** (o `Ctrl + ñ` / `` Ctrl + ` ``).

Escribe:

```bash
git --version
```

Deberías ver algo como `git version 2.4x.x`. Si te marca error de "comando no reconocido", levanta la mano — vamos a resolverlo en grupo.

---

## Paso 2 — Configura tu identidad en Git

Git necesita saber quién eres para poder firmar tus commits. Escribe (con tus datos reales):

```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu_correo_personal@ejemplo.com"
```

> ⚠️ Usa el mismo correo con el que registraste tu cuenta de GitHub. Si no coincide, tus commits no se van a asociar a tu perfil.

Verifica que quedó bien:

```bash
git config --global user.name
git config --global user.email
```

---

## Paso 3 — Confirma tu sesión de GitHub en VSCode

1. En VSCode, ve al ícono de cuenta (esquina inferior izquierda) o a **Accounts**.
2. Si no has iniciado sesión, da clic en **Sign in with GitHub** y sigue el flujo del navegador.
3. Confirma en el navegador que autorizas el acceso.

### ¿No tienes cuenta de GitHub todavía?

No hay problema. Ve a [github.com/signup](https://github.com/signup) y crea una cuenta **gratuita con tu correo personal** (no uses tu correo institucional). Este es el único momento del taller donde nos detenemos para esto — tómate estos minutos con calma.

---

## ✅ Checkpoint de la Etapa 0

Antes de avanzar a la Etapa 1, confirma que tienes:

- [ ] `git --version` responde con un número de versión
- [ ] `git config --global user.name` y `user.email` muestran tus datos
- [ ] Sesión iniciada con GitHub dentro de VSCode
- [ ] Cuenta de GitHub personal activa (verificada, sin pasos pendientes)

Si los cuatro puntos están listos, continúa a 👉 [Etapa 1 — Control de versiones](../etapa-1-control-de-versiones/INSTRUCCIONES.md)
