# skills-tools

Skills de producto para definir, prototipar y especificar un MVP antes de escribir código. Se instalan
en cualquier proyecto con [rulesync](https://github.com/dyoshikawa/rulesync) y funcionan con Claude Code,
Codex, Antigravity y los demás agentes que rulesync soporta.

| Skill | Qué hace | Entrada | Resultado |
|---|---|---|---|
| `mvp-lean-inception` | Define el MVP con un Lean Inception (Paulo Caroli) en una sesión corta: la IA facilita, cuestiona el valor y llega al secuenciador en olas y al canvas MVP | Un documento introductorio o una frase | `docs/mvps/MVP<NN>-<tres-palabras>/MVP<NN>-…-v<N>.md` |
| `mvp-prototype` | Prototipo navegable en HTML de los journeys del MVP, para probar sus hipótesis | El archivo del MVP | `docs/mvps/MVP<NN>-…/prototipo-v<N>/` |
| `mvp-to-specs` | Un change de [OpenSpec](https://github.com/Fission-AI/OpenSpec) por ola del MVP, con proposal y specs validadas con `--strict` | El archivo del MVP y su prototipo | `openspec/changes/<change>/` y `docs/mvps/MVP<NN>-…/specs-v<N>.md` |

## Instalar en un proyecto

En el `rulesync.jsonc` del proyecto, fijado a un tag. El transporte `git` no usa la API de GitHub, así que
no depende de un token ni de su límite de consultas:

```jsonc
{
  "sources": [
    {
      "source": "https://github.com/nancucheo/skills-tools.git",
      "transport": "git",
      "ref": "v1.0.0",
      "skills": ["mvp-lean-inception", "mvp-prototype", "mvp-to-specs"]
    }
  ]
}
```

```bash
npx rulesync install      # trae las skills a .rulesync/skills/.curated/ y escribe rulesync.lock
npx rulesync generate     # las genera para cada agente
```

En el CI: `npx rulesync install --frozen` (falla si `rulesync.lock` no coincide) y después
`npx rulesync generate --check`.

## Lo que esperan del proyecto

| Qué | Dónde | Lo usa |
|---|---|---|
| Carpeta de MVPs | `docs/mvps/` | Las tres |
| OpenSpec inicializado, idealmente fijado en `package.json` (`@fission-ai/openspec`) | `openspec/config.yaml` | `mvp-to-specs` |
| Registro de decisiones del proyecto | `docs/DECISIONS.md` | `mvp-to-specs` (comprueba que las decisiones del MVP estén registradas) |

**Contrato de las decisiones.** `mvp-lean-inception` anota en el archivo del MVP la tabla «Decisiones
para registrar» (D-01, D-02…), con alternativas y razones. El proyecto registra esas decisiones como
quiera (ADR, una skill propia o a mano), siempre que `docs/DECISIONS.md` cite cada una como
`MVP<NN> v<N> · D-NN`, registrada o anotada como no registrada con su razón. `mvp-to-specs` se detiene
si falta alguna. Ninguna skill de este repo escribe en `docs/DECISIONS.md`.

## Orden de uso

`mvp-lean-inception` → `mvp-prototype` → (nueva versión del MVP si el prototipo enseña algo) → registrar
las decisiones en `docs/DECISIONS.md` → `mvp-to-specs` → diseño técnico y código, fuera de este repo.

Cada skill guarda su avance en su archivo: si una sesión se corta, se invoca de nuevo y ofrece retomar.

## Versiones

Cada versión se publica con un tag `vX.Y.Z`. Los proyectos se fijan a un tag; para actualizar, se cambia
el tag en `rulesync.jsonc` y se corre `npx rulesync install --update`.

Autor: JP (asistido por Claude:claude-opus-5-5).
