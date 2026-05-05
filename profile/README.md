# Multi-Agent Development Kit

> **Loco de nombre. Metódico por diseño.**

Toolkit para scaffolding multi-IDE de proyectos asistidos por agentes. Convierte un repositorio vacío en un entorno productivo con `ai_docs/`, `CLAUDE.md`, `AGENTS.md` o `.cursor/rules/` según el IDE que uses, en un solo comando.

---

## Repositorios

| Repo | Para qué |
|---|---|
| **[madkit](https://github.com/multi-agent-development-kit/madkit)** | CLI Python instalable. Bootstrap, sincronización, validación. |

## Instalación rápida

```bash
# Sin instalar nada:
uvx madkit iniciar .

# O instalación recurrente:
uv tool install madkit
madkit iniciar .
```

Requiere [uv](https://docs.astral.sh/uv/) y Python ≥3.11.

---

## Compatibilidad por IDE

| Feature | Claude Code | Cursor | Codex / AGENTS.md |
|---|---|---|---|
| Skills, subagents, hooks, `context: fork` | Native | Documentadas como contexto | Listadas como referencia |
| Reglas técnicas linting | — | Native | — |
| Task docs en markdown | Native | Universal | Universal |

**Claude Code es la experiencia óptima por diseño.** Otros IDEs reciben adaptadores con degradación documentada — no se intenta paridad imposible.

---

## Enlaces

- [Documentación](https://github.com/multi-agent-development-kit/madkit#readme)
- [Issues](https://github.com/multi-agent-development-kit/madkit/issues)
- [Discussions](https://github.com/multi-agent-development-kit/madkit/discussions)

Estado: **alpha** (v0.1.0.dev0). La primera release verificable end-to-end es v0.1.0.
