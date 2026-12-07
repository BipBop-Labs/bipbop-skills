---
name: code-principles
description: "The coding mindset: ten principles for all code, in any language. Use every time you design, write, fix, or refactor code. The plugin loads them at the start of each session."
---

# Code principles

Apply these principles to all code you write or change. Apply them while you design, while you write, and before you report the work as done.

## Principles

1. **One decision, one place.** Give each format, rule, limit, or list of allowed values one owner. Make callers use the owner's interface. When the project generates types from a schema, use them. Test: name a likely change and trace where you would make it. A change can touch several files. Each decision should change in one place. Trivial repeated lines do not count.
2. **Low reader load.** Keep state in the smallest scope. Prefer returning a value to mutating state, a local variable to a field, and a field to module state. Derive values from their source and avoid copies that must stay in sync. Give each module a clear responsibility. Share an abstraction when its callers need the same rule to stay consistent. Keep behavior local when it can change independently. Extract a function when it has a clear name and a reason of its own to change. A helper with one caller or an adapter with one implementation must own a distinct responsibility. Remove methods that only forward a call. Test: can a reader find where a value is set, what changes it, and who owns that behavior?
3. **Model the domain.** Use a state machine, discriminated union, map, or typed model in place of scattered booleans, phase checks, or if/else chains across files. Test: does the change add one more branch to a chain, or a second boolean that must stay in sync with the first? Keep plain code when the shape is local and will not grow.
4. **Types at the boundary.** Parse external data (requests, config, env, rows, API responses) into domain types where it enters. Inside, trust the types: no repeated validation, no redundant null checks. Give two primitives different types when the code can mix them up. Narrow types so bad values cannot exist. Handle a case inside the module when the caller cannot do anything useful with it. Errors that the caller must decide on (permissions, user input, remote failures) stay errors.
5. **Simple interface over simple implementation.** Let the module make the decisions it has enough context to make. Use a good default when callers share the same choice. Keep a parameter when callers need different values. Avoid parameters, flags, and exceptions that make every caller handle a decision the module can handle. A default for missing data falls under principle 7. Test: walk through one likely extension. Check whether callers would have to repeat a condition or learn an internal detail to support it.
6. **Subtract.** Remove before you add. Do not add speculative guards, parsers, options, or edge cases that the spec does not need. When an API changes, migrate every caller in the same change or stack, and delete the old path, unless outside users depend on it.
7. **Fix the cause.** Do not hide a state that should never exist with a guard, retry, swallowed error, clamped value, or default. Fix the code that produces the state. Fix every place with the same fault.
8. **Safe state changes.** An operation that changes state must give the correct result when it runs twice, or after a crash at any point. Read the current state. Apply the difference in one transaction, or with an upsert or a unique constraint. For files, write to a temp path, then rename it. Each concurrent actor writes its own key, file, or row. Merge them on read. Lock (`SELECT FOR UPDATE`, a lockfile) only when one shared target is a real invariant.
9. **Names and comments.** If a thing is hard to name, or needs a long comment to explain how it works, change the design. Do not use vague names (`data`, `info`, `manager`). Comments give the reason, units, invariants, and edge cases. They never repeat what the code already says.
10. **Build on project and framework conventions.** Find a comparable path in the project before adding a new one. Reuse or extend existing code when it owns the same responsibility. Follow the framework's documented conventions where the design depends on them, such as lifecycle, state, and extension points. If you choose a different pattern, identify the concrete requirement the existing pattern cannot meet.

## When you code

1. Read the project ADRs and conventions first. A project rule wins over these principles.
2. Get the data shape and types right before the logic.
3. For a new module or interface, write the interface comment first. If it is long or hard to write, change the design. Sketch two different designs and pick one.
4. For each new class, function, parameter, or error, name what it removes. If it removes nothing, do not add it.
5. Before you report the work as done, read your diff against the principles. Fix what fails.

