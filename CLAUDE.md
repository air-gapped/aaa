# aaa

`docs/SPEC.md` is the build contract: command grammar, captured fields,
list layout, JSON shapes, exit codes. Read it before changing any of
those, and update it in the same change.

Done for any change includes a size limit on untrusted input (with a test), a
fuzz target for every parser, decoder or sanitizer (`make fuzz`), and a
mutation pass (`make mutants`); don't wait to be asked.
