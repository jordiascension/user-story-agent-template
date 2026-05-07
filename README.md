# Agente local para descomponer historias de usuario en issues técnicos

Este paquete contiene una plantilla simple para usar **GitHub Copilot en VS Code** como agente local que lee una historia de usuario y genera issues técnicos como ficheros Markdown en tu workspace.

## Contenido

```text
.github/
  agents/
    user-story-splitter.agent.md

historias/
  US-001-ejemplo.md

prompts/
  descomponer-historia.md

generated-issues/
  .gitkeep
```

## Cómo usarlo

1. Descomprime este ZIP en la raíz de tu proyecto.
2. Abre el proyecto con VS Code.
3. Asegúrate de tener GitHub Copilot Chat activo.
4. Abre el panel de Chat de Copilot.
5. Selecciona el agente `user-story-splitter` en el selector de agentes.
6. Usa este prompt:

```text
Lee el fichero `historias/US-001-ejemplo.md` y descompón la historia en issues técnicos locales.

Crea un fichero Markdown por issue dentro de:

`generated-issues/US-001/`

No implementes código. Solo genera los issues técnicos siguiendo el formato definido por el agente.
```

## Para usar tu propia historia

Crea un fichero, por ejemplo:

```text
historias/US-002.md
```

Y pide al agente:

```text
Lee el fichero `historias/US-002.md` y descompón la historia en issues técnicos locales.
Crea los ficheros Markdown dentro de `generated-issues/US-002/`.
```

## Notas

- El agente está definido en `.github/agents/user-story-splitter.agent.md`.
- VS Code detecta agentes personalizados de workspace en `.github/agents`.
- Los issues generados son ficheros locales, no issues de GitHub.
- El agente tiene permiso para editar ficheros del workspace, por eso puede crear los Markdown en `generated-issues`.
