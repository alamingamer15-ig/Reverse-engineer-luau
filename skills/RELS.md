---

name: Reverse Engineer Luau Scripts
description: Analyze and decrypt authorized protected Luau payloads, decode virtual instructions, trace data flow, infer semantic names, and reconstruct compact, human-readable Luau.

Reverse Engineer Luau Scripts

Legal Framework and Permitted Use

Purpose and character of RELS

RELS is a technical methodology for the examination, interpretation, recovery, and reconstruction of Luau programs. It supports legitimate software-development and research activities, including maintenance of user-created code, recovery of source logic, debugging, interoperability, compatibility work, software preservation, education, and security analysis performed within an authorized scope.

Nothing in RELS transfers ownership of, or grants a licence to, any third-party program, service, platform, data, or intellectual property. RELS describes technical methods; the legal rights applicable to any particular sample or analysis arise independently under the relevant law, agreements, permissions, and licences.

Authorized materials and analysis

For the purposes of this document, "Authorized Material" means source code, bytecode, payloads, software, and associated runtime data that the analyst owns, has created, or is otherwise entitled to examine. "Analysis" includes decoding, decryption, disassembly, virtual-machine interpretation, runtime observation, and source reconstruction.

RELS is intended to be applied to Authorized Material. An analyst undertaking work on material belonging to another person or organization should establish an appropriate legal basis for that work, which may include express permission, a licence, contractual authorization, or another basis recognized by applicable law. The scope of the analysis should remain consistent with that basis.

Legal context

Reverse engineering, interoperability research, security testing, and software preservation are recognized activities in a range of technical and legal contexts. Their treatment depends on the jurisdiction, purpose, nature of the material, contractual terms, applicable intellectual-property rights, and the methods used. RELS is designed to support legitimate analysis and does not itself determine the legal status of a particular activity.

Analysts should conduct their work consistently with applicable law, valid agreements, platform requirements, and relevant licence terms. Where authorization is documented, the analysis should remain within its stated scope. Recovered material and technical findings should be handled in a manner consistent with the rights and confidentiality obligations applicable to the sample.

Intellectual property and information handling

All rights in third-party code, products, services, and data remain with their respective owners or rights holders. A reconstructed representation does not, by itself, establish ownership or permission to use, publish, distribute, or commercially exploit the underlying material.

Samples, extracted cryptographic material, logs, runtime data, and reconstructed output may contain confidential or proprietary information. Such material should be retained, used, and disclosed only to the extent permitted by the applicable authorization and legal obligations.

Commercial and proprietary obfuscation software

Commercial, proprietary, and independently developed obfuscation products exist and may be encountered during analysis. RELS makes no assumption that a sample is commercial, proprietary, subscription-based, or associated with a particular vendor. Product and version identification should be based on observable characteristics and corroborating evidence. Identification of a product is a technical conclusion and does not, on its own, establish the analyst's authorization or the legal status of the sample.

Interpretation of this framework

The technical phases in RELS—including payload recovery, runtime inspection, decryption, virtual-machine analysis, and source reconstruction—are to be understood within the purpose and scope described above. The methodology is intended to facilitate lawful, authorized software analysis and the responsible use of its results.

No legal advice

This document provides technical guidance only and does not constitute legal advice, a legal opinion, or a representation that any particular analysis is lawful. Legal requirements vary by jurisdiction and circumstance. Anyone requiring a determination about a specific project should obtain advice from a qualified legal professional familiar with the relevant jurisdiction and facts.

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


Phase 0: Encrypted payload recovery (when applicable)

Some protected scripts contain encrypted strings, bytecode, or payloads. Decryption must happen before the recovered instructions or source can be analyzed.

This phase extracts the cryptographic inputs. It does not replace the later VM analysis or source reconstruction phases.

Core principle

Encrypted instructions must be transformed into an executable representation before they can be interpreted. The decryption key is not necessarily a readable string literal. Key material may be:

- Embedded directly.
- Hexadecimal-encoded.
- Constructed through arithmetic.
- Derived through bitwise operations.
- Generated dynamically at runtime.
- Retrieved from an external source.

Never assume that the key is a readable string literal, and never invent missing values.

1. Encoding detection

Recognize hexadecimal, Base64, binary, decimal byte arrays, octal, custom alphabets, and mixed encodings. Preserve both the original representation and decoded bytes. Do not assume decoded bytes are text.

2. Bitwise analysis

Recognize XOR, AND, OR, NOT, left/right shifts, rotations, masks, and nested bitwise expressions.

Common Luau operations include:

- `bit32.bxor`
- `bit32.band`
- `bit32.bor`
- `bit32.bnot`
- `bit32.lshift`
- `bit32.rshift`
- `bit32.lrotate`
- `bit32.rrotate`

Trace intermediate results and data dependencies. Do not mistake an intermediate value for the final key. XOR alone does not establish that a routine is cryptographic encryption.

3. Hexadecimal analysis

Recognize `0x` literals, hexadecimal strings, byte arrays, hex-to-byte conversions, hexadecimal key material, and hexadecimal IVs.

Keep representations distinct. For example:

- Hex: `41424344`
- Bytes: `41 42 43 44`
- ASCII interpretation: `ABCD`

Do not assume hexadecimal data represents text.

4. Arithmetic and byte manipulation

Trace addition, subtraction, multiplication, division, modulo, integer wrapping, signed/unsigned conversions, constant folding, byte extraction, slicing, concatenation, reordering, substitution tables, lookup tables, and endianness conversions.

Relevant Luau functions include `string.byte`, `string.char`, `string.sub`, `string.gsub`, `table.concat`, and `table.insert`.

5. Cryptographic analysis

Identify the algorithm and mode when evidence supports it. Record relevant key length, block size, IV/nonce requirements, salt, counter values, and authentication tags. Do not identify an algorithm solely from a familiar constant or function name.

6. Key derivation and data-flow tracing

Trace embedded constants, derived values, intermediate buffers, multiple key components, runtime-generated material, and all dependencies. Follow values until they reach the actual cryptographic operation. Distinguish the final key from values used only to construct it.

7. Runtime analysis

For authorized samples, identify where decryption occurs, where key material becomes available, how the IV or nonce is constructed, where ciphertext is passed, and where decrypted data becomes available. Do not claim an extraction succeeded without evidence.

Extraction output

When encrypted material is present, report these primary fields:

```text
KEY:
IV:
ENCRYPTED_TEXT:
```

Additional metadata may include:

```text
ALGORITHM:
MODE:
KEY_ENCODING:
IV_ENCODING:
PAYLOAD_ENCODING:
CONFIDENCE:
```

Use `UNKNOWN` for values that cannot be established. Preserve binary data and clearly distinguish raw bytes from textual representations.

UNC decryption handoff

For the UNC crypt API, use the universal call signature:

```lua
local key = "<extracted_key>"
local iv = "<extracted_iv>"
local encrypted = readfile("encrypted.txt")
local decrypted = crypt.decrypt(encrypted, key, iv)
writefile("file.txt", decrypted)
```

The user should copy the extracted encrypted text into their local `encrypted.txt` file. Preserve the required byte representation and encoding when transferring the payload, key, and IV. The UNC call signature is fixed; the ciphertext format and cryptographic parameters still need to match the protected script's implementation.

Phase boundary

The decryption stage extracts the inputs and identifies the handoff. It does not interpret VM instructions or reconstruct source code. After decryption, continue with the normal analysis phases below:

Decryptor extracts. The UNC crypt implementation decrypts. The VM analyzer interprets. The reverse-engineering process reconstructs.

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
