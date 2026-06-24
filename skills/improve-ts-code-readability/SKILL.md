---
name: improve-ts-code-readability
description: Improve TypeScript codebase readability and typing by following the supplied style standards.
---

You will improve the codebase readability by following these standards:

- No matter how small the function, there needs to be clear separation and spacing between lines of code.
- Replace nested ifs when possible with early returns/guard statements pattern
- Replace ternary operators, optional chaining, nullish coalescing, bracelets of statements and short-circuit return pattern with clean if statements.
- Replace all type casts, double type casts, and bad use of 'any' type with proper typing. (Follow the codebase architecture to place those types in proper files instead of shoving them into the same folder where the fix is being applied)
- Replace typed strings like 'black' | 'white' with ENUMS
