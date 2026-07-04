# Etapa 8 (Bonus) — Buenas prácticas con GitHub Copilot

> Esta etapa es para practicar **en casa**, por tu cuenta. En la sesión solo viste una demostración rápida del instructor — aquí tienes la guía completa para profundizar cuando quieras.

**Objetivo:** aprender a usar GitHub Copilot (o cualquier asistente de IA para código) de forma que te ayude a aprender, no que aprenda por ti.

---

## ¿Qué es GitHub Copilot?

Es un asistente de IA integrado en VSCode que sugiere código mientras escribes, y con el que puedes conversar para pedir ayuda, explicaciones o cambios en tu proyecto. Se activa desde la extensión de GitHub Copilot en VSCode, usando tu cuenta de GitHub.

> GitHub ofrece un plan gratuito limitado para estudiantes y cuentas personales — revisa la disponibilidad actual en [github.com/features/copilot](https://github.com/features/copilot).

---

## La regla más importante: entiende antes de aceptar

Copilot puede generar código correcto que tú no entiendes. Eso es un riesgo, no una ventaja — si no puedes explicar qué hace tu propio proyecto en una presentación de feria o en un examen, el código sugerido no te sirvió de nada.

**Antes de aceptar una sugerencia, pregúntate:**
- ¿Podría explicar esta línea si alguien me pregunta qué hace?
- ¿Esto realmente resuelve mi problema, o solo se ve parecido?

---

## Buenas prácticas para prompts efectivos

### 1. Da contexto, no solo la instrucción

❌ *"hazme una función de login"*

✅ *"Tengo un proyecto en Python con Flask. Necesito una función que valide usuario y contraseña contra una tabla `usuarios` en MySQL, y regrese un mensaje de error si no coinciden. Usa las convenciones que ya tengo en este archivo."*

### 2. Pide explicaciones, no solo código

Un buen hábito: después de recibir una sugerencia, pregunta:

```
Explícame qué hace este código línea por línea
```

```
¿Por qué usaste este enfoque y no otro?
```

### 3. Pide alternativas cuando algo no te convence

```
Dame otra forma de resolver esto que sea más simple de entender,
aunque sea menos eficiente
```

### 4. Sé específico sobre el alcance

```
Solo modifica la función validar_usuario, no toques el resto del archivo
```

Esto evita que Copilot reescriba código que ya funciona y que no pediste tocar.

---

## Riesgos a los que debes poner atención

- **Código que "parece" correcto pero no lo es**: siempre pruébalo, no confíes solo en que "se ve bien".
- **Dependencias o librerías que no existen** (alucinaciones): si sugiere instalar algo que no reconoces, verifícalo antes de instalarlo.
- **Seguridad**: nunca le pegues contraseñas reales, llaves de API, o datos de una base de datos de producción en el chat — trátalo como si fuera una persona externa a la que le compartes esa información.
- **Dependencia total**: si usas Copilot para cada línea sin nunca escribir código por tu cuenta, no vas a desarrollar la habilidad de resolver problemas cuando la IA no esté disponible (ej. en un examen o entrevista técnica en vivo).

---

## Un buen hábito para tus proyectos de feria

Usa Copilot para acelerar tareas repetitivas (boilerplate, estructura inicial, documentación) y resuelve tú mismo la lógica central de tu proyecto — esa es la parte que vas a tener que explicar y defender frente al jurado.

---

## Para seguir aprendiendo

- Documentación oficial: [docs.github.com/copilot](https://docs.github.com/copilot)
- Revisa también [`recursos/DOCUMENTACION-UTIL.md`](../../recursos/DOCUMENTACION-UTIL.md) para más referencias del taller.
