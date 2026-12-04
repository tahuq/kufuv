# kufuv design notes

These design notes explain why kufuv keeps its id unique report sorted, small and free of runtime dependencies.

Goal: id unique for XML documents. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Whitespace between elements may or may not be significant, so this case is handled explicitly.
