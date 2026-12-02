---
title: FLOX-GENERATIONS-HISTORY
section: 1
header: "Flox User Manuals"
...

# NAME

flox-generations-history - Show the change log for the current environment

# SYNOPSIS

```text
flox [<general-options>] generations history
     [-d=<path> | -r=<owner/name>]
     [-u]
     [--json]
     [--no-pager]
```

# DESCRIPTION

Show the change log for the current environment.

For environments pushed to FloxHub, every modification to the environment
creates a new generation of the environment.
It's also possible to change the current generation by using
`flox generations switch` or `flox generations rollback`.

`flox generations history` prints what generation has been the current
generation over time.

History timestamps use UTC and retain fractional seconds for newly recorded
operations. Existing entries keep their original precision. The first operation
that writes history saves the shared generation metadata in version 3. Upgrade
Flox on every client and the FloxHub service before using this writer with a
shared environment. Earlier clients cannot read the new metadata.

# OPTIONS


`--json`
:   Render generations as JSON with RFC 3339 timestamp strings. **Attention:** the output is not guaranteed to be stable.

`--no-pager`
:   Explicitly disable paged output

```{.include}
./include/environment-options.md
./include/upstream-option.md
./include/general-options.md
```

# SEE ALSO
[`flox-generations-list(1)`](./flox-generations-list.md),
[`flox-generations-rollback(1)`](./flox-generations-rollback.md),
[`flox-generations-switch(1)`](./flox-generations-switch.md)
