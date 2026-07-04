# Etapa 1 — Control de versiones

**Objetivo de la etapa:** entender qué problema resuelve Git antes de usarlo.

**Tiempo estimado:** 10 minutos (esta etapa es conceptual, no vas a escribir comandos todavía)

---

## El problema que ya conoces

Seguro te ha pasado esto trabajando en un proyecto escolar o de equipo:

```
proyecto_final.docx
proyecto_final_v2.docx
proyecto_final_v2_bueno.docx
proyecto_final_v2_bueno_YA.docx
proyecto_final_v2_bueno_YA_ahora_si.docx
```

O en equipo, por WhatsApp:

> "oye ya lo cambié, te mando el nuevo zip"
> "espera cuál es el bueno, el que me mandaste ayer o el de hoy"
> "borré sin querer una parte, ¿tienes el de antes?"

Esto no es un problema de organización personal — es un problema que **toda la industria de software ya resolvió hace más de 15 años**, y la solución se llama **control de versiones**.

---

## ¿Qué es el control de versiones?

Es un sistema que guarda el historial completo de cambios de un proyecto: quién cambió qué, cuándo, y por qué. En vez de tener 10 copias del mismo archivo con nombres distintos, tienes **una sola carpeta** con todo su historial guardado por dentro.

Ventajas que vas a usar directamente hoy y en cualquier proyecto real:

- **Puedes regresar en el tiempo**: si algo se rompe, regresas a una versión anterior que sí funcionaba.
- **Trabajo en equipo sin pisarse**: varias personas pueden trabajar en el mismo proyecto sin sobrescribirse el trabajo entre sí.
- **Evidencia de tu trabajo**: cada cambio queda registrado con fecha y autor — útil para que cualquier colaborador, instructor o entrevistador vea tu proceso, no solo el resultado final.

---

## ¿Qué es Git y qué es GitHub? (no son lo mismo)

| | Qué es |
|---|---|
| **Git** | El programa que corre en tu laptop y lleva el historial de cambios. Funciona sin internet. |
| **GitHub** | Una plataforma en internet donde subes ese historial para respaldarlo, compartirlo y mostrarlo (como tu "red social" de código). |

Git es la herramienta. GitHub es donde publicas el resultado de usarla.

---

## Los 3 movimientos básicos que vas a aprender hoy

1. **Commit** — Guardar una "foto" del estado actual de tu proyecto, con un mensaje que explica qué cambiaste.
2. **Push** — Subir esas fotos guardadas a GitHub, para respaldarlas y compartirlas.
3. **Pull / Clone** — Traer a tu laptop el proyecto (o los cambios) que están en GitHub.

No necesitas memorizarlos ahora — los vas a usar en la práctica en las siguientes etapas.

---

## ✅ Checkpoint de la Etapa 1

- [ ] Puedes explicar con tus palabras la diferencia entre Git y GitHub
- [ ] Entiendes qué es un commit (en concepto, aún no lo has hecho)

Continúa a 👉 [Etapa 2 — Fork y Clone](../etapa-2-fork-y-clone/INSTRUCCIONES.md)
