# Git — Cheatsheet

Referencia rápida de los comandos más usados. Guárdala y consúltala cuando lo necesites.

---

## Configuración inicial (una sola vez por computadora)

```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu@correo.com"

# Verificar que quedó bien
git config --global user.name
git config --global user.email
```

---

## Iniciar o clonar un repositorio

| Acción | Comando |
|---|---|
| Iniciar Git en una carpeta existente | `git init` |
| Clonar un repositorio desde GitHub | `git clone <url>` |

---

## Flujo básico: guardar y publicar cambios

```bash
git status                         # ver qué archivos cambiaron
git add .                          # marcar todos los cambios para guardar
git add archivo.txt                # marcar un archivo específico
git commit -m "descripción clara"  # guardar los cambios con un mensaje
git push                           # subir commits a GitHub
git pull                           # traer los últimos cambios desde GitHub
```

> **Regla de oro del mensaje de commit:** responde a "¿qué hice?" en una línea corta y específica.
> - ❌ `"cambios"` · `"fix"` · `"asdf"`
> - ✅ `"Agrego sección de contacto"` · `"Corrijo error en validación del formulario"`

---

## Conectar una carpeta local a GitHub por primera vez

Cuando creas el repositorio en GitHub vacío y ya tienes archivos en tu laptop:

```bash
git init
git add .
git commit -m "Primer commit"
git branch -M main                          # renombrar la rama a main
git remote add origin <url-de-tu-repo>      # vincular con GitHub
git push -u origin main                     # primer push (establece el vínculo)
```

Después de este primer push, usa solo `git push` y `git pull`.

---

## Ver el estado y el historial

```bash
git status            # archivos modificados, en staging, o sin rastrear
git log               # historial completo de commits
git log --oneline     # historial resumido (una línea por commit)
git diff              # ver exactamente qué cambió antes de hacer add
git diff --staged     # ver qué está en staging antes de hacer commit
```

---

## Ramas (branches)

```bash
git branch                         # ver en qué rama estás
git checkout -b nombre-rama        # crear una rama nueva y cambiarte a ella
git checkout nombre-rama           # cambiarte a una rama existente
git push -u origin nombre-rama     # subir una rama nueva a GitHub
git merge nombre-rama              # integrar una rama a la rama actual
```

---

## Deshacer errores comunes

| Situación | Comando |
|---|---|
| Quitar archivos del staging (sin perder cambios) | `git restore --staged .` |
| Descartar cambios de un archivo ⚠️ irreversible | `git restore archivo.txt` |
| Corregir el mensaje del último commit (antes de push) | `git commit --amend -m "mensaje correcto"` |
| Ver qué cambió en un commit específico | `git show <hash>` |

> ⚠️ Evita `git reset --hard` y `git push --force` hasta que entiendas bien qué hacen — pueden eliminar trabajo de forma permanente.

---

## Trabajar con repositorios remotos

```bash
git remote -v                              # ver la URL del remoto vinculado
git remote add origin <url>               # vincular un remoto por primera vez
git remote set-url origin <nueva-url>     # cambiar la URL del remoto
```

---

## Referencia rápida: ciclo completo

```
[editas archivos]
      ↓
git add .
      ↓
git commit -m "qué hice"
      ↓
git push
      ↓
[cambios en GitHub]
```

---

## .gitignore — qué nunca debe subirse

Crea un archivo `.gitignore` en la raíz del proyecto con los patrones a ignorar:

```
# Variables de entorno y credenciales
.env
*.pem
config.local.json

# Dependencias generadas automáticamente
node_modules/
__pycache__/
venv/

# Archivos del sistema operativo
.DS_Store
Thumbs.db
```

> Agregar un archivo al `.gitignore` **previene** que suba — no borra lo que ya se subió antes. Si subiste una credencial por error, cámbiala de inmediato.
