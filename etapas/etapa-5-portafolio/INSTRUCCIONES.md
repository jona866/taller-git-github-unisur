# Etapa 5 — Portafolio personal

**Objetivo de la etapa:** construir tu sitio de portafolio personal con HTML y CSS, usando la plantilla base y personalizándola con tu información.

**Tiempo estimado:** 20 minutos — trabajas en local, sin conexión

---

## Qué vas a construir

Un sitio de una sola página con:

- Tu nombre y una breve presentación
- Una sección de proyectos (los que ya tienes o en los que estás trabajando)
- Tus habilidades técnicas
- Un formulario o enlace de contacto

En la Etapa 6 lo vas a publicar en internet con una URL real.

---

## Paso 1 — Copia la plantilla

Dentro de la carpeta `etapa-5-portafolio/plantilla/` de tu fork, encuentras dos archivos:

- `index.html`
- `style.css`

Copia ambos a la raíz de un nuevo proyecto (o trabaja directo ahí, como prefieras). Ábrelos en VSCode.

---

## Paso 2 — Personaliza tu información

Abre `index.html` y busca los bloques marcados con comentarios `<!-- EDITA AQUÍ -->`. Reemplaza:

- Tu nombre
- Tu breve presentación (2-3 líneas: quién eres, qué estudias, qué te interesa)
- Tus 2-3 proyectos (nombre, breve descripción, tecnología usada)
- Tus habilidades (lenguajes, herramientas que ya conoces)
- Tu contacto (correo o red social que uses profesionalmente)

No borres la estructura HTML, solo el contenido de texto entre las etiquetas.

---

## Paso 3 — Personaliza el estilo (opcional pero recomendado)

Abre `style.css`. Al inicio del archivo hay variables de color:

```css
:root {
  --color-fondo: #10151c;
  --color-superficie: #171d27;
  --color-texto: #e8ecf1;
  --color-texto-suave: #9aa5b1;
  --color-principal: #3ecf8e;
  --color-borde: #2a3341;
  --fuente-titulos: 'Segoe UI', system-ui, sans-serif;
  --fuente-texto: 'Segoe UI', system-ui, sans-serif;
}
```

Cambia los valores hexadecimales (los que empiezan con `#`) para ajustar la paleta a tu gusto. Las líneas de `--fuente-*` puedes dejarlas igual. No necesitas saber CSS a fondo para esto — solo prueba distintos colores y revisa el resultado.

---

## Paso 4 — Revisa tu resultado en el navegador

En VSCode, clic derecho sobre `index.html` → **Reveal in File Explorer** (o **Open in Explorer**), y luego doble clic sobre el archivo para abrirlo en tu navegador. También puedes arrastrar el archivo directo a una ventana del navegador.

Verifica que se vea correcto antes de continuar.

---

## 💡 ¿Quieres personalizarlo más con ayuda de IA?

Si terminas antes de tiempo o quieres mejorar el diseño después de la sesión, revisa [`prompts-guia.md`](prompts-guia.md) — tiene ejemplos de prompts para pedirle a una IA (GitHub Copilot, ChatGPT, Claude, etc.) que te ayude a mejorar el diseño o agregar secciones nuevas.

> También existe una alternativa más robusta a HTML/CSS plano llamada **Jekyll**, que usa plantillas ya diseñadas. La dejamos fuera del taller de hoy por tiempo, pero puedes revisarla más adelante en [`para-mas-adelante-jekyll.md`](para-mas-adelante-jekyll.md).

---

## ✅ Checkpoint de la Etapa 5

- [ ] Tienes `index.html` y `style.css` personalizados con tu información
- [ ] Verificaste que se ve correctamente en tu navegador
- [ ] (Opcional) Ajustaste los colores a tu gusto

Continúa a 👉 [Etapa 6 — Deploy con GitHub Pages](../etapa-6-deploy-github-pages/INSTRUCCIONES.md)
