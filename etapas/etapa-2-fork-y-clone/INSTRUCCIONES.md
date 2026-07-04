# Etapa 2 — Fork y Clone

**Objetivo de la etapa:** tener tu propia copia de este repositorio funcionando en tu laptop, dentro de VSCode.

**Tiempo estimado:** 12 minutos

> 🌐 **Esta etapa necesita internet.** Es una de las 3 ventanas de conexión de todo el taller — después de esto, trabajas en local por un buen rato.

---

## Paso 1 — Haz tu Fork

Un **fork** es tu propia copia de este repositorio, en tu propia cuenta de GitHub. Vas a trabajar sobre tu copia, no sobre la original.

1. En la página de este repositorio en GitHub, ve a la esquina superior derecha y da clic en **Fork**.
2. GitHub te preguntará dónde crear el fork — elige tu cuenta personal.
3. Espera a que termine (unos segundos).
4. Verifica que quedaste en **tu** repositorio: la URL debe decir `github.com/TU-USUARIO/taller-git-github-unisur`, no la del instructor.
5. Confirma que estás en la rama `guia` (se ve en el botón de ramas, arriba a la izquierda de la lista de archivos).

---

## Paso 2 — Copia la URL de tu fork

1. En tu fork, da clic en el botón verde **Code**.
2. Copia la URL que aparece (HTTPS).

---

## Paso 3 — Clona tu fork en VSCode

1. Abre VSCode.
2. Abre la paleta de comandos: `Ctrl + Shift + P` (Windows/Linux) o `Cmd + Shift + P` (Mac).
3. Escribe y selecciona **Git: Clone**.
4. Pega la URL que copiaste.
5. Elige una carpeta en tu laptop donde guardar el proyecto (sugerencia: crea una carpeta `Documentos/talleres/` para tenerlo ordenado).
6. Cuando termine, VSCode te preguntará si quieres abrir el repositorio clonado — di que sí.

---

## Paso 4 — Verifica que todo esté en orden

En la terminal de VSCode (dentro de la carpeta del proyecto):

```bash
git remote -v
```

Deberías ver una URL que incluye **tu usuario** de GitHub, no el del instructor. Esto confirma que estás trabajando sobre tu fork y no sobre el original.

```bash
git branch
```

Deberías ver `* guia` (el asterisco indica la rama activa).

---

## ✅ Checkpoint de la Etapa 2

- [ ] Hiciste fork del repositorio a tu cuenta
- [ ] Clonaste tu fork en tu laptop con VSCode
- [ ] `git remote -v` muestra tu usuario, no el del instructor
- [ ] Estás parado en la rama `guia`

A partir de aquí, **el resto del taller lo trabajas en local**, sin depender de la conexión, hasta que lleguemos a publicar resultados.

Continúa a 👉 [Etapa 3 — Repo secreto](../etapa-3-repo-secreto/INSTRUCCIONES.md)
