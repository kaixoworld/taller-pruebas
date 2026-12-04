# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@docs/como-trabajar.md

## Proyecto
Página única de inscripción a la «Jornada de Robótica e IA» (alumnado de
secundaria/FP y familias, uso sobre todo en móvil). Visión y estilo en
[README.md](README.md); campos, funcionalidades y **criterios de aceptación**
en [docs/requisitos.md](docs/requisitos.md), que son la referencia para dar
algo por terminado.

## Tecnología y límites
- HTML5, CSS3 y JavaScript puro: sin librerías, frameworks, CDN ni paso de build.
- Sin servidor: los datos se guardan en `localStorage`. Debe funcionar abriendo
  `index.html` directamente y publicarse tal cual en GitHub Pages.
- No hay linter ni tests automáticos: se comprueba a mano en el navegador
  (abrir `index.html` o usar Live Server de VS Code) contra los criterios de
  `docs/requisitos.md`, incluyendo teclado, ancho de 360 px y
  `prefers-reduced-motion`.

## Arquitectura prevista
```
index.html        formulario + tarjeta de acreditación (misma página)
css/styles.css    estilos; incluye @media print que imprime solo la tarjeta
js/app.js         acreditación en vivo, validación al salir del campo,
                  envío con confeti en <canvas>, contador por taller
```
- La tarjeta se actualiza en `input`/`change` del formulario (nombre → iniciales,
  taller → color de la tarjeta, nivel).
- Validación: error bajo cada campo en `blur` + `aria-invalid`; al enviar con
  errores, foco al primer campo inválido.
- Al enviar: guardar la inscripción en `localStorage`; el contador «Ya hay N
  inscritos en este taller» se calcula leyendo esas inscripciones.
- El confeti no se muestra si `prefers-reduced-motion: reduce`.

## Documentos de trabajo
- `docs/plan.md`: plan por pasos (se crea en modo Plan; marcar pasos como hechos).
- Skill `/proyecto-nuevo`: debe estar en `.claude/skills/proyecto-nuevo/SKILL.md`,
  creada a partir de [docs/proyecto-nuevo.md](docs/proyecto-nuevo.md).
