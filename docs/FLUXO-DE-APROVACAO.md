# Fluxo de aprovação editorial — Missão 365

**Versão:** 1.0  
**Regra de publicação:** nenhuma pergunta entra no conteúdo público apenas por ter sido redigida ou revisada por IA.

## Etapas obrigatórias

1. **Redação — rascunho**
   - Criar a ficha conforme `PADRAO-EDITORIAL.md`.
   - Atribuir ID único (`BIB-001`, `BIB-002`...).
   - Conferir se a pergunta pode ser respondida diretamente pela referência bíblica.

2. **Revisão bíblica**
   - Conferir pergunta, alternativas, gabarito, justificativa e referências no texto bíblico.
   - Verificar se existe uma única resposta correta.
   - Registrar aprovação ou ajustes solicitados.

3. **Revisão histórico-literária**
   - Conferir contexto, gênero, cenário e afirmações históricas.
   - Identificar claramente o que é dado textual, interpretação ou hipótese.
   - Não preencher lacunas do texto com especulação.

4. **Revisão teológica batista**
   - Conferir a explicação teológica à luz das Escrituras e da Declaração Doutrinária da Convenção Batista Brasileira.
   - Sinalizar temas em que há posições batistas distintas ou debate interpretativo.
   - Não afirmar que a CBB endossa o aplicativo.

5. **Revisão pedagógica e linguística**
   - Avaliar clareza, dificuldade, plausibilidade das alternativas, linguagem e aplicação.
   - Verificar se a explicação ensina sem constranger quem errou.

6. **Direitos e referências**
   - Confirmar edição, titular, licença, limite de reprodução e atribuição de qualquer conteúdo de terceiros.
   - Se não houver autorização clara, não reproduzir o texto; manter apenas a referência e uma explicação original.
   - Registrar fontes consultadas.

7. **Aprovação editorial**
   - Um responsável humano identificado confere todas as etapas.
   - Registrar nome/função, data e versão aprovada.
   - Alteração substantiva posterior reabre as revisões pertinentes e incrementa a versão.

8. **Publicação e monitoramento**
   - Somente registros com status `aprovado` podem ser selecionados para publicação.
   - Depois da publicação, registrar a versão disponibilizada.
   - Se houver erro, retirar ou corrigir o item, registrar a ocorrência e publicar nova versão após revisão.

## Estados permitidos

| Estado | Significado | Pode aparecer no site? |
|---|---|---|
| `rascunho` | Em elaboração, sem revisão concluída | Não |
| `em_revisao` | Encaminhado aos revisores | Não |
| `ajustes_solicitados` | Há correções pendentes | Não |
| `aprovado` | Todas as revisões e a aprovação humana foram concluídas | Sim, após inclusão controlada na versão do site |
| `publicado` | Item aprovado e efetivamente disponibilizado | Sim |
| `retirado` | Item removido por correção, direitos ou decisão editorial | Não |

## Critérios mínimos para mudar para “aprovado”

- Revisões bíblica, histórico-literária, teológica batista e pedagógica marcadas como aprovadas.
- Direitos marcados como aprovados ou não aplicáveis, com justificativa.
- Revisor humano e data de aprovação registrados.
- Pergunta, gabarito, explicação e referências conferidos na versão final.
- Teste técnico concluído: resposta correta/incorreta, gabarito oculto antes da resposta, reinício, compartilhamento sem revelar resposta e acessibilidade básica.

## Como usar o esquema de dados

O arquivo `ESQUEMA-DE-CONTEUDO.json` define os campos e os estados aceitos para registros futuros. Ele não aprova conteúdo automaticamente e não substitui a revisão humana. Antes de integrar o banco ao site, validar cada registro contra esse esquema e filtrar exclusivamente itens com status `aprovado` ou `publicado`.

## Responsabilidade

A IA pode auxiliar na pesquisa, estruturação, comparação e revisão preliminar. A decisão de aprovação doutrinária e editorial pertence a revisores humanos qualificados. Os papéis descritos neste processo são etapas de trabalho, não agentes autônomos que ficam executando tarefas em segundo plano.
