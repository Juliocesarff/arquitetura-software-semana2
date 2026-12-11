[README.md](https://github.com/user-attachments/files/36236970/README.md)
# Semana 02 — Estilos arquiteturais e estudo de caso

## 1. Contexto e requisitos

| Sistema fictício | Cenário | Requisitos críticos |
|---|---|---|
| Vitrine Web | Varejista com campanhas e equipes de catálogo e checkout | Escala elástica em picos, isolamento de falhas e consistência eventual do índice de busca. A reserva de estoque exige controle de concorrência. |
| Banco Aurora | Aplicativo de varejo com saldo, transferências e extratos | Transações ACID, autenticação forte, autorização por conta e trilha de auditoria. |
| Arena Sprint | Partidas de ação de até oito jogadores | Latência baixa, sincronização frequente e recuperação de estado após reconexão. |

## 2. Decisões e justificativas

**Vitrine Web — microserviços.** Catálogo, estoque e checkout têm cargas e ciclos de evolução distintos. Serviços com dados próprios permitem escalar buscas e publicar catálogos de forma independente. Eventos atualizam o índice e o checkout só confirma após a reserva e autorização. A decisão assume equipes capazes de manter rastreamento distribuído, alertas, contratos e reconciliação. Separar serviços aumenta a complexidade de rede e a consistência entre domínios exige compensações.

**Banco Aurora — monólito modular.** Identidade, transferências, razão e extratos têm interfaces internas definidas. Uma transação no banco relacional aplica débito, crédito e registro de auditoria juntos. Isso reduz o esforço de conciliar estados em uma equipe pequena. Há um único ciclo de implantação e a camada de dados limita a escala de escrita. Operações repetidas usam chave de idempotência.

**Arena Sprint — cliente-servidor autoritativo.** O servidor regional valida comandos e publica snapshots aos clientes por WebSocket seguro. A autoridade central mantém as regras iguais para todos. Partidas independentes permitem adicionar servidores por região. O custo inclui infraestrutura regional e tratamento de reconexão. O protocolo ordenado pode acumular atraso sob perda de pacotes, ponto a medir antes de confirmar a escolha de transporte.

## 3. Apresentação e diagrama

- [Slides de apoio](slides/estilos-arquiteturais.pdf)

![Comunicação do jogo](diagramas/arena.png)

## 4. Reflexão

Cada estilo otimiza parte do problema e cria obrigações operacionais. Uma equipe pequena com prazo curto consegue manter o banco modular com uma implantação e uma transação local. À medida que o varejo ganha equipes autônomas e campanhas com tráfego desigual, o investimento em observabilidade e operação distribuída pode se justificar. O orçamento, a capacidade da equipe e o prazo de mercado determinam quais custos podem ser assumidos em cada fase.
