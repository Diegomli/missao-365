# Backlog priorizado e validação

## P0 — antes de divulgar publicamente

- [ ] Revisão final da pergunta 001 por leitor/revisor batista alinhado à CBB.
- [ ] Publicar em GitHub Pages após o responsável criar/autorizar repositório.
- [ ] Testar em Android, iPhone e desktop; validar foco por teclado, leitor de tela e contraste.
- [ ] Testar resposta certa, cada resposta errada, reinício e compartilhamento.
- [ ] Incluir página simples “Sobre / critérios editoriais / contato” antes de divulgação ampla.

## P1 — validação do hábito, sem cobrar

- [x] Preparar rascunho editorial de 7 perguntas em `docs/SEMANA-01-BANCO-EDITORIAL.md` (aguardando revisão humana; não equivale a aprovação/publicação).
- [x] Estruturar as 7 fichas em `content/semana-01.json` e validar IDs, alternativas, gabaritos, campos obrigatórios e estados de revisão; conteúdo continua em rascunho.
- [ ] Revisar as 7 fichas com revisor bíblico e teológico batista antes de integrar ao aplicativo.
- [x] Implementar seleção diária determinística por data local, filtro exclusivo de perguntas aprovadas/publicadas e progresso local sem cadastro. A interface mantém Enoque como demonstração enquanto não houver perguntas aprovadas; navegação automática ocorre na mudança da data local.
- [ ] Criar botão de feedback editorial (“encontrei erro”); não coletar dados pessoais nesta fase.
- [ ] Rodar teste moderado com 10–15 pessoas voluntárias de diferentes faixas de familiaridade bíblica.
- [ ] Medir manualmente: compreensão da pergunta, conclusão, clareza da explicação, vontade de voltar amanhã e confiança no conteúdo.

## P2 — somente após sinais positivos

- [ ] Biblioteca de perguntas categorizada por livro/tema/dificuldade.
- [ ] Persistência opcional e privacidade clara; avaliar backend apenas se houver necessidade demonstrada.
- [ ] Métricas agregadas com consentimento e minimização de dados.
- [ ] Calendário editorial e processo de revisão com histórico de versões.

## P3 — fora do MVP gratuito inicial

- [ ] Conta, ranking, comunidade, notificações e monetização. Não desenvolver nem ativar cobrança sem decisão posterior explícita.

## Protocolo de validação sugerido

**Amostra:** 10–15 voluntários; não tratar como pesquisa representativa.  
**Sessão:** 5–8 minutos, em celular próprio.  
**Tarefas:** abrir a página, responder sem ajuda, explicar com as próprias palavras por que a resposta é correta, reiniciar e tentar compartilhar.  
**Perguntas pós-teste:** a pergunta foi clara? A explicação acrescentou contexto? O conteúdo pareceu confiável? Você voltaria amanhã? O que impediria?  
**Critério inicial para continuar:** pelo menos 8/10 concluem sem ajuda; pelo menos 7/10 consideram a explicação clara; pelo menos 6/10 dizem que provavelmente voltariam. Esses limites são hipóteses de decisão, não benchmarks de mercado.  
**Privacidade:** não recolher nome, telefone, e-mail ou denominação. Registar apenas contagens agregadas e observações sem identificação, com consentimento.

## Riscos principais

| Risco | Mitigação |
|---|---|
| Erro bíblico ou doutrinário | Revisão humana antes de publicar; referências verificáveis; corrigir publicamente versões erradas |
| Violação de direitos autorais | Não copiar traduções modernas nem questões de terceiros sem licença clara |
| Dependência de serviço gratuito | Site estático sem backend; manter cópia local e exportável |
| Exposição de dados | Não pedir cadastro; não inserir dados sensíveis; informar que Pages registra IP para segurança |
| Baixa retenção | Validar retorno voluntário antes de construir funcionalidades caras |
| Acessibilidade insuficiente | Testes com teclado, leitor de tela, contraste e telas pequenas |

## Custos de referência

- GitHub Pages: R$ 0 no plano Free quando o repositório é público; sujeito aos termos e limites do GitHub.
- Domínio próprio: opcional e pago ao registrador; não necessário para validar.
- Supabase Free: US$ 0, 500 MB de banco, 5 GB egress, até 2 projetos ativos e pausa por inatividade; não necessário agora.
- Supabase Pro: a partir de US$ 25/mês conforme página oficial consultada; não contratar nesta fase.
- Custos adicionais atuais: nenhum contratado ou ativado neste protótipo.
