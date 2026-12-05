# Motor REH refatorado (Desafio 1)

## Antes

Toda a orquestração vivia em `engine/processor.py` (~290 linhas), com instanciação direta de `RehRetriever` e chamadas estáticas ao `llm_client`.

## Depois

| Módulo | Responsabilidade |
| --- | --- |
| `reh_engine.py` | Orquestração; recebe portas no `__init__` |
| `ports/` | Contratos `RehKnowledgePort`, `LlmGenerationPort` |
| `adapters/llm_adapter.py` | LLM via variáveis de ambiente |
| `composition.py` | Único ponto que instancia adaptadores concretos |
| `safety_guards.py` | Jailbreak e handoffs |
| `fallback_ladder.py` | L1 / L2 / L3 |
| `corridor_responses.py` | Respostas a partir de corredor indexado |
| `processor.py` | Façade compatível com imports antigos |

Decisões registradas em [`../docs/adr/`](../docs/adr/).