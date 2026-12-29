# Manual de utilização

## Preparar e substituir os dados

Utilize o [guia inicial](Inicio.md) para a primeira importação. O P03 fornece consultas e o P07 fornece prescrições. Exporte uma única folha visível por livro e conserve títulos, filtros, cabeçalhos, linhas de detalhe e total geral. Em P03 selecione Total para Médico Familia e Mobilidade. Evite editar códigos, converter para CSV ou mudar apenas a extensão.

A aplicação identifica o conteúdo e corrige uma troca dos dois ficheiros. Perante tipo repetido, mês incompatível ou estrutura inválida, volte a exportar o par. Para mudar de período, abra Configurações > Importação. «Cancelar» permite abandonar a proposta. Uma tentativa inválida conserva a sessão ativa. Após confirmação, confira novamente o contexto e refaça as seleções.

## Verificar antes de comparar

Em Qualidade dos dados consulte Reconciliação, Cobertura, Elegibilidade e Validação estrutural. Um médico presente só numa fonte pode contribuir para um total bruto sem fornecer uma taxa. Uma equipa parcial merece revisão. Consulte o motivo de exclusão individual antes de interpretar ausências.

Em Catálogo de classificação, mostre Todo o catálogo ou Por classificar, pesquise a designação e confirme a área. Altere a tipologia e escolha «Guardar alterações». «Repor automática» retira uma correção individual. «Repor todas as classificações» tem alcance global, incluindo correções de exames ausentes. Verifique o estado apresentado antes de sair.

## Escolher a vista

- Visão geral permite localizar concentrações de volume e despesa. Na curva acumulada, leia quantos exames atingem cada patamar. Uma concentração elevada pode resultar de poucos exames muito frequentes ou dispendiosos.
- Exame permite comparar entidades para a mesma designação. Quando há homónimos, confirme a área após o travessão. Consulte a dica para ler o nome por extenso.
- Médico permite relacionar atividade e perfil de prescrição. Compare consultas e cobertura antes de interpretar diferenças de taxa.
- Equipa reúne o perfil coletivo e a Composição intraequipa. Observe a participação dos membros e a eventual cobertura parcial.
- Análise transversal reúne Variabilidade, Desvios e Economia. Escolha médicos ou equipas, a tipologia e os exames. Compare a ordenação por desvio com os montantes e verifique se a vista restringe os resultados aos sinalizados.
- Configurações reúne Importação, Qualidade dos dados, Metodologia, Análise de sensibilidade e Documentação.

## Ler e reproduzir uma comparação

Os filtros podem variar entre vistas. Sem uma lista específica, considere os exames da tipologia ativa. Se a interseção estiver vazia, alargue a tipologia ou limpe a seleção. Nos gráficos comparativos, o ponto cheio representa a taxa observada, o círculo vazio a referência e a faixa o intervalo entre quartis. Consulte as dicas e o detalhe disponível. Um asterisco junto de zero indica uma ausência tratada como zero.

Em Metodologia escolha a base, a referência, o mínimo mensal e os critérios. Use «Aplicar alterações» e confirme que consta «Configuração em vigor». Para voltar aos valores iniciais, use «Repor predefinições» e verifique se há alterações por aplicar. Na Análise de sensibilidade compare entradas e saídas antes de aplicar uma alternativa. Cancele a confirmação para conservar a configuração anterior.

Registe período, cobertura, nível, seleção, base, referência e limites ao comunicar uma conclusão. Por exemplo, uma taxa maior por 100 presenciais pode resultar apenas de um denominador menor. Consulte a [metodologia](Metodologia.md).

## Limites de utilização

A validação disponível cobre Chrome em macOS. Outras plataformas permanecem por confirmar. A largura de 390 px foi emulada. Prefira uma janela ampla se os rótulos forem difíceis de ler. A acessibilidade foi avaliada parcialmente e a leitura integral dos gráficos SVG com leitor de ecrã continua por verificar.

Não há IA, ligação direta ao MIM@uf, servidor, necessidade de rede ou produção de PowerPoint. Em file://, mudar o perfil ou caminho pode afetar as preferências. Se surgir um aviso de gravação, confira os parâmetros após reabrir. A limpeza de dados locais pelo navegador pode afetar outras preferências e não garante eliminação forense.
