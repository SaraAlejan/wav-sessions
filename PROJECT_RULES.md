# Reglas del proyecto

Estas reglas aplican a cualquier persona o agente que trabaje en el repositorio.

## Flujo por fases

1. **Preparación del material** — logo, fotografías, referencias y videos en `public/assets/`.
2. **Dirección creativa** — análisis de identidad y tres conceptos visuales diferentes, usando la skill `frontend-design`.
3. **Prototipo visual** — hero y secciones principales, sin funcionalidades completas.
4. **Selección tecnológica** — framework, librerías de animación y estructura del proyecto.
5. **Desarrollo por secciones** — experiencia visual, interacciones, contenido y responsive.
6. **Pruebas y refinamiento** — revisión en navegador con capturas reales, corrección y optimización.

No se avanza a la siguiente fase sin revisar y aprobar la anterior. Cada fase aprobada termina con un commit.

## Reglas de trabajo

1. Usar Git y hacer un commit al terminar cada fase aprobada.
2. No cambiar la dirección de arte aprobada sin consultarlo antes.
3. No reemplazar las fotografías originales por imágenes inventadas o generadas.
4. No instalar dependencias sin explicar para qué se necesitan.
5. No desarrollar toda la página en un único componente.
6. Mantener las animaciones separadas de la lógica de contenido.
7. No sacrificar rendimiento por efectos visuales.
8. No inventar características del colectivo que no estén respaldadas por el material o por `DESIGN_BRIEF.md`; señalar lo que falte confirmar.

## Recursos

- `public/assets/branding/`, `photography/` y `textures/` contienen material **propio** del colectivo y puede usarse en la web.
- `public/assets/references/` contiene **solo inspiración** de terceros. Nunca se publica ni se copia literalmente.

## Animación

- El movimiento debe tener una intención: un momento orquestado (entrada del hero) vale más que efectos repartidos por todas las secciones.
- Respetar `prefers-reduced-motion`.
- Stack tentativo (pendiente de aprobar en la fase 4): Astro + GSAP + ScrollTrigger + Lenis. Si la experiencia requiere 3D complejo con React Three Fiber, reconsiderar Next.js.

## Revisión visual (cada iteración)

- Escritorio y móvil.
- Recorte de fotografías.
- Fluidez de animaciones y ausencia de saltos durante el scroll.
- Proporciones del logo.
- Coherencia entre secciones.
- Rendimiento (Lighthouse / Web Vitals).

Cada iteración parte de una captura real del navegador.
