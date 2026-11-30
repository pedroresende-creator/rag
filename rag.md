# Base de conhecimento — Atendimento a apoiadores do Intercept Brasil

<!--
Fonte da verdade do RAG do bot de atendimento (Chatwoot + n8n + Postgres/pgvector). Versão v0.3 — 30/11/2026.
Hierarquia: '# ' título do documento (único) | '## ' tópico | '### ' subtópico | '#### ' pergunta = 1 registro/chunk.
Abaixo de cada pergunta, um bloco ```yaml com metadados; depois, a resposta; opcionalmente '> **Nota para o agente:**'; fim do registro em '---'.
Regras: não mudar o 'id' de registros existentes (chave do upsert); respostas autocontidas; pendências no campo 'pendencias', nunca no texto;
só entra pergunta com resposta. mencionar_proativamente: false = o agente só usa se a pessoa perguntar.
Instruções de comportamento do agente: instrucoes-agente-atendimento.md (system prompt).
-->

## Sobre o Intercept Brasil

### Quem somos

#### O que é o Intercept Brasil?

```yaml
id: o-que-e-o-intercept-brasil
publico: [todos]
mencionar_proativamente: true
variacoes:
  - "quem são vocês"
  - "o que é o TIB"
  - "o Intercept é um jornal?"
```

O Intercept Brasil é um veículo de jornalismo investigativo e independente. Nosso objetivo é mudar o mundo com um jornalismo combativo, que investiga os poderosos, revela o que eles não querem que venha à tona e busca impulsionar mudanças concretas na realidade e na vida das pessoas.

---

#### Preciso pagar para ler o Intercept?

```yaml
id: preciso-pagar-para-ler-o-intercept
publico: [todos]
mencionar_proativamente: true
variacoes:
  - "tem paywall"
  - "é assinatura"
  - "as matérias são pagas"
```

Não. Todas as nossas reportagens são abertas e gratuitas para todo mundo, e vão continuar assim. Quem apoia faz isso para que esse jornalismo continue livre e chegue a mais gente.

---

#### Que tipo de impacto o jornalismo do Intercept já teve?

```yaml
id: que-tipo-de-impacto-o-jornalismo-do-intercept-ja-teve
publico: [todos]
mencionar_proativamente: true
variacoes:
  - "o que vocês já revelaram"
  - "para que serve meu apoio"
  - "exemplos de reportagens"
pendencias:
  - "Lista de impactos oficial e link para página de impactos"
```

Algumas investigações do Intercept Brasil mudaram o debate público, como a Vaza Jato e a Vaza Flávio. Investigações assim só são possíveis porque há pessoas apoiando.

---

### Financiamento e transparência

#### Como o Intercept Brasil se sustenta?

```yaml
id: como-o-intercept-brasil-se-sustenta
publico: [todos]
mencionar_proativamente: true
variacoes:
  - "quem paga vocês"
  - "vocês têm anunciantes"
  - "de onde vem o dinheiro"
```

O Intercept Brasil é financiado por leitoras e leitores. Não temos publicidade, justamente para evitar conflitos de interesse com quem investigamos. A maior parte dos recursos vem de pessoas físicas que apoiam o nosso jornalismo, com contribuições avulsas ou mensais.

---

#### Como o Intercept usa o meu apoio?

```yaml
id: como-o-intercept-usa-o-meu-apoio
publico: [todos]
mencionar_proativamente: true
variacoes:
  - "para onde vai o dinheiro"
  - "prestação de contas"
pendencias:
  - "Existência de relatório de transparência e link"
```

Seu apoio vai integralmente para o nosso jornalismo e nossos projetos: equipe e jornalistas freelancers, viagens para apuração, equipamentos e as ferramentas que tornam as investigações possíveis.

---

## Como apoiar

### Tipos de apoio e valores

#### Como posso apoiar o Intercept Brasil?

```yaml
id: como-posso-apoiar-o-intercept-brasil
publico: [visitantes, leads]
mencionar_proativamente: true
variacoes:
  - "como doar"
  - "onde faço a doação"
  - "quero ajudar"
```

Você pode apoiar pela nossa página de apoio: https://apoie.intercept.com.br/doar/
Há duas formas: um apoio único (pontual), no valor que você escolher, ou um apoio mensal. Quem apoia todo mês passa a fazer parte da nossa comunidade de membros.

---

#### Qual a diferença entre apoio único e apoio mensal?

```yaml
id: qual-a-diferenca-entre-apoio-unico-e-apoio-mensal
publico: [visitantes, pontuais]
mencionar_proativamente: true
variacoes:
  - "pontual ou recorrente"
  - "doação avulsa x mensal"
  - "o que muda se eu doar todo mês"
```

O apoio único é uma contribuição feita uma vez. O apoio mensal é cobrado automaticamente todo mês e dá previsibilidade ao nosso trabalho: com ele, conseguimos planejar investigações longas, que levam meses. Quem apoia todo mês se torna membro do Intercept e recebe a newsletter Fechamento, com os bastidores da redação. Qualquer forma de apoio é importante para nós.

---

#### Qual o valor mínimo para apoiar?

```yaml
id: qual-o-valor-minimo-para-apoiar
publico: [visitantes]
mencionar_proativamente: true
variacoes:
  - "quanto preciso doar"
  - "posso doar pouco"
  - "valor mínimo mensal"
pendencias:
  - "Valor mínimo do apoio único"
```

No apoio mensal, o valor mínimo é de R$ 15. No apoio único, você escolhe o valor. Toda contribuição ajuda, e o que importa é fazer parte.

---

#### Eu já apoio com R$ 5 por mês. Vou ter que aumentar?

```yaml
id: eu-ja-apoio-com-r-5-por-mes-vou-ter-que-aumentar
publico: [membros]
mencionar_proativamente: true
variacoes:
  - "o mínimo mudou"
  - "meu valor ainda vale"
  - "vou perder algo por doar R$ 5"
```

Não. Quem já apoia com um valor abaixo do novo mínimo continua como está, sem precisar mudar nada. Obrigado por estar com a gente.

---

### Formas de pagamento

#### Quais formas de pagamento vocês aceitam?

```yaml
id: quais-formas-de-pagamento-voces-aceitam
publico: [todos]
mencionar_proativamente: true
variacoes:
  - "aceita Pix"
  - "aceita cartão"
  - "tem boleto"
  - "débito"
pendencias:
  - "Boleto / débito não são aceitos"
```

Aceitamos cartão de crédito e Pix, tanto no apoio único quanto no mensal.

---

#### Como funciona o apoio mensal pelo Pix (Pix Automático)?

```yaml
id: como-funciona-o-pix-automatico
publico: [visitantes, membros]
mencionar_proativamente: true
variacoes:
  - "Pix recorrente"
  - "Pix Automático"
  - "Pix mensal"
  - "como funciona o Pix para apoio mensal"
  - "tenho que pagar o Pix todo mês?"
```

Funciona como o Pix que você já usa. A diferença é que, no primeiro pagamento, você autoriza no app do seu banco a cobrança mensal do Intercept Brasil. A partir daí, o valor é cobrado automaticamente todo mês, sem você precisar fazer nada, e o banco avisa antes de cada cobrança. Se quiser parar, você cancela a autorização no próprio app do banco, a qualquer momento, sem precisar falar com a gente.

---

#### Vocês têm uma chave Pix para apoiar direto?

```yaml
id: voces-tem-uma-chave-pix-para-apoiar-direto
publico: [visitantes, pontuais]
mencionar_proativamente: true
variacoes:
  - "chave pix"
  - "posso mandar um pix"
  - "pix direto sem site"
pendencias:
  - "Pix pela chave gera email de confirmação e entra na base de apoiadores?"
```

Sim. Para um apoio único, você pode fazer um Pix para a chave **pix@intercept.com.br**. Se quiser apoiar todo mês, o caminho é a página https://apoie.intercept.com.br/doar/, escolhendo o apoio mensal por Pix Automático.

---

#### Meu dinheiro está seguro? Quem processa o pagamento?

```yaml
id: meu-dinheiro-esta-seguro-quem-processa-o-pagamento
publico: [todos]
mencionar_proativamente: true
variacoes:
  - "é seguro doar"
  - "vocês guardam meu cartão"
  - "é golpe?"
pendencias:
  - "Armazenamento de cartão pelo gateway para recorrência"
```

Os pagamentos são processados pelo Efí Bank, uma instituição de pagamento autorizada. O Intercept não armazena o número do seu cartão. Atenção: nunca pedimos dados de cartão ou senhas por chat, email ou WhatsApp. O único endereço oficial para apoiar é https://apoie.intercept.com.br/doar/

---

### CPF e Imposto de Renda

#### Por que vocês pedem meu CPF?

```yaml
id: por-que-voces-pedem-meu-cpf
publico: [visitantes]
mencionar_proativamente: true
variacoes:
  - "precisa de CPF"
  - "para que serve o CPF"
  - "não quero informar CPF"
pendencias:
  - "Em quais casos o CPF é pedido (valor, método de pagamento, exigência do Efí Bank)"
```

O CPF é usado no processamento do pagamento e só é exigido em casos específicos, como apoios de valores mais altos. Fique tranquilo: seus dados são confidenciais, e não os compartilhamos com terceiros, a não ser quando a lei exigir. Saiba mais na nossa política para doadores: https://intercept.com.br/politica-para-doadores/

---

#### Preciso declarar meu apoio no Imposto de Renda? Posso abater?

```yaml
id: imposto-de-renda-declarar-e-deduzir
publico: [pontuais, membros]
mencionar_proativamente: true
variacoes:
  - "tenho que declarar a doação"
  - "dedução fiscal"
  - "desconta no IR"
  - "comprovante para o IR"
pendencias:
  - "Validar com a contabilidade a obrigatoriedade de declarar e se há valor a partir do qual o Intercept orienta algo diferente"
```

O apoio ao Intercept Brasil não dá direito a dedução no Imposto de Renda. Se você declara IR e quiser registrar o apoio, ele pode ser informado na ficha "Doações Efetuadas". Como cada caso é diferente, em caso de dúvida vale consultar quem cuida da sua declaração.

> **Nota para o agente:** Não dar orientação tributária além disso; para pedidos de comprovante, transferir para a equipe.

---

## Problemas com pagamento

### Cartão de crédito

#### Meu cartão foi recusado.

```yaml
id: meu-cartao-foi-recusado
publico: [visitantes, membros]
mencionar_proativamente: true
variacoes:
  - "pagamento não passou"
  - "transação negada"
  - "erro no cartão"
  - "não consigo doar"
```

Sentimos muito pelo transtorno. Às vezes o sistema antifraude do Efí Bank, que processa os pagamentos, bloqueia por engano uma transação legítima. Como alternativa, você pode apoiar pelo **Pix**:
- **apoio único:** pelo Pix na página de apoio ou pela chave pix@intercept.com.br;
- **apoio mensal:** pelo **Pix Automático**, que cobra todo mês, como o cartão, e que você pode cancelar quando quiser direto no app do seu banco.

Se preferir continuar no cartão e o erro se repetir, posso te passar para a nossa equipe.

---

### Pix e Pix Automático

#### O pagamento por Pix é confirmado na hora?

```yaml
id: o-pagamento-por-pix-e-confirmado-na-hora
publico: [todos]
mencionar_proativamente: true
variacoes:
  - "paguei e não recebi confirmação"
  - "quanto tempo demora"
```

Normalmente sim. Assim que o Pix é compensado, você recebe um email de confirmação com o valor, a data e o tipo de apoio. Se você pagou e não recebeu o email em alguns minutos, verifique a caixa de spam e a aba Promoções. Se não estiver lá, me avise que te passo para a equipe.

---

#### Meu banco não oferece Pix Automático. E agora?

```yaml
id: meu-banco-nao-oferece-pix-automatico-e-agora
publico: [visitantes]
mencionar_proativamente: true
variacoes:
  - "não aparece a opção de autorizar"
  - "erro no Pix Automático"
```

O Pix Automático depende de o seu banco já oferecer essa função. Se o seu app não mostrar a opção de autorização, você pode fazer o apoio mensal com cartão de crédito ou fazer um apoio único por Pix. Se o problema continuar, posso te passar para a nossa equipe.

---

#### A autorização do Pix Automático não aparece no app do meu banco.

```yaml
id: autorizacao-pix-automatico-nao-aparece
publico: [visitantes, membros]
mencionar_proativamente: true
variacoes:
  - "não consigo autorizar o Pix Automático"
  - "onde autorizo no banco"
  - "li o QR Code e não apareceu nada"
```

Confira se o app do seu banco está atualizado e procure a solicitação na área **Pix**, em **Pix Automático** (em alguns bancos, "Autorizações pendentes"). O Pix Automático só funciona se o seu banco já oferecer essa função. Se não aparecer, você pode apoiar todo mês com cartão de crédito ou fazer um apoio único por Pix. Se o problema continuar, posso te passar para a nossa equipe.

---

#### A cobrança mensal do Pix Automático não foi debitada.

```yaml
id: cobranca-pix-automatico-nao-debitada
publico: [membros]
mencionar_proativamente: true
variacoes:
  - "o Pix Automático não passou"
  - "falhou o débito do Pix"
  - "meu apoio mensal pelo Pix não foi cobrado"
```

Confira se havia saldo na conta no dia da cobrança e se o limite do Pix Automático no app do seu banco cobre o valor do apoio (esse limite é separado do limite do Pix comum). Mesmo que a cobrança não passe, você continua como membro por 15 dias. Para regularizar, escreva para membros@intercept.com.br que a nossa equipe te ajuda.

---

### Apoio mensal em atraso

#### Meu pagamento mensal falhou. Vou perder o acesso de membro?

```yaml
id: pagamento-mensal-falhou
publico: [membros]
mencionar_proativamente: true
variacoes:
  - "cartão recusado"
  - "o Pix não foi debitado"
  - "meu acesso vai ser cortado"
```

Não na hora. Se uma cobrança mensal não passar, você continua como membro por 15 dias. Para regularizar, escreva para membros@intercept.com.br que a nossa equipe te ajuda. Se o problema for cartão recusado, uma alternativa é apoiar pelo Pix Automático, que cobra todo mês como o cartão.

---

### Cobranças indevidas

#### Fui cobrado em dobro.

```yaml
id: fui-cobrado-em-dobro
publico: [pontuais, membros]
mencionar_proativamente: true
variacoes:
  - "cobrança duplicada"
  - "duas cobranças no mesmo mês"
  - "paguei duas vezes"
  - "quero estorno"
  - "quero reembolso"
```

Sinto muito pelo transtorno. Vou te passar agora para a nossa equipe, que vai verificar a cobrança e resolver com você. Se preferir, escreva para membros@intercept.com.br.

> **Nota para o agente:** Transferir sempre. Não prometer prazo de estorno.

---

#### Fui cobrado depois de cancelar meu apoio.

```yaml
id: cobrado-depois-de-cancelar
publico: [membros]
mencionar_proativamente: true
variacoes:
  - "cancelei e continuo sendo cobrado"
  - "cobrança indevida"
  - "cobrança após cancelamento"
```

Sinto muito pelo transtorno. Se você apoiava pelo Pix Automático, confira no app do seu banco se a autorização do Intercept Brasil foi cancelada (e não só o pagamento agendado do mês): enquanto a autorização estiver ativa, as cobranças continuam. De todo modo, vou te passar para a nossa equipe, que vai verificar a cobrança e resolver com você.

> **Nota para o agente:** Transferir sempre. Não prometer prazo de estorno.

---

#### Fui cobrado num valor diferente do que escolhi.

```yaml
id: cobrado-valor-diferente
publico: [pontuais, membros]
mencionar_proativamente: true
variacoes:
  - "valor errado"
  - "cobraram mais do que doei"
  - "valor da cobrança não bate"
```

Sinto muito pelo transtorno. Vou te passar para a nossa equipe, que vai verificar a cobrança com você.

> **Nota para o agente:** Transferir sempre.

---

### Confirmação e erros na página

#### Não recebi o email de confirmação do meu apoio.

```yaml
id: nao-recebi-o-email-de-confirmacao-do-meu-apoio
publico: [pontuais, membros]
mencionar_proativamente: true
variacoes:
  - "cadê meu comprovante"
  - "doei e não chegou nada"
```

O email de confirmação é enviado assim que o pagamento é confirmado (no Pix, depois da compensação). Confira a caixa de spam e a aba Promoções. Se não encontrar, me diga o email usado no apoio que eu te passo para a nossa equipe verificar.

---

#### A página de pagamento deu erro ou não carrega.

```yaml
id: erro-na-pagina-de-pagamento
publico: [visitantes]
mencionar_proativamente: true
variacoes:
  - "o botão não funciona"
  - "a página travou"
  - "não consigo finalizar o pagamento"
  - "erro no checkout"
```

Sentimos muito. Tente atualizar a página, usar outro navegador ou desativar temporariamente bloqueadores de anúncio, e acesse sempre pelo endereço oficial: https://apoie.intercept.com.br/doar/. Se o erro continuar, posso te passar para a nossa equipe. Se for urgente, você também pode fazer um apoio único pela chave Pix pix@intercept.com.br.

---

## Gerenciar meu apoio

### Alterar valor ou forma de pagamento

#### Como altero o valor do meu apoio mensal?

```yaml
id: como-altero-o-valor-do-meu-apoio-mensal
publico: [membros]
mencionar_proativamente: true
variacoes:
  - "aumentar meu apoio"
  - "diminuir o valor"
  - "mudar a mensalidade"
```

Por enquanto, a alteração é feita pela nossa equipe: escreva para membros@intercept.com.br, a partir do email usado no apoio, informando o novo valor. Estamos criando a Área de Membros, onde, entre outras funcionalidades, você vai poder alterar o valor por conta própria.

---

#### Como troco o cartão do meu apoio mensal ou passo para o Pix?

```yaml
id: trocar-forma-de-pagamento-do-apoio-mensal
publico: [membros]
mencionar_proativamente: true
variacoes:
  - "meu cartão venceu"
  - "atualizar forma de pagamento"
  - "mudar de cartão para Pix"
  - "mudar de Pix para cartão"
  - "trocar forma de pagamento"
```

Para trocar a forma de pagamento, é preciso encerrar o apoio atual e criar um novo:

- **Se você apoia pelo cartão:** escreva para membros@intercept.com.br, a partir do email usado no apoio. Nossa equipe cancela o apoio atual. Depois, crie um novo apoio mensal em https://apoie.intercept.com.br/doar/, com o novo cartão ou pelo Pix Automático.
- **Se você apoia pelo Pix Automático:** cancele a autorização do Intercept Brasil na área Pix Automático do app do seu banco e crie um novo apoio mensal em https://apoie.intercept.com.br/doar/.

Nunca envie dados do cartão por chat ou email.

> **Nota para o agente:** Nunca pedir os dados do cartão no chat.

---

### Cancelamento

#### Como cancelo meu apoio mensal?

```yaml
id: como-cancelo-meu-apoio-mensal
publico: [membros]
mencionar_proativamente: true
variacoes:
  - "parar de doar"
  - "cancelar assinatura"
  - "não quero mais ser cobrado"
pendencias:
  - "Prazo de resposta"
```

Respeitamos sua decisão e agradecemos muito por todo o tempo que você esteve com a gente. O jeito de cancelar depende de como você apoia:

- **Se você apoia pelo Pix Automático:** você mesmo cancela, direto no aplicativo do seu banco, a qualquer momento e sem custo. Abra a área **Pix** do app, entre em **Pix Automático** (em alguns bancos aparece como "Gerenciar Pix Automático", "Autorizações" ou "Pagamentos agendados"), encontre a autorização do **Intercept Brasil** e escolha **cancelar autorização**. Depois disso, nenhuma nova cobrança é feita. Atenção: cancelar só o pagamento agendado do mês não encerra o apoio; para encerrar, é preciso cancelar a **autorização**.
- **Se você apoia pelo cartão de crédito:** escreva para **membros@intercept.com.br** pedindo o cancelamento, a partir do email usado no apoio. Nossa equipe faz o cancelamento para você.

Se puder, conte por que está saindo: isso nos ajuda a melhorar.

> **Nota para o agente:** Esta é a pergunta mais frequente. Se a pessoa não souber como apoia, perguntar se paga por Pix ou cartão. Não tentar convencer a pessoa a ficar nem oferecer contrapartidas. Registrar o motivo, se ela quiser contar. Se o cancelamento pelo banco não funcionar, transferir para a equipe.

---

### Migração da Doare

#### Apoiei pela Doare. Preciso fazer algo?

```yaml
id: apoiei-pela-doare-preciso-fazer-algo
publico: [membros antigos]
mencionar_proativamente: true
variacoes:
  - "fui cobrado pela Doare"
  - "trocar de plataforma"
  - "meu apoio antigo"
  - "ainda apoio pela Doare"
pendencias:
  - "Texto para quem apoia pela Doare com cartão"
  - "Nome com que a autorização da Doare aparece no app do banco"
```

Estamos trocando a plataforma de apoio. Se você apoia pela Doare via **Pix Automático**, cancele a autorização desse apoio na área Pix Automático do app do seu banco e crie um novo apoio mensal na nossa página: https://apoie.intercept.com.br/doar/. Assim você continua com a gente sem cobrança dupla.

> **Nota para o agente:** Se a pessoa apoia pela Doare com cartão, transferir para a equipe.

---

### Dados pessoais e privacidade

#### Como altero meu email ou meus dados cadastrais?

```yaml
id: como-altero-meu-email-ou-meus-dados-cadastrais
publico: [pontuais, membros]
mencionar_proativamente: true
variacoes:
  - "mudei de email"
  - "corrigir meu nome"
```

Vou te passar para a nossa equipe, que pode atualizar seus dados com segurança. Se preferir, escreva para membros@intercept.com.br.

---

#### O que vocês fazem com os meus dados?

```yaml
id: o-que-voces-fazem-com-os-meus-dados
publico: [todos]
mencionar_proativamente: true
variacoes:
  - "LGPD"
  - "vocês vendem meus dados"
  - "política de privacidade"
pendencias:
  - "Canal para pedidos de titular de dados (LGPD)"
```

Ao apoiar o Intercept Brasil, você compartilha conosco algumas informações pessoais, que usamos para processar seu apoio e manter contato com você. Os detalhes estão na nossa política para doadores: https://intercept.com.br/politica-para-doadores/ e na política de privacidade do site.

---

## Membros e Área de Membros

### Ser membro

#### O que significa ser membro do Intercept?

```yaml
id: o-que-significa-ser-membro-do-intercept
publico: [todos]
mencionar_proativamente: true
variacoes:
  - "o que significa ser membro"
  - "quem é membro"
  - "sou assinante?"
  - "o que é doação recorrente"
```

Membros são as pessoas que apoiam o Intercept Brasil com uma doação recorrente, todo mês. Esse apoio dá previsibilidade ao nosso trabalho e permite que o Intercept planeje investigações, projetos, tecnologia e outras iniciativas de longo prazo. Os membros também recebem a newsletter Fechamento, com os bastidores da redação, e participam da construção da Área de Membros.

---

#### Existem níveis ou planos diferentes de membro?

```yaml
id: existem-niveis-ou-planos-diferentes-de-membro
publico: [todos]
mencionar_proativamente: false
variacoes:
  - "plano premium"
  - "quem doa mais ganha mais"
  - "categorias de apoio"
```

Não. Existe uma só forma de ser membro: apoiar todo mês, com o valor que fizer sentido para você a partir do mínimo. Todos os membros têm acesso às mesmas coisas.

---

### Área de Membros

#### O que é a Área de Membros?

```yaml
id: o-que-e-a-area-de-membros
publico: [todos]
mencionar_proativamente: false
variacoes:
  - "membros.intercept.com.br"
  - "o que tem na área"
  - "benefícios de membro"
```

Estamos criando a Área de Membros (membros.intercept.com.br), um espaço de relacionamento e participação para quem apoia todo mês. A ideia é aproximar os membros da redação, mostrar o impacto das investigações, oferecer conteúdos extras e ouvir ideias e opiniões. Ela está sendo construída junto com os próprios membros. As reportagens continuam abertas e gratuitas para todos.

---

#### O que tem na Área de Membros?

```yaml
id: o-que-tem-na-area-de-membros
publico: [membros, interessados]
mencionar_proativamente: false
variacoes:
  - "o que eu ganho"
  - "quais conteúdos"
  - "seções da área"
pendencias:
  - "Quais seções já estão no ar no momento da publicação desta base"
```

Estamos criando, entre outras coisas:
- **Alô da redação:** áudios e vídeos curtos de repórteres contando bastidores.
- **Impactos:** o que mudou por causa das investigações.
- **Radar Parlamentar:** ferramenta da redação para acompanhar o Congresso.
- **Áudios e Vídeos:** versões em áudio do conteúdo e uma seção de vídeos.
- **Newsletters**, incluindo a Fechamento.
- **Participe e opine:** espaço para enviar ideias e feedback.
- **Seja nossa fonte:** canal para quem tem uma informação a compartilhar.

> **Nota para o agente:** Só citar como disponível o que já estiver no ar.

---

#### A Área de Membros já está aberta? Como eu entro?

```yaml
id: a-area-de-membros-ja-esta-aberta-como-eu-entro
publico: [membros]
mencionar_proativamente: false
variacoes:
  - "como acesso"
  - "não consigo entrar"
  - "login da área"
  - "recebi convite"
pendencias:
  - "Forma de acesso/login ao beta"
  - "Data de lançamento"
```

Vamos lançar nos próximos dias uma versão beta da Área de Membros. E o melhor: você vai ajudar a construí-la junto com a gente. Se você apoia todo mês, fique de olho no seu email.

---

#### O conteúdo da Área de Membros é exclusivo? Posso compartilhar?

```yaml
id: conteudo-da-area-de-membros-e-exclusivo
publico: [membros]
mencionar_proativamente: false
variacoes:
  - "posso mandar para um amigo"
  - "é fechado"
  - "paywall"
```

Pode e deve compartilhar. Os membros recebem conteúdos extras e em primeira mão, mas tudo pode ser compartilhado e lido por quem não é membro. A Área de Membros é sobre pertencer e participar, não sobre trancar conteúdo. Nenhuma reportagem fica restrita.

---

#### Como membro, posso sugerir pautas?

```yaml
id: como-membro-posso-sugerir-pautas
publico: [membros]
mencionar_proativamente: true
variacoes:
  - "sugerir reportagem"
  - "pedir investigação"
  - "escolher o que vocês cobrem"
```

As decisões editoriais são sempre da redação, para garantir a independência do nosso jornalismo. Mas sua voz importa: no Participe e opine, você pode mandar ideias e feedback sobre a Área de Membros e o nosso trabalho, e as melhores ideias vão a votação entre os membros. Se você tem uma informação ou denúncia, use o canal "Seja nossa fonte".

---

#### Apoiei uma vez (apoio único). Tenho acesso à Área de Membros?

```yaml
id: apoio-unico-tem-acesso-a-area-de-membros
publico: [pontuais]
mencionar_proativamente: false
variacoes:
  - "doei uma vez sou membro?"
  - "doador pontual tem acesso"
pendencias:
  - "Como esse acesso é comunicado (email de convite?) e a partir de quando vale"
```

Muito obrigado pelo seu apoio: ele já ajudou a tornar possível o jornalismo do Intercept. A Área de Membros é pensada para quem apoia todo mês, como um espaço de relacionamento e participação contínua. Quem fez um apoio único nos últimos dois meses ganha 1 mês de acesso para conhecer a área. Se quiser fazer parte, basta começar um apoio mensal em https://apoie.intercept.com.br/doar/ — por esse ou por qualquer outro motivo que faça sentido para você.

---

#### O que vem por aí na Área de Membros?

```yaml
id: o-que-vem-por-ai-na-area-de-membros
publico: [membros]
mencionar_proativamente: false
variacoes:
  - "próximas novidades"
  - "vai ter live"
  - "clube de desconto"
pendencias:
  - "Roadmap público publicado na área"
```

Estamos estudando novidades como traduções de reportagens do Intercept dos EUA, clube de descontos, lives com a redação e a participação de membros em reportagens (sempre a convite da redação, com crédito ao membro). As próximas etapas vão ser definidas a partir da opinião dos membros.

---

## Newsletters e redes

### Newsletters

#### Quais newsletters o Intercept tem?

```yaml
id: quais-newsletters-o-intercept-tem
publico: [todos]
mencionar_proativamente: true
variacoes:
  - "quero receber por email"
  - "newsletter"
  - "dias das newsletters"
pendencias:
  - "Link de inscrição nas newsletters"
```

- **Destaques** — às terças.
- **Cartas Marcadas** — às quartas.
- **No Fim do Túnel** — uma quinta por mês.
- **Caos & Paixão** — aos sábados.
- **Fechamento** — uma sexta por mês, só para membros (quem apoia todo mês), com os bastidores da redação.

---

#### O que é a newsletter Fechamento? Por que não recebo?

```yaml
id: o-que-e-a-newsletter-fechamento-por-que-nao-recebo
publico: [membros, pontuais]
mencionar_proativamente: true
variacoes:
  - "não chegou a Fechamento"
  - "newsletter dos membros"
```

A Fechamento é a newsletter mensal de bastidores da redação, enviada numa sexta-feira para todos os membros (quem apoia todo mês). Se você é membro e não recebeu, confira o spam e a aba Promoções; se não estiver lá, me avise que te passo para a equipe. Se você fez um apoio único, a Fechamento não é enviada, mas você recebe as outras newsletters.

---

#### Como paro de receber os emails?

```yaml
id: como-paro-de-receber-os-emails
publico: [todos]
mencionar_proativamente: true
variacoes:
  - "descadastrar"
  - "recebo muitos emails"
  - "sair da lista"
```

Todo email nosso tem um link de descadastro no rodapé. Atenção: deixar de receber emails não cancela um apoio mensal. Para cancelar o apoio, quem paga pelo Pix Automático cancela a autorização no app do banco, e quem paga pelo cartão escreve para membros@intercept.com.br.

---

### Redes sociais

#### Em quais redes o Intercept está?

```yaml
id: em-quais-redes-o-intercept-esta
publico: [todos]
mencionar_proativamente: true
variacoes:
  - "Instagram"
  - "WhatsApp"
  - "YouTube"
  - "podcast"
pendencias:
  - "Links oficiais de cada canal"
```

Estamos no Instagram, Facebook, TikTok, X, YouTube, Spotify e temos um canal no WhatsApp.

---

## Contato e fontes

### Fale com a equipe

#### Como falo com uma pessoa da equipe?

```yaml
id: como-falo-com-uma-pessoa-da-equipe
publico: [todos]
mencionar_proativamente: true
variacoes:
  - "atendimento humano"
  - "email de contato"
  - "falar com alguém"
pendencias:
  - "Horário de atendimento e prazo de resposta"
```

Posso te transferir agora para a nossa equipe. Se preferir email, membros e apoiadores podem escrever para membros@intercept.com.br.

---

### Denúncias e fontes

#### Tenho uma denúncia / informação para o Intercept.

```yaml
id: tenho-uma-denuncia-informacao-para-o-intercept
publico: [todos]
mencionar_proativamente: true
variacoes:
  - "quero denunciar"
  - "sou fonte"
  - "tenho documentos"
pendencias:
  - "Link do canal"
```

Obrigado por confiar no Intercept. Para sua segurança, não envie a informação por este chat. Use o nosso canal "Seja nossa fonte", que traz orientações para entrar em contato com a redação de forma segura.

---
