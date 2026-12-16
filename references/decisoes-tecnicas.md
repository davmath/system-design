# Decisões técnicas por domínio

Consulte os blocos relevantes ao problema. Cada bloco indica o que pode alterar uma escolha ou tornar um fluxo implementável.

## Dados, cache e concorrência

- **SQL e NoSQL.** Comece pelos padrões de acesso, pelas invariantes e pela unidade de consistência. Identifique quem é dono dos dados, quais consultas e escritas dominam e o que exige transação, índice ou particionamento. Compare modelos só onde afetarem essas necessidades. Em nível de implementação, indique chaves, índices, transações e a estratégia de migração quando relevantes.
- **Cache.** Identifique o dado que pode ficar defasado e por quanto tempo. Defina fonte de verdade, chave, expiração ou invalidação e comportamento no cache miss. Verifique avalanche de misses e isolamento entre usuários ou tenants se o desenho depender dessas propriedades.
- **Concorrência e paralelismo.** Mostre o que executa em paralelo, a unidade de ordenação e onde o paralelismo precisa de limite. Para escritas concorrentes, explicite a invariante e como ela é mantida, por exemplo com uma restrição única, transação, controle por versão ou processamento serial por chave. Avalie contenção, saturação e comportamento em conflito.

## APIs, filas e eventos

- **API.** Para um design de API, especifique as operações relevantes, formatos, erros, autenticação e autorização, escopo de idempotência e limites. Considere paginação, versionamento e compatibilidade quando afetarem consumidores. Mostre sequências quando a ordem de validações, escritas ou efeitos externos for importante.
- **Filas e arquitetura orientada a eventos.** Distinga comando a um consumidor de evento sobre um fato. Identifique produtor, consumidores e ownership do contrato. Defina garantias viáveis de entrega e ordenação, unidade de partição, concorrência e política de backpressure. Explique confirmação, retentativas, deduplicação, mensagens que falham repetidamente e replay conforme o risco do fluxo.
- **Publicação e efeitos externos.** Se uma mudança de estado e a emissão de um evento precisarem permanecer coerentes, mostre a fronteira transacional e o que ocorre entre commit, publicação e processamento. Considere outbox, CDC ou reconciliação quando resolverem essa lacuna. Verifique os efeitos de reprocessar depois de falhas parciais.

## Acesso, rede e infraestrutura

- **Rede e gateway.** Mostre fronteiras de rede e confiança, pontos de entrada e saída e componentes expostos. Explique onde ficam roteamento, terminação TLS, políticas de tráfego e rate limiting quando forem relevantes. Indique protocolo e direção nas conexões em que isso altere o desenho.
- **Identidade.** Diferencie autenticação do usuário, identidade de workloads e autorização sobre recursos. Indique onde identidade e permissões são verificadas, como o contexto cruza fronteiras e como se isola cada tenant quando aplicável. Inclua gestão de segredos ou renovação de credenciais se forem determinantes.
- **Escala e deploy.** Identifique a unidade de deploy e de escala, dependências com estado e o gargalo que pode limitar o ganho. Ao estimar capacidade, use grandezas coerentes, como taxa de pico, tamanho de mensagens e tempo de serviço. Inclua estratégia de rollout, rollback e compatibilidade entre versões quando uma atualização puder afetar o fluxo. Em migrações, mostre como validar a mudança antes do corte e como reverter quando possível.
- **Resiliência e observabilidade.** Para cada falha relevante, explique como detectar, conter e recuperar, incluindo degradação visível e consequências sobre integridade ou disponibilidade. Relacione SLIs, filas acumuladas, tracing, backups e recuperação a riscos concretos. Use RTO ou RPO quando o requisito de restauração fizer parte da decisão.

## Estilo arquitetural e padrões

- **Monólito, monólito modular ou microsserviços.** Use limites de domínio, propriedade de dados, tamanho e autonomia das equipes, necessidade de deploy independente e carga para decidir onde separar responsabilidades. Considere a consistência entre módulos e o custo de operar separadamente quando uma fronteira virar uma chamada remota.
- **Padrões.** Associe cada padrão ao problema que ele resolve e ao custo que introduz. Um circuito de proteção depende de uma estratégia de degradação. Uma saga depende de compensações possíveis. CQRS depende de requisitos de leitura e escrita que justifiquem representações e sincronização distintas.
