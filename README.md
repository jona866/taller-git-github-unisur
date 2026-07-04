# 🚀 Del código al proyecto real: Git, GitHub y buenas prácticas para desarrolladores

**Día del Ingeniero — UniSur Campus Santa Lucía**
Taller práctico para que dejes tu primer proyecto publicado en GitHub, con un portafolio funcional que puedas mostrar en entrevistas, presentaciones y colaboraciones.

---

## 👋 Antes de empezar

Este repositorio es tu guía de trabajo. Vas a hacer un **fork** (tu propia copia) y trabajar sobre él a tu ritmo, siguiendo las instrucciones de cada etapa.

Si en algún punto de la sesión te quedas atrás, **no te preocupes**: este repo se queda disponible después del taller para que lo termines por tu cuenta. Todo lo que necesitas está aquí, paso a paso.

> 💡 Si quieres ver cómo se ve el proyecto ya terminado, puedes revisar la rama [`main`](../../tree/main) — ahí está la versión de referencia. Pero te recomendamos **no verla todavía**: la idea es que construyas el tuyo desde cero.

---

## ✅ Qué necesitas antes de la sesión

- [ ] VSCode instalado
- [ ] Git instalado
- [ ] Cuenta personal de GitHub (gratuita, **no** uses tu correo institucional)
- [ ] Laptop cargada + cargador

Si no tienes cuenta de GitHub todavía, no pasa nada — al inicio de la sesión hay tiempo reservado para crearla.

---

## 🗺️ Mapa del taller

Cada etapa tiene su propia carpeta con instrucciones. Trabaja en orden, no te saltes etapas — cada una construye sobre la anterior.

| Etapa | Qué vas a lograr | Tiempo estimado |
|---|---|---|
| [Etapa 0 — Preparación](etapas/etapa-0-preparacion/INSTRUCCIONES.md) | Verificar que todo esté instalado y configurado | 12 min |
| [Etapa 1 — Control de versiones](etapas/etapa-1-control-de-versiones/INSTRUCCIONES.md) | Entender qué problema resuelve Git | 10 min |
| [Etapa 2 — Fork y Clone](etapas/etapa-2-fork-y-clone/INSTRUCCIONES.md) | Tener tu propia copia del repo funcionando en tu laptop | 12 min |
| [Etapa 3 — Repo secreto](etapas/etapa-3-repo-secreto/INSTRUCCIONES.md) | Personalizar la portada de tu perfil de GitHub | 15 min |
| [Etapa 4 — Buenas prácticas](etapas/etapa-4-buenas-practicas-readme/INSTRUCCIONES.md) | Escribir un README profesional y usar `.gitignore` | 8 min |
| [Etapa 5 — Portafolio](etapas/etapa-5-portafolio/INSTRUCCIONES.md) | Construir tu sitio de portafolio personal | 20 min |
| [Etapa 6 — Deploy con GitHub Pages](etapas/etapa-6-deploy-github-pages/INSTRUCCIONES.md) | Publicar tu portafolio en internet | 8 min |
| [Etapa 7 — Ramas y Pull Requests](etapas/etapa-7-ramas-y-pull-requests.md) | Entender cómo se trabaja en equipo (lectura) | 10 min |
| [Etapa 8 — Bonus: GitHub Copilot](etapas/etapa-8-bonus-github-copilot/GUIA-BUENAS-PRACTICAS.md) | Para practicar en casa | — |

---

## 📚 Recursos adicionales

### Documentación útil

Una lista corta para seguir aprendiendo por tu cuenta después del taller.

**Git y GitHub**
- **[Pro Git (libro gratuito, en español)](https://git-scm.com/book/es/v2)** — la referencia más completa si quieres entender Git a fondo, no solo los comandos básicos.
- **[GitHub Docs](https://docs.github.com/es)** — documentación oficial de GitHub, incluye guías paso a paso de fork, Pull Requests y Pages.
- **[GitHub Skills](https://skills.github.com/)** — cursos cortos e interactivos, directamente dentro de GitHub, para seguir practicando con ejercicios guiados.

**GitHub Pages y sitios web**
- **[GitHub Pages Docs](https://docs.github.com/pages)** — documentación oficial para publicar y personalizar tu sitio.
- **[Jekyll](https://jekyllrb.com/)** — si más adelante quieres pasar de HTML/CSS plano a un generador de sitios.

**GitHub Copilot**
- **[GitHub Copilot Docs](https://docs.github.com/copilot)** — documentación oficial, incluye buenas prácticas de uso.

**Para tus proyectos**
- **[Choose a License](https://choosealicense.com/)** — te ayuda a elegir una licencia de código abierto adecuada para proyectos públicos.
- **[Shields.io](https://shields.io/)** — genera los "badges" que ves en muchos README profesionales.

> 💡 No necesitas leer todo esto de una vez. Guárdalo y regresa cuando tengas una duda específica.

---

### ⚡ Git Cheatsheet — Referencia rápida de comandos

**Configuración inicial (una sola vez por computadora)**
```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu@correo.com"
```

**Iniciar o clonar un repositorio**
| Acción | Comando |
|---|---|
| Iniciar Git en una carpeta existente | `git init` |
| Clonar un repositorio desde GitHub | `git clone <url>` |

**Flujo básico: guardar y publicar cambios**
```bash
git status                         # ver qué archivos cambiaron
git add .                          # marcar todos los cambios para guardar
git commit -m "descripción clara"  # guardar los cambios con un mensaje
git push                           # subir commits a GitHub
git pull                           # traer los últimos cambios desde GitHub
```

> **Regla de oro del mensaje de commit:** responde a "¿qué hice?" en una línea corta y específica.
> - ❌ `"cambios"` · `"fix"` · `"asdf"`
> - ✅ `"Agrego sección de contacto"` · `"Corrijo error en validación del formulario"`

**Conectar una carpeta local a GitHub por primera vez**
```bash
git init
git add .
git commit -m "Primer commit"
git branch -M main
git remote add origin <url-de-tu-repo>
git push -u origin main
```

**Ver el estado y el historial**
```bash
git status            # archivos modificados, en staging, o sin rastrear
git log --oneline     # historial resumido (una línea por commit)
git diff              # ver exactamente qué cambió antes de hacer add
```

**Ramas (branches)**
```bash
git branch                         # ver en qué rama estás
git checkout -b nombre-rama        # crear una rama nueva y cambiarte a ella
git checkout nombre-rama           # cambiarte a una rama existente
git push -u origin nombre-rama     # subir una rama nueva a GitHub
git merge nombre-rama              # integrar una rama a la rama actual
```

**Deshacer errores comunes**
| Situación | Comando |
|---|---|
| Quitar archivos del staging (sin perder cambios) | `git restore --staged .` |
| Descartar cambios de un archivo ⚠️ irreversible | `git restore archivo.txt` |
| Corregir el mensaje del último commit (antes de push) | `git commit --amend -m "mensaje correcto"` |

> ⚠️ Evita `git reset --hard` y `git push --force` hasta que entiendas bien qué hacen — pueden eliminar trabajo de forma permanente.

**Ciclo completo resumido**
```
[editas archivos] → git add . → git commit -m "qué hice" → git push → [cambios en GitHub]
```

**`.gitignore` — qué nunca debe subirse**
```
.env                  # variables de entorno y credenciales
node_modules/         # dependencias generadas automáticamente
__pycache__/
.DS_Store             # archivos del sistema operativo
```

> Agregar un archivo al `.gitignore` **previene** que suba — no borra lo que ya se subió antes. Si subiste una credencial por error, cámbiala de inmediato.

> 📄 Versión completa: [`recursos/DOCUMENTACION-UTIL.md`](recursos/DOCUMENTACION-UTIL.md) · [`recursos/GIT-CHEATSHEET.md`](recursos/GIT-CHEATSHEET.md)

---

## 🔱 Cómo hacer tu fork

1. Arriba a la derecha de esta página, da clic en **Fork**.
2. Confirma que se cree en tu propia cuenta de GitHub.
3. Verifica que caes en la rama `guia` (debe decir así en el botón de ramas, arriba a la izquierda). Si no, cámbiate a esa rama.
4. Clona tu fork en tu laptop siguiendo la [Etapa 2](etapas/etapa-2-fork-y-clone/INSTRUCCIONES.md).

---

## 🎯 Por qué esto te sirve

Al final de esta sesión vas a tener:

- Un perfil de GitHub con presentación propia (tu "portada" profesional)
- Un portafolio web publicado, con tu propia URL, que puedes compartir en entrevistas, presentaciones o con cualquier colaborador
- La base para empezar a subir tus proyectos de equipo a GitHub — la misma herramienta que se usa en la industria para trabajo colaborativo

¡Empecemos! 👉 [Etapa 0 — Preparación](etapas/etapa-0-preparacion/INSTRUCCIONES.md)
