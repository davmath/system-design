---
name: system-design
description: Create, document, or compare software architecture and system designs from repositories, code, plans, specs, or brief descriptions. Use for system context, service boundaries, infrastructure and deployment, component and data flows, or detailed API, data, and concurrency design.
---

# System design

Produza um desenho arquitetural que ajude o público a entender como o sistema funciona ou a tomar as decisões do pedido. Use o idioma da conversa, salvo quando o usuário ou a documentação de destino indicar outro.

## Defina escopo e profundidade

- Siga a intenção do pedido. Documente o estado atual, proponha o estado futuro ou compare os dois. Em uma comparação, identifique o estado de cada visão e explique as mudanças de fronteiras, responsabilidades e fluxos.
- Respeite o nível solicitado. Quando ele estiver em aberto, adapte ao objetivo, ao público e às fontes. Combine níveis quando uma visão geral ajudar a localizar o detalhe decisivo.
- Em **alto nível**, mostre atores, fronteiras, responsabilidades, integrações e dependências principais. Em **médio nível**, detalhe componentes, propriedade dos dados e fluxos síncronos e assíncronos. Em **baixo nível**, detalhe os contratos e mecanismos que precisam ser implementados, como uma API, esquema de dados ou controle de concorrência.

## Use as fontes disponíveis

- Para um projeto existente, rastreie os caminhos de execução pertinentes, dos pontos de entrada às dependências. Consulte código, contratos, configuração, migrações e manifests conforme o escopo. Use evidência do ambiente efetivo quando o pedido depender do que roda em produção. Restrinja cada afirmação ao que as fontes observadas sustentam.
- Diferencie comportamento verificado, inferência, premissa e proposta quando a distinção afetar o entendimento. Em divergências relevantes entre código e spec, cite as duas fontes, de preferência com arquivo e linha ou seção, e indique a consequência para o desenho. Se a fonte de implantação faltar, delimite o que só foi observado no repositório.
- Com uma descrição curta, avance com premissas explícitas. Pergunte somente quando a resposta puder mudar uma decisão importante e as fontes disponíveis não resolverem a lacuna. Desenvolva as partes independentes enquanto a decisão fica em aberto.

## Construa o desenho

- Identifique os requisitos e restrições que realmente dirigem as escolhas. Respeite a stack, a infraestrutura e os limites operacionais do projeto. Em projetos novos, defina primeiro a capacidade necessária e recomende produtos específicos quando a escolha influenciar a arquitetura.
- Quando o pedido envolver uma proposta, recomende uma arquitetura e relacione as escolhas aos requisitos. Compare apenas alternativas que possam mudar a decisão. Se uma premissa frágil sustentar a recomendação, indique a condição ou o limiar que faria escolher de outro modo. Ao documentar o estado atual, atribua motivações somente quando houver evidência.
- Detalhe como cada fluxo crítico falha e se recupera, indicando efeitos no usuário ou nos dados. Quantifique carga, latência, volume ou capacidade quando forem relevantes e houver dados ou base para estimar. Identifique medições e estimativas, explicite unidades e premissas e mostre a conta quando ela sustentar uma decisão.
- Consulte [Decisões técnicas por domínio](references/decisoes-tecnicas.md) quando precisar aprofundar dados, integração, segurança, concorrência, estilo arquitetural ou operação. Aplique apenas os critérios que mudem o desenho ou esclareçam seu funcionamento.

## Entregue e verifique

- Use Markdown por padrão, respeitando outro formato solicitado. Use Mermaid quando relações, sequências ou topologia ficarem mais claras em um diagrama. Escolha a representação conforme a pergunta, como contexto, componentes, sequência, deploy, estados ou dados. Um diagrama pode ser complementado por tabelas, contratos ou texto. Confira a coerência entre as visões, os nomes, o sentido das setas e os passos críticos. Valide o Mermaid com as ferramentas disponíveis quando possível.
- Salve automaticamente entregas extensas, como desenhos com várias visões, contratos detalhados ou análises que precisem de um documento próprio. Use o local solicitado ou a convenção de documentação do projeto. Na ausência de ambos, use o diretório de entregáveis fornecido pela conversa ou um local gravável apropriado no workspace. Evite sobrescrever documentos existentes sem indicação de que devem ser atualizados. Inclua na resposta um resumo e um link para o arquivo salvo. Entregue pedidos curtos no chat, salvo se o usuário pedir um arquivo.
- Depois de entregar um diagrama, pergunte se o usuário quer enviá-lo por uma integração e qual ferramenta deseja usar, como Miro, Excalidraw ou Draw.io. Um pedido explícito com destino definido já constitui autorização para esse envio. Verifique se o plugin disponível oferece a operação necessária e peça os dados de destino que ainda forem indispensáveis. Confirme o resultado com um link ou outra evidência do envio.
- Se a integração escolhida estiver indisponível, informe a limitação e ofereça um arquivo que a ferramenta consiga importar, quando possível. Verifique se a versão e a via de importação de destino aceitam o formato. Se o usuário aceitar, gere o arquivo localmente e vincule-o na resposta.
