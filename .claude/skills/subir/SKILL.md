---
name: subir
description: Sube todo el proyecto a GitHub (commit + push a origin) y resuelve
  los conflictos si los hay. Úsala cuando pidan subir, publicar o sincronizar
  el proyecto con GitHub.
disable-model-invocation: true
---
# Subir el proyecto a GitHub

Mensajes y explicaciones en español. Si algo no está claro, UNA pregunta cada
vez y con tu respuesta recomendada.

## 1. Revisar el estado
- `git status`, `git branch --show-current` y `git remote -v`.
- Si no hay remoto `origin`, para y pide la URL del repositorio de GitHub.
- Si la rama es `main` y no hay commits, es la primera subida: sigue igual.

## 2. Preparar los archivos
- Si no existe `.gitignore`, créalo con al menos `.DS_Store`,
  `.claude/settings.local.json`, `node_modules/` y `.env`.
- Si `.DS_Store` ya está en seguimiento, quítalo con `git rm --cached`.
- Revisa `git status`: si aparece algo que parezca un secreto (`.env`,
  claves, tokens, credenciales), **no lo subas** y avísame.
- `git add -A`.

## 3. Hacer el commit
- Si no hay nada que confirmar, salta al paso 4.
- Mensaje en español, corto y en presente («Añade validación del correo»),
  resumiendo los cambios reales (`git diff --cached --stat`).
- Termina el mensaje con la línea de atribución que indique el sistema.

## 4. Traer los cambios de GitHub
- `git fetch origin`.
- Si la rama existe en remoto: `git pull --rebase origin <rama>`.
  - Si la primera subida falla por historias sin relación (el repo de GitHub
    se creó con README o licencia):
    `git pull --rebase origin <rama> --allow-unrelated-histories`
    o, si el rebase no lo admite, `git pull --no-rebase --allow-unrelated-histories`.

## 5. Resolver conflictos (si los hay)
Para cada archivo de `git diff --name-only --diff-filter=U`:
1. Lee el archivo completo y entiende las dos versiones (`<<<<<<<`, `=======`,
   `>>>>>>>`). Durante un rebase, «HEAD/ours» es lo de GitHub y «theirs» es lo local.
2. Combina ambas conservando todo lo que tenga sentido de cada lado; no
   descartes trabajo de nadie sin motivo. Elimina todos los marcadores.
3. En código, comprueba que el resultado es válido (HTML bien cerrado, JS sin
   errores de sintaxis: `node --check js/app.js` si hay Node).
4. `git add <archivo>`.
Después: `git rebase --continue` (o `git commit` si fue un merge).

Si un conflicto es una decisión de contenido (dos textos distintos para lo
mismo, criterios de aceptación diferentes…), **no elijas tú**: enséñame las dos
versiones, recomienda una y espera mi respuesta. Nunca cambies criterios de
aceptación para resolver un conflicto. Si algo se complica, `git rebase --abort`
y explícame qué pasa.

## 6. Subir
- `git push -u origin <rama>`.
- **Nunca** uses `--force` ni `--force-with-lease` sin que yo lo pida.
- Si el push se rechaza, vuelve al paso 4 (máximo 3 vueltas); si sigue
  fallando o es un problema de permisos/autenticación, para y explica cómo
  arreglarlo.

## 7. Informe final
- Commits subidos (`git log --oneline origin/<rama> -5`).
- Conflictos encontrados y cómo se resolvieron (archivo por archivo).
- Enlace al repositorio en GitHub.
