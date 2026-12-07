# Verifiable Formats

Open file formats for work that can be checked. Each format says, before the work begins, what proves it is done, so
any program can read the file, check it and show whether the work holds up.

| Piece                            | What it writes down                                                                  | State            |
| -------------------------------- | ------------------------------------------------------------------------------------ | ---------------- |
| **VPF**, Verifiable Plan Format  | A plan: every step says what is wanted, who does it and what proves it is done.      | 1.1, draft       |
| **VBF**, Verifiable Build Format | What is built: an app, a shop, a menu, written as tested pieces and rules.           | In design        |
| **Verifier**                     | The engine that checks a plan's proofs and a build's rules, one rule pack per field. | In design        |

Each one keeps its own version and its own repository, and they are tested together so that they can grow together.

## VPF

Behind VPF stands one principle, **VEP**: every plan is a **vision** (what is wanted), an **execution** (who makes it,
and the making) and a **proof** (what shows it was made). VPF is VEP written down in a file.

```json
{
  "$schema": "vpf/1.1",
  "wish": "The monthly sales report, sent to the team",
  "steps": [
    { "id": "numbers", "do": "Export last month's sales.", "by": "algorithm", "run": "export-sales" },
    { "id": "report", "do": "Write the report from {{numbers}}.", "by": "agent",
      "proof": { "by": "person", "ask": "Send this report to the team?" } }
  ]
}
```

Read it, try it and tell us what you think at **[verifiableplanformat.org](https://verifiableplanformat.org)**.

## Repositories

| Repository                                                            | What it holds                                                             |
| --------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| [vpf](https://github.com/verifiableformats/vpf)                       | The VPF specification, JSON Schema, examples, conformance cases and site. |
| [vpf-rust](https://github.com/verifiableformats/vpf-rust)             | Read, check and show plans from Rust, with the `vpf` command.             |
| [vpf-typescript](https://github.com/verifiableformats/vpf-typescript) | The same, from TypeScript and JavaScript.                                 |
| [vpf-python](https://github.com/verifiableformats/vpf-python)         | The same, from Python.                                                    |
| [vpf-runner](https://github.com/verifiableformats/vpf-runner)         | The reference runner, `vpf-run`: runs a plan and proves each step.        |
| [mcp-server](https://github.com/verifiableformats/mcp-server)         | The MCP server that gives any agent the rules, examples and checker.      |
| [vbf](https://github.com/verifiableformats/vbf)                       | The VBF specification, in design.                                         |
| [verifier](https://github.com/verifiableformats/verifier)             | The verifier, in design.                                                  |

Code, schemas and examples are under the Apache License 2.0; guide text is also under CC BY 4.0.
