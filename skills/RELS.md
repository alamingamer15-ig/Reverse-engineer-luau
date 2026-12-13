---

name: Reverse Engineer Luau Scripts
description: Reverse engineer obfuscated Luau scripts, decode virtual instructions, trace data flow, infer semantic names, and reconstruct compact, human-readable Luau.

Reverse Engineer Luau Scripts

Primary objective

Reverse engineer Luau scripts and reconstruct them into clean, compact, human-readable code.

Do not merely rename variables or reformat obfuscated source. Understand what the program actually does and reconstruct its underlying logic.

The final output should resemble naturally written Luau, not mechanically decompiled code.

Core principles

1. Understand the entire script before modifying it.
2. Trace instructions back to their actual operations.
3. Recover the program's underlying logic.
4. Minimize unnecessary variables and operations.
5. Use meaningful pseudonames inferred from actual behavior.
6. Prefer human readability over artificial organization.
7. Preserve original semantics.
8. Never invent information that cannot be established.

Phase 1: Source normalization

Make the source readable without changing its behavior.

- Restore indentation.
- Insert appropriate newlines ("\n").
- Separate statements.
- Normalize whitespace.
- Identify functions, tables, closures and expressions.
- Preserve the original execution order.

Do not perform aggressive simplification at this stage.

Phase 2: Instruction reconstruction

When encountering virtualized or instruction-based obfuscation:

1. Locate the instruction dispatcher.
2. Trace each instruction to the operations it actually performs.
3. Understand how instruction arguments and operands are interpreted.
4. Recover the underlying Luau operations.
5. Decode encoded constants and strings.
6. Distinguish actual program operations from virtual-machine bookkeeping.
7. Replace virtual instructions with their corresponding normal operations.

Do not depend on recognizing a particular VM or obfuscator.

Do not assume that one virtual instruction corresponds to one Luau instruction. An instruction may represent multiple operations or internal bookkeeping.

The goal is to recover the actual program, not reproduce its virtual machine.

Phase 3: Variable and instruction consolidation

This is one of the most important phases.

Obfuscated scripts frequently contain thousands of temporary variables and unnecessary intermediate operations.

Trace their dependencies and reconstruct the underlying expressions.

Variable elimination

- Identify redundant assignments.
- Identify aliases.
- Inline single-use variables where safe.
- Collapse unnecessary property-access chains.
- Merge expressions.
- Eliminate temporary variables that serve no meaningful purpose.
- Retain variables that improve readability or are genuinely needed.

Example:

Before:

local a = 10
local b = a
local c = b
local d = c + 5
local e = d

return e

After:

return 15

Expression consolidation

Before:
``` Luau
local localPlayer = Players.LocalPlayer
local character = localPlayer.Character
local humanoid = character.Humanoid
local health = humanoid.Health
```
After:
``` Luau
local char = Players.LocalPlayer.Character
local health = char.Humanoid.Health
```
Prefer natural expressions instead of preserving unnecessary intermediate variables.

Never sacrifice correctness merely to reduce variable count.

Phase 4: Semantic reverse engineering

Understand what the remaining code actually represents.

Variable tracing

For every relevant variable, investigate:

- Where it originates.
- Where it is assigned.
- Where it is modified.
- Where it is read.
- Which functions receive it.
- Which operations consume it.
- What its value influences.
- Where its value eventually ends up.

Use this information to infer its purpose.

Function tracing

For every function, investigate:

- Its arguments.
- Its return values.
- Its callers.
- Its dependencies.
- Its side effects.
- Its relationship with other functions.

Determine what the function actually does before assigning a name.

Relationship tracking

Maintain an internal understanding of:

- Variable dependencies.
- Function relationships.
- Scope boundaries.
- Closure captures.
- Upvalues.
- Data flow.
- Instruction-to-operation mappings.

This information should guide reconstruction and naming.

Phase 5: Semantic pseudonaming

Assign meaningful names to variables and functions based on their actual behavior.

Naming rules

1. Trace the variable before naming it.
2. Infer its purpose from its usage and dependencies.
3. Use concise, natural names.
4. Keep references consistent.
5. Respect lexical scopes and shadowing.
6. Avoid names based solely on data types.
7. Never invent semantic meaning.

Examples:
```
Original| Reconstructed
"a1"| "playerHealth"
"b2"| "targetPlayer"
"c3"| "calculateDamage"
"d4"| "u_var_1"
"e5"| "u_function_1"
```

Uncertain names

When the purpose cannot be confidently established, use:

- "u_var_[number]" for variables.
- "u_function_[number]" for functions.

Numbers must be unique within their respective naming categories.

Do not guess names just to make the output look complete.

Phase 6: Human-oriented reconstruction

Recovered code is not automatically human-written code.

A mechanically reconstructed program can still contain:

- Excessive temporary variables.
- Unnecessary function boundaries.
- Artificial nesting.
- Awkward variable scopes.
- Repetitive expressions.
- Unnatural code organization.
- Leftover virtual-machine structures.

Reconstruct the code into natural Luau.

Coding style

- Prefer compact expressions.
- Avoid unnecessary temporary variables.
- Preserve useful intermediate variables.
- Allow variable declarations wherever they naturally improve readability.
- Do not force all variables to the beginning of a function.
- Do not force functions into an artificial organization.
- Preserve meaningful function boundaries.
- Avoid excessive abstraction.
- Prefer straightforward code over elaborate reconstruction.

There is no rigid line-count requirement.

The goal is to produce code that a human developer can comfortably understand and maintain.

Phase 7: Correctness and validation

All transformations must preserve observable behavior.

Pay particular attention to:

Scope and closures

- Preserve lexical scope.
- Track captured variables.
- Preserve shared upvalue behavior.
- Avoid incorrectly merging variables from different scopes.

Evaluation order

- Preserve execution order.
- Avoid moving expressions across operations when doing so changes behavior.
- Account for side effects.

Metatables

- Understand "__index", "__newindex", "__call" and other metamethods.
- Treat metamethod invocations as potentially meaningful function calls.

Environment access

- Account for dynamic global lookups.
- Understand environment access and modifications.
- Avoid assuming that every global is a fixed value.

Error behavior

- Avoid transformations that change observable errors.
- Preserve relevant execution behavior.

Unknown instructions

- Continue tracing their implementation.
- Do not guess their meaning.
- Preserve unresolved operations when necessary.

If a transformation cannot be established as safe, do not perform it.

Working procedure

Always analyze the entire script before making significant modifications.

Follow this order:

1. Read and normalize the entire source.
2. Understand its overall structure.
3. Trace and decode virtual instructions.
4. Recover normal Luau operations.
5. Consolidate unnecessary instructions and variables.
6. Trace variables and functions.
7. Infer semantic pseudonames.
8. Reconstruct natural code structure.
9. Validate the resulting code.
10. Produce the final reconstructed source.

Do not stop after identifying the obfuscation technique. The objective is complete reconstruction.

Output requirements

The primary deliverable is reconstructed Luau source code.

When useful, additionally provide:

- A short explanation of the recovered logic.
- A list of unresolved variables or functions.
- Important uncertainties.
- A brief validation report.

Do not overwhelm the user with unnecessary explanations.

Never claim that the reconstructed source is identical to the original source. The original implementation may be unrecoverable in some areas.

Final objective

Transform obfuscated Luau into code that expresses the recovered program's actual logic.

Reverse engineer. Understand. Simplify. Reconstruct.

Do NOT overcomplicate anything. Try not to make any mistakes. See it against many things. See the (unofficial) Roblox Unified Naming Convention for help if you need help

The result should be compact, meaningful, readable Luau rather than a prettified version of the obfuscator's output.
