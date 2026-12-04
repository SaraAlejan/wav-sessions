# Colectivo techno — sitio web

Repositorio de la web del colectivo. Ahora mismo está en la **fase 1 (preparación del material)**: todavía no hay framework ni código; primero se define la identidad visual.

## Estructura

```
.cursor/skills/frontend-design/   Skill de diseño para el Agent de Cursor
.claude/skills/frontend-design/   Misma skill (ubicación del instalador original)
public/assets/
  branding/        Logo, versiones y favicon (material propio)
  photography/     events/, artists/, atmosphere/ (material propio)
  references/      websites/, typography/, animations/ (solo inspiración)
  textures/        Ruido, grano y otras texturas (material propio)
DESIGN_BRIEF.md    Información del colectivo para la dirección creativa
PROJECT_RULES.md   Flujo por fases y reglas de trabajo
```

## Cómo empezar

1. Coloca el material en las carpetas de `public/assets/`.
2. Completa `DESIGN_BRIEF.md`.
3. En el Agent de Cursor escribe `/frontend-design` y lanza el prompt de la fase A (análisis de identidad).

La skill se reinstala con:

```bash
npx claude-code-templates@latest --skill creative-design/frontend-design
```

Las instrucciones para ejecutar el sitio en local se añadirán cuando se apruebe el stack en la fase 4.
