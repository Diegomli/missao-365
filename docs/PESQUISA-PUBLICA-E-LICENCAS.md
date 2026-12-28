# Pesquisa pública — 28/12/2026

Esta análise é uma triagem, não parecer jurídico. Revalidar as páginas e os termos antes de incorporar material de terceiros.

## CBB

A página institucional da Convenção Batista Brasileira publica a Declaração Doutrinária. O texto afirma que as Escrituras são a única regra de fé e conduta e, no artigo I, trata da autoridade das Escrituras. Referência oficial: https://convencaobatista.com.br/site/pagina.php?MEN_ID=22

## GitHub e hospedagem

- GitHub Pages publica HTML, CSS e JavaScript estáticos diretamente de um repositório. No GitHub Free, o repositório precisa ser público. O próprio GitHub alerta que o site publicado é acessível publicamente e informa que registra IP dos visitantes para segurança.
- Para este MVP, publicar a partir de `main` e `/ (root)` é suficiente; não é necessário framework, build ou Actions personalizado.
- Documentação: https://docs.github.com/pt/pages/getting-started-with-github-pages/creating-a-github-pages-site e https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Repositórios e bibliotecas examinados

1. `elyse502/Bible-Quiz`: exemplo simples de quiz com HTML/JS/CSS e licença MIT declarada no README. Útil como referência de estrutura, não como fonte de perguntas. Não copiamos código nem conteúdo.
2. `thiagobodruk/bible`: contém dados bíblicos em JSON/XML e informa que a licença MIT cobre a estrutura/scripts, mas **não** os textos das traduções; cada versão mantém seus próprios direitos e precisa de verificação individual. Não incorporar automaticamente.
3. `BibliaJFAAL/JFAAL`: README declara o código sob MIT e o texto JFAAL sob CC BY 3.0 Brasil, com atribuição; descreve uma base Almeida 1911 e atualização assistida por IA. É candidato para avaliação futura, não adotado. Antes de uso, conferir a licença no arquivo, integridade textual, origem e adequação editorial; não presumir que MIT do repositório libera o conteúdo bíblico.
4. API.Bible: diferencia versões Open Access de versões com licença padrão ou licença específica; NAA e ARA da Sociedade Bíblica do Brasil aparecem como Standard License. Não assumir que podem ser reproduzidas gratuitamente em aplicativo.
5. SBB: a NAA é apresentada pela SBB como revisão de sua tradução, publicada com exclusividade. Para reproduzir texto integral ou trechos relevantes, obter autorização/confirmar termos aplicáveis.

## Recomendação de direitos autorais

No MVP atual, manter somente referências bíblicas e paráfrase editorial original. Não incluir texto integral de NAA, NVI, ARA ou outra tradução moderna sem autorização/licença expressa. Mesmo quando a base histórica é de domínio público, conferir a licença da revisão, transcrição, edição e arquivo específico. Guardar registro de fonte, versão, licença, atribuição e data de consulta para cada ativo externo.

## Custos observados nas páginas oficiais

- GitHub Pages: disponível no GitHub Free para repositórios públicos; sem cobrança de hospedagem neste cenário, sujeito às condições e limites do serviço.
- Supabase: Free listado a US$ 0/mês, 500 MB de banco, 5 GB egress, 1 GB storage e até dois projetos ativos; projetos Free podem pausar após uma semana de inatividade. Pro aparece a partir de US$ 25/mês. Nenhum backend é necessário para o MVP.

Fontes: https://supabase.com/pricing ; https://www.api.bible/bibles ; https://www.sbb.org.br/a-biblia-sagrada/a-biblia-em-portugues/joao-ferreira-de-almeida/nova-almeida-atualizada
