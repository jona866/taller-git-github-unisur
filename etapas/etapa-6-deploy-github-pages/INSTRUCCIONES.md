# Etapa 6 — Deploy con GitHub Pages

**Objetivo de la etapa:** publicar tu portafolio en internet con una URL real que puedas compartir.

**Tiempo estimado:** 8 minutos

> 🌐 **Esta etapa necesita internet.** Es la tercera y última ventana de conexión del taller.

---

## Paso 1 — Sube tu portafolio a un repositorio

Si tu portafolio vive en una carpeta nueva (no dentro de este mismo repo), necesitas crear un repositorio para él:

1. Ve a [github.com/new](https://github.com/new).
2. Nómbralo, por ejemplo, `mi-portafolio`.
3. Público. **No** marques "Add a README" (ya tienes tus propios archivos).
4. Da clic en **Create repository**.

GitHub te muestra comandos para conectar una carpeta ya existente. En la terminal de VSCode, dentro de la carpeta de tu portafolio:

```bash
git init
git add .
git commit -m "Primera versión de mi portafolio"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/mi-portafolio.git
git push -u origin main
```

> Si tu portafolio ya vive dentro de una carpeta que clonaste en la Etapa 2 o 3, solo necesitas `git add .`, `git commit` y `git push` — no repitas `git init` ni `git remote add`.

---

## Paso 2 — Activa GitHub Pages

1. En tu repositorio (`mi-portafolio`), ve a **Settings**.
2. En el menú izquierdo, busca **Pages**.
3. En "Build and deployment", en **Source**, selecciona **Deploy from a branch**.
4. En "Branch", selecciona `main` y la carpeta `/ (root)`.
5. Da clic en **Save**.

---

## Paso 3 — Espera a que compile

GitHub tarda entre 1 y 10 minutos en publicar tu sitio la primera vez. Vas a ver un mensaje con la URL, algo como:

```
https://TU-USUARIO.github.io/mi-portafolio/
```

> **Mientras esperas**, no te quedes sin hacer nada — continúa a la [Etapa 7 (ramas y Pull Requests)](../etapa-7-ramas-y-pull-requests.md), que es de lectura y no necesita que tu sitio ya esté listo.

---

## Paso 4 — Verifica tu sitio publicado

Entra a la URL que te dio GitHub. Si ves un error 404, espera un par de minutos más y refresca — es normal en la primera publicación.

---

## ✅ Checkpoint de la Etapa 6

- [ ] Tu portafolio está en un repositorio de GitHub
- [ ] Activaste GitHub Pages en Settings → Pages
- [ ] Tienes una URL pública funcionando con tu sitio

**Guarda esta URL** — es la que vas a poder compartir en tu perfil de GitHub, en tu CV, o en cualquier entrevista o presentación.

Continúa a 👉 [Etapa 7 — Ramas y Pull Requests](../etapa-7-ramas-y-pull-requests.md)
