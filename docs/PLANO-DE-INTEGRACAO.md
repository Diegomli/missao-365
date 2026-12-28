# Plano técnico de integração do banco de perguntas

**Versão:** 1.0  
**Status:** especificação pronta; integração em código pendente de implementação e testes.

## Objetivo

Conectar o banco editorial JSON ao aplicativo estático sem permitir que perguntas em rascunho, em revisão ou com ajustes solicitados apareçam no desafio público.

## Regras obrigatórias de publicação

1. O carregador aceita exclusivamente perguntas com status igual a 'aprovado' ou 'publicado'.
2. A aprovação exige os campos e revisões definidos em 'docs/ESQUEMA-DE-CONTEUDO.json' e no fluxo editorial.
3. Nenhuma pergunta pode ser promovida automaticamente por código, data, pontuação ou ausência de erro técnico.
4. O conteúdo demonstrativo atual de Enoque permanece identificado como demonstração e não deve ser confundido com pergunta aprovada.
5. Se não houver perguntas aprovadas, o aplicativo mantém a experiência demonstrativa atual e informa que o banco editorial ainda está em preparação. Não exibe rascunhos nem uma tela quebrada.

## Seleção do desafio diário

- Usar a data local do navegador (getFullYear, getMonth, getDate), não toISOString() para formar a chave do dia.
- Formar uma chave estável no padrão 'AAAA-MM-DD'.
- Ordenar as perguntas elegíveis por ID antes da seleção.
- Calcular o índice do dia a partir de uma data-base documentada e aplicar módulo pela quantidade de perguntas elegíveis.
- A mesma data local e o mesmo conjunto de perguntas devem produzir a mesma pergunta em todos os acessos.
- Uma mudança no conjunto publicado pode alterar a sequência futura; por isso, cada registro de progresso deve guardar o ID e a versão da pergunta respondida.

## Progresso local e privacidade

- Guardar somente data local, ID da pergunta, versão, alternativa selecionada, acerto e data/hora da resposta.
- Usar localStorage; não exigir conta, e-mail ou telefone.
- Não enviar respostas ou identificadores para servidor, analytics ou terceiros.
- O botão de reinício pode limpar apenas a tentativa do dia, com confirmação visual clara; não deve apagar todo o histórico inadvertidamente.
- Informar que limpar os dados do navegador também apaga o progresso local.

## Experiência de resposta

Antes da resposta, mostrar apenas enunciado e alternativas. Não renderizar gabarito, justificativa, explicação, aplicação ou referências cruzadas em elementos ocultos no HTML.

Depois da resposta, mostrar:
- resultado e alternativa correta;
- justificativa;
- referência para leitura na Bíblia do participante;
- contexto histórico-literário;
- explicação teológica;
- aplicação prática;
- referências cruzadas.

Renderizar textos editoriais como texto, não como HTML interpretável. Evitar innerHTML com conteúdo proveniente do JSON.

## Acessibilidade e robustez

- Botões nativos, foco visível e operação por teclado.
- Feedback anunciado com aria-live.
- Estado de carregamento, ausência de perguntas aprovadas e erro ao carregar JSON tratados sem quebrar o desafio demonstrativo.
- Validar campos essenciais em tempo de carregamento; rejeitar registro malformado.
- Não carregar conteúdo remoto externo nem introduzir dependências pagas.

## Testes de aceite antes de ativar o banco

1. Com as sete perguntas em rascunho, nenhuma delas aparece no desafio público.
2. Com uma pergunta de teste aprovada em ambiente de teste, ela pode ser selecionada e respondida.
3. Uma pergunta em_revisao ou ajustes_solicitados nunca aparece.
4. A mesma data local retorna a mesma pergunta após atualizar a página.
5. A data local seguinte avança conforme a regra de seleção.
6. Uma resposta é salva localmente e não aparece em outro navegador/dispositivo.
7. A explicação e o gabarito só aparecem depois da escolha.
8. Falha de rede ao buscar o JSON não impede o uso do conteúdo demonstrativo.
9. Nenhum texto integral de tradução bíblica é exibido sem licença e atribuição verificadas.
10. Testes manuais em desktop e celular, teclado e leitor de tela.

## Estado atual

A coleção 'content/semana-01.json' contém sete perguntas em rascunho. Portanto, a regra de segurança determina que **zero perguntas dessa coleção sejam publicadas neste momento**. A integração funcional e a navegação diária devem ser ativadas somente após revisão humana, aprovação formal e testes de aceite.
