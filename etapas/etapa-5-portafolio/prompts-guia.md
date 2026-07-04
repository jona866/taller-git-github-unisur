# Guía de prompts: personaliza tu portafolio con ayuda de IA

Esta guía es para usarla **si te sobra tiempo en la sesión**, o después, en casa, para seguir mejorando tu portafolio. Funciona con GitHub Copilot, ChatGPT, Claude o cualquier asistente de IA que tengas a la mano.

No necesitas saber programar a fondo para usar estos prompts — solo necesitas ser específico sobre lo que quieres.

---

## Cómo estructurar un buen prompt

Un prompt débil: *"hazlo más bonito"*

Un prompt útil tiene 3 partes:

1. **Contexto** — qué es el archivo, qué tienes ahora
2. **Petición concreta** — qué quieres que cambie, específicamente
3. **Restricción** — qué NO debe romper (ej. no cambiar el contenido, solo el estilo)

---

## Prompts que puedes usar tal cual

### Para mejorar el diseño visual

```
Tengo este archivo style.css de un portafolio personal (te lo pego abajo).
Quiero que se vea más profesional pero sin cambiar la estructura del HTML.
Sugiéreme una paleta de colores distinta a la actual y ajusta solo el CSS.
No cambies nombres de clases ni la estructura de las secciones.

[pega aquí tu style.css]
```

### Para agregar una sección nueva

```
Tengo este archivo index.html de mi portafolio (te lo pego abajo).
Quiero agregar una nueva sección de "Certificaciones" después de la sección
de Habilidades, con el mismo estilo visual que las demás secciones.
Dame solo el HTML de la nueva sección, respetando las clases que ya uso
(section, h2 con span.numero, etc.) para que el CSS existente la reconozca.

[pega aquí tu index.html]
```

### Para hacerlo responsive en celular

```
Este es mi archivo style.css (te lo pego abajo). Revísalo y dime si hay algo
que se vea mal en pantallas de celular (menos de 480px de ancho), y corrígelo
sin cambiar cómo se ve en computadora.

[pega aquí tu style.css]
```

### Para revisar tu README del repo secreto

```
Este es el README de mi perfil de GitHub (te lo pego abajo). Quiero que se
lea profesional pero no genérico — dame sugerencias concretas de qué cambiar,
sin inventar experiencia o proyectos que no mencioné.

[pega aquí tu README.md]
```

---

## Buenas prácticas al usar IA para esto

- **Sé específico con lo que no debe tocar.** Si no le dices "no cambies X", es común que la IA reescriba de más.
- **Revisa siempre el resultado antes de aceptarlo.** No copies y pegues sin leer — parte del aprendizaje es entender qué te está sugiriendo y por qué.
- **Pide explicaciones si no entiendes algo.** Un buen prompt de seguimiento es: *"explícame qué hace este cambio que sugeriste"*.
- **No le pidas que invente contenido sobre ti.** La IA puede ayudarte con estructura y estilo, pero la información de tus proyectos y habilidades la defines tú.

Para más recomendaciones de este tipo (incluyendo GitHub Copilot específicamente), revisa [Etapa 8 — Bonus GitHub Copilot](../etapa-8-bonus-github-copilot/GUIA-BUENAS-PRACTICAS.md).
