# Etapa 3 — Repo secreto (tu portada de GitHub)

**Objetivo de la etapa:** crear y personalizar el "repo secreto" que se muestra como presentación en tu perfil de GitHub, y hacer tu primer commit + push.

**Tiempo estimado:** 15 minutos

> 🌐 **Esta etapa necesita internet** en dos momentos: al inicio para crear el repositorio y clonarlo, y al final para el push. Es la segunda de las 3 ventanas de conexión.

---

## ¿Qué es el "repo secreto"?

GitHub tiene una función especial: si creas un repositorio con **exactamente el mismo nombre que tu usuario**, su README aparece automáticamente como una sección de presentación en la parte superior de tu perfil. Es el primer lugar donde alguien (un reclutador, un colaborador, un compañero) te ve al entrar a tu GitHub.

Ejemplo: si tu usuario es `ana-dev`, el repositorio se debe llamar exactamente `ana-dev`.

---

## Paso 1 — Crea el repositorio especial

1. Ve a [github.com/new](https://github.com/new).
2. En "Repository name" escribe **exactamente tu nombre de usuario** (respeta mayúsculas/minúsculas).
3. Marca la opción **Add a README file**.
4. Repositorio público.
5. Da clic en **Create repository**.

GitHub te va a mostrar un mensaje especial confirmando que este es tu repo de perfil. 🎉

---

## Paso 2 — Clónalo en tu laptop

Repite el mismo flujo de la Etapa 2 (Code → copiar URL → `Git: Clone` en VSCode), pero ahora con este nuevo repositorio.

> Vas a tener dos carpetas de proyecto abiertas en algún momento: la del taller (`taller-git-github-unisur`) y la de tu repo secreto (con el nombre de tu usuario). Es normal, son proyectos independientes.

---

## Paso 3 — Personaliza tu README

Abre el archivo `README.md` en VSCode y edítalo. Estructura sugerida:

```markdown
### Hola, soy [tu nombre] 👋

Estudiante de Ingeniería en Sistemas — UniSur Campus Santa Lucía

- 🔭 Actualmente trabajando en: [proyecto en el que estás trabajando ahora]
- 🌱 Aprendiendo: [tecnología que estás estudiando]
- 💬 Pregúntame sobre: [algo en lo que te sientes cómodo]
- 📫 Contacto: [correo o LinkedIn, opcional]
```

No necesita ser extenso — con 4-5 líneas honestas es suficiente para empezar.

---

## Paso 4 — Guarda tu cambio (commit)

En la terminal, dentro de la carpeta de este repositorio:

```bash
git add .
git commit -m "Personalizo mi README de presentación"
```

`git add .` marca tus cambios para guardarlos. `git commit` los guarda con un mensaje que describe qué hiciste — este mensaje queda en el historial para siempre, así que sé descriptivo.

---

## Paso 5 — Publica tu cambio (push)

```bash
git push
```

Esto sube tu commit a GitHub. Puede pedirte iniciar sesión si no lo has hecho desde la terminal — usa la misma cuenta con la que hiciste el fork.

---

## Paso 6 — Verifica el resultado

1. Ve a `github.com/TU-USUARIO` (tu perfil, no el repositorio).
2. Deberías ver tu README nuevo como la sección principal de tu perfil.

---

## ✅ Checkpoint de la Etapa 3

- [ ] Creaste el repositorio con el nombre exacto de tu usuario
- [ ] Editaste el README con tu presentación
- [ ] Hiciste commit y push sin errores
- [ ] Tu perfil de GitHub ya muestra tu presentación personalizada

Continúa a 👉 [Etapa 4 — Buenas prácticas](../etapa-4-buenas-practicas-readme/INSTRUCCIONES.md)
