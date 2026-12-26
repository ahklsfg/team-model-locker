# Architecture

| File | Content |
|---|---|
| [api-contract.md](api-contract.md) | Endpoints, data model, artifact lifecycle, configuration variables |
| [architecture.py](architecture.py) + [architecture.png](architecture.png) | As-deployed AWS diagram (diagrams-as-code) |
| [architecture-bonus.py](architecture-bonus.py) + [architecture-bonus.png](architecture-bonus.png) | MCP server and agent |
| [workflows.md](workflows.md) | Both workflows traced through identity, network, containers and storage |

## Rules for diagrams

- Keep the editable source next to the exported PNG (`pip install diagrams` + Graphviz, then `python architecture.py`).
- Draw planned or not-deployed resources with dashed outlines, and say so in the legend.
- Label the data flows: HTTPS 443, SSH 22 from allow-listed `/32` addresses, internal Compose network, presigned PUT and GET.
