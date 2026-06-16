# TAYNI for Visual Studio Code

Syntax highlighting for [TAYNI](https://github.com/TAYNI/TAYNI) - A graph-based language optimized for AI code generation.

## Features

- Syntax highlighting for `.tayni` files
- Comment toggling with `--`
- Bracket matching

## Example

```TAYNI
-- Hello World in TAYNI
.msg: "Hello from TAYNI!\n"
.len: 20
.out: PRT .msg .len
```

## Highlighted Elements

- **Comments**: `-- comment`
- **Nodes**: `.identifier:`
- **References**: `.identifier`
- **Strings**: `"text"`
- **Numbers**: `42`, `-3.14`
- **Operators**: `ADD`, `SUB`, `MUL`, `PRT`, `HTTP.GET`, etc.
- **Capabilities**: `REQUIRES { http, json }`
- **Flow**: `>`, `>>`

## Installation

Search for "TAYNI" in the VS Code Extensions marketplace, or:

```bash
code --install-extension TAYNI.TAYNI
```

## About TAYNI

TAYNI is a graph-based programming language designed for AI code generation:

- **Tiny executables**: Hello World = 145 bytes (Linux)
- **Zero dependencies**: Direct PE/ELF/Mach-O emission
- **Token-efficient**: Minimal syntax for AI systems
- **DOI**: [10.5281/zenodo.20695531](https://doi.org/10.5281/zenodo.20695531)

## Links

- [GitHub Repository](https://github.com/TAYNI/TAYNI)
- [Documentation](https://github.com/TAYNI/TAYNI/tree/main/docs)
- [MCP Server](https://github.com/TAYNI/TAYNI) (for AI agents)

## License

MIT
