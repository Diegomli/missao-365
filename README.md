# Missão 365 — MVP 0.1

Protótipo web estático, gratuito e sem cadastro, pagamentos, anúncios ou dependências externas. A interface apresenta uma pergunta bíblica, quatro alternativas, correção imediata, breve explicação e referência bíblica. Não contém rosto/apresentador.

## Executar localmente

1. Extraia o pacote.
2. Abra `index.html` em Chrome, Edge, Firefox ou Safari atualizado.
3. Responda à pergunta; confira o feedback; use **Refazer desafio** e **Compartilhar desafio**.
4. Teste também em uma janela estreita ou no celular.

Não é necessário instalar Node, banco de dados ou servidor. O estado da resposta é guardado apenas no `localStorage` do navegador; nada é enviado a um servidor.

## Conteúdo piloto e revisão

- Pergunta: Em qual capítulo de Gênesis está a genealogia que registra Enoque e relata que ele andou com Deus?
- Alternativas: Gênesis 4, 5, 6 e 7.
- Resposta: Gênesis 5.
- Referência: Gênesis 5:21–24.
- Explicação: Gênesis 5 apresenta a genealogia que vai de Adão até Noé. Nos versículos 21–24, Enoque é apresentado como pai de Matusalém; o texto afirma que ele andou com Deus e relata que Deus o tomou.

**Checagem textual:** a localização e a afirmação sobre Enoque correspondem a Gênesis 5:21–24. A pergunta não depende de uma tradução específica porque não reproduz o texto integral de uma versão bíblica.

**Alinhamento editorial:** a proposta respeita a Escritura como autoridade e evita afirmar detalhes que o trecho não informa. A Declaração Doutrinária da CBB deve orientar a linha editorial geral; este item é uma pergunta factual de leitura bíblica, não uma exposição de doutrina. Ainda requer leitura final de um revisor humano batista antes de aprovação editorial. Consulte `docs/CONTEUDO-E-REVISAO.md`, o padrão obrigatório em `docs/PADRAO-EDITORIAL.md` e o fluxo humano em `docs/FLUXO-DE-APROVACAO.md`.

## Publicação gratuita pelo GitHub Pages

1. Entre em <https://github.com> e crie um repositório **público** chamado `missao-365` (o GitHub Free exige repositório público para Pages).
2. Envie o conteúdo desta pasta para a raiz do repositório, garantindo que `index.html` fique na raiz.
3. No repositório, abra **Settings → Pages**.
4. Em **Build and deployment**, selecione **Deploy from a branch**.
5. Selecione a branch `main` e a pasta `/ (root)`; salve.
6. Aguarde a publicação e abra o endereço indicado na própria página Settings → Pages. O GitHub informa que a publicação pode levar alguns minutos.
7. Teste o endereço em celular e computador, inclusive o botão de compartilhamento.

A publicação é pública e o GitHub informa que registra endereços IP dos visitantes para fins de segurança. Não coloque dados pessoais, tokens, senhas ou informações de usuários no repositório. Guia oficial: <https://docs.github.com/pt/pages/getting-started-with-github/creating-a-github-pages-site>.

## Custos

- Código e execução local: R$ 0.
- Hospedagem GitHub Pages: R$ 0 no cenário de repositório público e uso dentro das regras do GitHub Free.
- Domínio próprio: opcional, não incluído; pode ter custo de registro/renovação.
- Backend, analytics, e-mail, anúncios, assinatura e pagamentos: não utilizados e não contratados.
- Supabase: não necessário para este MVP. O plano Free anunciado inclui limites e pode pausar projetos inativos; o Pro começa em US$ 25/mês. Não contratar nesta fase.

## Estrutura

```text
missao365_mvp/
├── index.html
├── README.md
├── LICENSE
├── content/
│   └── semana-01.json
└── docs/
    ├── BACKLOG-E-VALIDACAO.md
    ├── CONTEUDO-E-REVISAO.md
    ├── PADRAO-EDITORIAL.md
    ├── ESQUEMA-DE-CONTEUDO.json
    ├── FLUXO-DE-APROVACAO.md
    ├── PLANO-DE-INTEGRACAO.md
    ├── PESQUISA-PUBLICA-E-LICENCAS.md
    └── SEMANA-01-BANCO-EDITORIAL.md
```

## Estado atual e limitações

- O aplicativo carrega `content/semana-01.json` e aceita exclusivamente perguntas com status `aprovado` ou `publicado`, validando os campos essenciais. As sete perguntas atuais continuam em `rascunho`, portanto não são exibidas.
- Enquanto não houver perguntas aprovadas, o site mantém Enoque como conteúdo demonstrativo. Esse conteúdo não deve ser confundido com uma pergunta aprovada.
- A seleção diária é determinística pela data local do navegador. A pergunta muda automaticamente na mudança do dia local quando houver mais de uma pergunta aprovada disponível.
- O progresso é salvo em `localStorage` no próprio dispositivo; não há conta, sincronização, analytics ou envio das respostas para servidor. Limpar os dados do navegador apaga esse progresso.
- O botão “Refazer desafio” limpa a tentativa do dia atual, permitindo responder novamente.
- As regras e critérios de integração estão documentados em `docs/PLANO-DE-INTEGRACAO.md`. A revisão humana das sete perguntas continua pendente.
- Ao abrir o arquivo diretamente por `file://`, o navegador pode bloquear a leitura do JSON; nesse caso, o site permanece em modo demonstrativo. No GitHub Pages, o carregamento ocorre pela mesma origem do site.

## Licenças e direitos

O código original deste protótipo é disponibilizado sob MIT (ver `LICENSE`). O texto editorial original da pergunta e da explicação pode ser reutilizado sob CC BY 4.0, com atribuição a “Missão 365 / equipe editorial”, sem implicar endosso institucional da CBB. Nenhum texto bíblico integral de tradução moderna foi copiado. Antes de incorporar versículos, imagens, fontes ou conteúdo de terceiros, verificar a licença e cumprir atribuição/limites de reprodução. Não importar automaticamente conteúdo de repositórios de quizzes.
