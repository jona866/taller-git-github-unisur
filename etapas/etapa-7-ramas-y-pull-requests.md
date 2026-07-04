# Etapa 7 — Ramas y Pull Requests (lectura)

**Objetivo de la etapa:** entender cómo se trabaja en equipo con Git, para cuando trabajes en tus proyectos de feria con tu equipo de 2 a 5 personas.

**Tiempo estimado:** 10 minutos — solo lectura, no vas a ejecutar comandos en esta etapa

---

## El problema de trabajar todos en el mismo lugar

Hasta ahora has trabajado solo, subiendo cambios directo a tu proyecto. Pero, ¿qué pasa cuando 4 personas de tu equipo quieren trabajar en el mismo proyecto al mismo tiempo?

Si todos editan los mismos archivos y suben cambios directo, es casi seguro que alguien sobrescriba el trabajo de otro. Git resuelve esto con **ramas**.

---

## ¿Qué es una rama (branch)?

Una rama es una **copia paralela** de tu proyecto donde puedes trabajar sin afectar la versión principal. Piensa en la rama principal (normalmente llamada `main`) como la versión "oficial" y estable del proyecto — la que sí funciona y sí se puede mostrar.

Cuando alguien de tu equipo quiere agregar una función nueva o probar algo, en vez de tocar `main` directamente:

1. Crea su propia rama (ej. `feature-login`, `fix-formulario`)
2. Trabaja y hace commits ahí, sin riesgo de romper `main`
3. Cuando su parte funciona, la integra de vuelta a `main`

```
main -----o-----o-----o----------------o------->
                        \                /
                         o---o---o---o--o
                         (rama: feature-login)
```

---

## ¿Qué es un Pull Request (PR)?

Es la manera de decir: *"terminé mi parte en mi rama, revisen si está bien antes de integrarla a `main`"*.

Un Pull Request permite que:

- Tus compañeros de equipo **revisen tu código** antes de que se integre (evita que un error de una persona rompa el proyecto de todos)
- Se genere una conversación sobre los cambios (comentarios, sugerencias)
- Quede un registro de **quién propuso qué cambio y por qué**

Este es exactamente el mismo flujo que se usa en la industria de software — cuando entres a trabajar en un equipo real, este es el proceso que vas a seguir.

---

## Cómo se ve en la práctica (resumen del flujo)

1. `git checkout -b nombre-de-tu-rama` → crea y cambia a una rama nueva
2. Haces tus cambios y commits normales en esa rama
3. `git push -u origin nombre-de-tu-rama` → subes tu rama a GitHub
4. En GitHub, abres un **Pull Request** de tu rama hacia `main`
5. Tu equipo revisa, comenta, y si todo está bien, alguien da clic en **Merge**
6. Tu rama ya se integró a `main` — el trabajo de tu equipo ahora incluye tu parte

No lo vamos a practicar hoy por tiempo, pero con lo que ya sabes de fork/clone/commit/push, este flujo es el mismo conjunto de piezas organizadas de forma distinta.

---

## Para cuando trabajes en equipo

Un consejo práctico: **cada persona del equipo debería trabajar en su propia rama**, nunca todos directo en `main`. Esto evita el problema más común en equipos que empiezan a usar Git: que alguien sobrescriba sin querer el trabajo de otro.

---

## ✅ Checkpoint de la Etapa 7

- [ ] Puedes explicar con tus palabras qué es una rama y para qué sirve
- [ ] Puedes explicar qué es un Pull Request y por qué existe

Continúa a 👉 [Etapa 8 — Bonus: GitHub Copilot](etapa-8-bonus-github-copilot/GUIA-BUENAS-PRACTICAS.md)
