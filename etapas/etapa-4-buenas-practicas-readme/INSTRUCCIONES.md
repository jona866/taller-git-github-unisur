# Etapa 4 — Buenas prácticas: README y `.gitignore`

**Objetivo de la etapa:** aprender a documentar un proyecto de forma profesional y a evitar subir archivos que no deben ir a un repositorio público.

**Tiempo estimado:** 8 minutos — trabajas en local, sin conexión

---

## Por qué esto importa en cualquier proyecto

Cualquier persona que encuentre tu repositorio — un colaborador, un entrevistador, tú mismo en seis meses — necesita entender en 30 segundos qué hace el proyecto y cómo correrlo. Un repositorio sin README obliga a adivinar; uno con un buen README genera confianza de inmediato.

---

## Estructura de un buen README

No necesitas que sea largo. Necesitas que responda estas preguntas, en este orden:

1. **¿Qué es este proyecto?** (1-2 líneas)
2. **¿Cómo lo corro?** (pasos concretos)
3. **¿Con qué está hecho?** (tecnologías usadas)
4. **¿Quién lo hizo?** (autor o equipo)

Ejemplo mínimo:

```markdown
# Nombre del proyecto

Breve descripción de qué problema resuelve.

## Cómo correrlo

\`\`\`bash
git clone [url]
cd proyecto
[comando para ejecutar]
\`\`\`

## Tecnologías
- Lenguaje / framework usado

## Autor
Tu nombre — Ingeniería en Sistemas, UniSur
```

---

## `.gitignore`: lo que nunca debe subirse a GitHub

Un `.gitignore` le dice a Git qué archivos **ignorar** — es decir, qué nunca debe subirse al repositorio. Esto es crítico cuando tu proyecto maneja:

- Contraseñas o credenciales de bases de datos
- Llaves de API
- Archivos de configuración local (que cambian de laptop a laptop)
- Carpetas pesadas generadas automáticamente (como `node_modules/`)

### Crea tu archivo `.gitignore`

En la raíz de tu proyecto, crea un archivo llamado exactamente `.gitignore` (con el punto al inicio) y agrega, según tu caso:

```
# Credenciales y configuración local
.env
config.local.json
*.pem

# Carpetas generadas automáticamente
node_modules/
__pycache__/
venv/
```

> ⚠️ **Importante:** si ya subiste una contraseña por error antes de agregarla al `.gitignore`, agregar el archivo después **no la borra del historial**. Hay que cambiar esa contraseña de inmediato. `.gitignore` previene, no repara.

---

## 🎯 Reto extra

Si tu proyecto actual maneja bases de datos o servidores, piensa en esto:

- ¿Qué archivo de tu proyecto contiene una cadena de conexión a base de datos o una contraseña?
- Agrégalo a tu `.gitignore` **ahora**, en este ejercicio, antes de que se vuelva un hábito subirlo.

---

## ✅ Checkpoint de la Etapa 4

- [ ] Entiendes las 4 preguntas que debe responder un buen README
- [ ] Creaste un archivo `.gitignore` con al menos una regla
- [ ] (Reto extra) Identificaste qué credencial de tu propio proyecto nunca debe subirse

Continúa a 👉 [Etapa 5 — Portafolio](../etapa-5-portafolio/INSTRUCCIONES.md)
