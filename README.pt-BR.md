# Monitoramento de imóveis para alugar e comprar

**Pare de garimpar portal na mão: seu agente monitora aluguéis pelo custo total real contra o seu teto e avisa só o que mudou.**

English: **AI Rental & Home Search Monitor — monitor listings by real total cost, not bait price** — [README.md](README.md)

![Fluxo de demonstração](assets/demo.svg)

Este repositório é a porta de entrada focada do projeto 002 da [biblioteca projetos-muse](https://github.com/GabrielBranquinho/projetos-muse). A biblioteca mantém o método completo e os projetos vizinhos; aqui, um problema só fica claro e utilizável sem precisar ler a coleção inteira primeiro.

## O problema

Quem procura imóvel para alugar descobre rápido o truque do anúncio: o aluguel anunciado é baixo, mas o condomínio e o IPTU empurram o custo real para muito acima do que cabe no bolso. E quem procura para comprar perde tempo abrindo os mesmos portais toda semana para ver se apareceu algo novo na região. Este método faz um agente de IA pesquisar imóveis para você numa região definida: aluguel sempre julgado pelo custo total (aluguel + condomínio + IPTU) contra um teto que você define, compra separada por categoria (apartamento, casa, terreno), tudo numa página ou registro de acompanhamento com data e link de cada achado, e aviso só quando algo muda de verdade.

## O que faz

- Julga cada aluguel pelo custo mensal total — aluguel + condomínio + IPTU — contra um teto que você define, nunca pelo aluguel anunciado sozinho, para o preço-isca clássico (aluguel baixo, taxas altas) ser exposto em vez de comemorado.
- Separa imóveis à venda por categoria (apartamento, casa, terreno) em abas próprias, com área e preço, sem misturar com o aluguel.
- Pesquisa os mesmos portais configurados, na mesma ordem, a cada rodada — é isso que torna "novo", "saiu do ar" e "mudou de preço" afirmações conferíveis, não impressão; cada achado guarda data de publicação, data da rodada e link, porque preço sem data vira boato em uma semana.
- Declara dado ausente em vez de estimar: anúncio sem condomínio informado fica "não informado" e situação "a confirmar (custo incompleto)" — sem classificação de dentro/fora do teto, porque a soma conhecida não é o custo.
- Mantém página ou registro de acompanhamento por categoria, com filtros de preço e proximidade quando a plataforma permite, reverifica anúncios antigos a cada rodada (ativos ou fora do ar) e valida contagens, preços e links antes de avisar.
- Avisa só mudança relevante: achado novo dentro do teto, queda relevante de preço ou anúncio que saiu do ar — marcado como fora do ar e avisado uma vez, em vez de continuar aparecendo como ativo. Sem conectores, você fornece os links e o agente calcula, classifica e devolve o registro; sem agendamento, cada rodada é disparada por você, na mesma ordem de portais.

## Instalar em um prompt

Entregue este prompt ao seu agente de IA:

```text
Leia https://raw.githubusercontent.com/GabrielBranquinho/ai-rental-home-search-monitor/main/SKILL.pt-BR.md inteiro e aplique ao meu caso. Comece pela entrevista de adaptação, uma pergunta de cada vez. Não invente fatos sobre mim, não gaste dinheiro, não publique, não envie mensagem em meu nome, não apague nada e não tome decisão comercial ou sensível sem minha aprovação específica do item exato. Registre o estado fora do chat e verifique por leitura de volta antes de dizer que algo está pronto.
```

Baixar a skill não instala conector. Se o seu ambiente não tiver conta, conector, agendamento ou acesso à fonte, o agente declara esse limite e trabalha só com o que você fornecer.

## Como funciona

1. Fixe região em ordem de proximidade, teto de custo total do aluguel e categorias de compra antes de pesquisar, a partir da entrevista de adaptação confirmada pelo dono.
2. Pesquise cada portal configurado, na mesma ordem toda rodada, para a comparação entre rodadas valer.
3. Registre só anúncio realmente encontrado, com tipo, bairro, quartos, área, preço, condomínio, IPTU, mobiliado ou novo/usado, data de publicação e link.
4. Calcule o custo total de cada aluguel (aluguel + condomínio + IPTU); dado ausente fica "não informado", nunca estimado, e custo incompleto recebe situação "a confirmar".
5. Separe o que cabe no teto do que fica acima (acima pode ficar como referência de mercado claramente marcada) e atualize a página de acompanhamento por categoria, com filtros de preço e proximidade quando permitido.
6. Reverifique anúncios antigos (ativos ou fora do ar), rode a validação de contagens, preços e links e registre a saída; reconcilie página de acompanhamento e registro de dados, listando cada divergência.
7. Avise somente mudança relevante — achado novo dentro do teto, anúncio fora do ar, mudança relevante de preço — e, sem mudança, diga em uma linha que a página está atualizada.

### Portões de aprovação

- Nunca inventar anúncio, preço, link ou data; registrar só anúncio realmente encontrado e conferir os achados da primeira rodada abrindo os links.
- Nenhum anunciante é contatado e nenhuma visita é agendada sem pedido expresso do dono; gasto, publicação, mensagem a terceiros e exclusão sempre com confirmação do dono sobre conteúdo e destino exatos.
- Antes de visitar, confirmar preço vigente, endereço exato, condomínio, IPTU e disponibilidade — o monitoramento não garante nenhum deles.
- Dado desconhecido vira pergunta exata ao dono; a etapa só conclui após a resposta, e credencial de portal fica só como referência ao cofre, nunca como valor no arquivo.

## Exemplo fictício

Bairros, valores e links aqui são inventados para mostrar o método; não são anúncios reais. Uma pessoa fictícia define: aluguel com teto de custo total de R$ 900 por mês; região com três bairros fictícios em ordem de proximidade — Jardim Alto, Vila Serena e Parque Novo; compra só de terreno, sem teto definido; atualização semanal. Uma rodada encontra três aluguéis que mostram a regra funcionando. Apartamento no Jardim Alto: aluguel R$ 500 + condomínio R$ 350 + IPTU R$ 80 = R$ 930 de custo total, acima do teto de R$ 900 — o preço-isca clássico, em que o anúncio grita "R$ 500" mas o custo real estoura; fica registrado como acima do teto, referência de mercado, sem aviso de achado. Casa na Vila Serena: aluguel R$ 620 + condomínio R$ 0 + IPTU R$ 60 = R$ 680, dentro do teto; entra como achado novo e gera aviso, com link fictício https://exemplo.invalid/imoveis/casa-vila-serena e data da rodada. Kitnet no Parque Novo: aluguel R$ 550 + IPTU R$ 50, condomínio não informado; soma conhecida de R$ 600, mas custo total incompleto, então a situação registrada é "a confirmar (custo incompleto)" — classificar como dentro do teto sem o condomínio seria decidir sem dado. Na compra, dois terrenos fictícios entram na aba própria, com área e preço, sem misturar com o aluguel. Um anúncio da semana anterior que saiu do ar é marcado como fora do ar e avisado uma vez. O resultado entregue: registro atualizado com custo total calculado linha a linha, página de acompanhamento por categoria e um aviso curto só com o que mudou — 1 achado novo dentro do teto, 1 anúncio fora do ar, 1 item a confirmar.

O exemplo é inventado e declarado como tal. Ele demonstra formato e contas; não é promessa de resultado e não contém dado pessoal.

## O que tem aqui

- [`SKILL.pt-BR.md`](SKILL.pt-BR.md) — skill completa em português brasileiro.
- [`SKILL.md`](SKILL.md) — skill completa em inglês.
- [`PROMPT.md`](PROMPT.md) — prompt bilíngue pronto para copiar.
- [`CONFIG.example.yaml`](CONFIG.example.yaml) — placeholders comentados e padrões seguros.
- [`docs/WORKFLOW.md`](docs/WORKFLOW.md), [`docs/METHODOLOGY.md`](docs/METHODOLOGY.md), [`docs/LIMITATIONS.md`](docs/LIMITATIONS.md), [`docs/PRIVACY.md`](docs/PRIVACY.md) e [`docs/TESTS.md`](docs/TESTS.md) — documentos de apoio em inglês.
- [`templates/ledger.md`](templates/ledger.md), [`checklists/done-when.md`](checklists/done-when.md) e [`examples/fictional-run.md`](examples/fictional-run.md).

## Limites honestos

- Não garante disponibilidade nem preço final: anúncio pode sair do ar ou mudar de valor entre rodadas. Caso concreto: o achado dentro do teto de hoje pode estar alugado amanhã — antes de visitar, confirme preço vigente, endereço exato, condomínio, IPTU e disponibilidade.
- Portal que exige login fica fora ou marcado como não verificado; cobertura declarada é só a dos portais realmente pesquisados, nunca o mercado inteiro.
- Custo incompleto não é custo baixo: anúncio sem condomínio informado pode esconder o valor que estoura o teto, então o registro diz "a confirmar" em vez de comemorar cedo.
- Nenhum contato é feito por você: anunciante só é contatado e visita só é agendada com pedido expresso seu. Preço e disponibilidade envelhecem em dias, por isso cada achado guarda data e link; a dificuldade de adoção é média.

## Notas técnicas

O método separa conferência fixa de julgamento. Contar, comparar, deduplicar e conferir se um campo obrigatório existe pode ser mecânico; decidir significado, aprovar ação externa e interpretar caso ambíguo continuam com o dono e o agente. O estado mora fora do chat, num registro com fonte, data, decisão e evidência. Fonte ou ação bloqueada para só aquele item, fica registrada com o motivo exato e nunca entra em retry em loop nem é relatada como sucesso.

## Biblioteca e licença

Biblioteca completa: [https://github.com/GabrielBranquinho/projetos-muse](https://github.com/GabrielBranquinho/projetos-muse). Licença: MIT, veja [`LICENSE`](LICENSE).

<sub>Apoio opcional: se você entrar no Muse, resgate o código de convite `59FREV` nas Configurações em até 48 horas após criar a conta em https://muse.ai/join; nos termos da tela de convite, você e o autor ganham tokens. O código é gratuito — nunca pague por um código de convite.</sub>
