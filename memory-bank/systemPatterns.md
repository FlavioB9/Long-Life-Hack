# System Patterns

> Architettura e decisioni tecniche. Da compilare all'evento.

## Architettura
_TBD (diagramma testuale dei componenti)._

## Decisioni (ADR leggeri)
| # | Decisione | Alternative | Motivo |
|---|---|---|---|
| 1 | | | |

## Pattern di conformità trasversali
- **Guardrail AI** (se si usa un LLM): system prompt che vieta diagnosi, consigli su farmaci e brand. Aggiunge sempre il rimando a medico, farmacista o SSN e il 112 per le emergenze. Prevede un filtro sull'output.
- **Componente "Chiedi al professionista / 112"** sempre visibile.
- **Dati**: solo seed sintetici, con le fonti ufficiali citate nell'interfaccia.
