# Reverse Engineer Luau Scripts

A single-file AI skill for reverse engineering obfuscated Luau and reconstructing it as compact, readable, human-oriented source code.

Instead of stopping at formatting or renaming variables, the skill guides an AI through the program's structure, virtual instructions, data flow, closures, and side effects so it can recover what the script actually does.

## What it does

The skill provides a structured workflow for:

- **Normalizing source** — restore readable formatting without changing execution order.
- **Reconstructing virtual instructions** — trace VM handlers and operands back to the operations they implement, without depending on a specific obfuscator.
- **Consolidating code** — collapse redundant assignments, aliases, temporary variables, and instruction chains when it is safe.
- **Tracing data flow** — follow variables, functions, callers, mutations, return values, and side effects.
- **Inferring semantic names** — replace meaningless identifiers with names based on demonstrated behavior, while marking uncertain names as `u_var_N` or `u_function_N`.
- **Using the unofficial Roblox Unified Naming Convention (UNC)** — consult it as a naming reference when identifying Roblox-related APIs and terminology.
- **Rebuilding natural Luau** — remove unnecessary VM structure and produce code that a developer can understand and maintain.
- **Preserving behavior** — account for scopes, closures, upvalues, evaluation order, metamethods, dynamic environments, and observable errors.

The objective is not to reproduce the original formatting or pretend that lost source information can always be recovered. It is to reconstruct the program's actual logic while clearly preserving uncertainty.

## Repository contents

This repository intentionally keeps the skill simple:

```text
.
└── skills/
    └── RELS.md
```

The complete skill is in **[`skills/RELS.md`](skills/RELS.md)**. The skill itself is one Markdown file; there is no separate runtime, package, or build step.

## Using the skill

1. Open [`skills/RELS.md`](skills/RELS.md).
2. Copy the complete file into the skill or instruction location supported by your AI coding assistant.
3. Ask the assistant to analyze a Luau script and follow the skill's full reconstruction workflow.
4. Review the reconstructed output and any stated uncertainties before relying on it.

The exact installation location depends on the assistant or agent you use. This repository does not currently provide an installer or a dedicated command-line application.

## Recommended testing

Do not judge a reconstruction only by whether it looks clean.

Use scripts with different structures and compare the original behavior with the recovered version in a controlled test environment. Useful test cases include:

- Nested functions and closures
- Shared captured variables and upvalues
- Tables and nested property access
- Branches, loops, and early returns
- Encoded constants and strings
- Virtualized instruction dispatchers
- Metatables and metamethods
- Event-driven GUI code and callback connections
- Side effects and evaluation-order-sensitive expressions

Check both the readable output and its behavior. A plausible-looking reconstruction can still be wrong.

## Safety and responsible use

Use the skill for code you own, are authorized to inspect, or are otherwise permitted to analyze.

Treat unfamiliar obfuscated code as untrusted. Prefer static analysis first, and do not run unknown scripts in your main Roblox session or against accounts and data you care about. If runtime validation is necessary, use an isolated test environment with no sensitive credentials or access.

The skill is intended for understanding and auditing code, including identifying behavior that may be unwanted or unsafe. It does not make an unknown script safe to execute.

## Limitations

- Exact original variable names, comments, and formatting may not be recoverable.
- Some obfuscation schemes depend on runtime behavior or environment-specific features that static analysis cannot fully resolve.
- A reconstructed script may contain explicitly marked unknowns where evidence is insufficient.
- Semantic equivalence must be tested; the skill's instructions alone cannot guarantee a correct result.

## Contributing

Suggestions, test cases, and improvements to the reconstruction workflow are welcome. When reporting an issue, include a small reproducible example where possible, describe the expected behavior, and explain what the current instructions get wrong or leave unclear.

## License

See the repository's [LICENSE](LICENSE) file for the applicable license terms.

---

**Reverse engineer. Understand. Simplify. Reconstruct.**
