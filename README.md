# PrescriMetrics

**Análise da prescrição de MCDT nos cuidados de saúde primários**
Versão 10.7 · Ana Beatriz Guimarães · Português de Portugal

Como varia a prescrição de exames entre equipas quando se tem em conta o número de consultas? O PrescriMetrics reúne dois relatórios Excel exportados do MIM@uf e permite explorar quantidades, taxas e despesa SNS por exame, médico e equipa.

[**Pedir acesso gratuito**](ACESSO.md) · [Guia em PDF](Guia.pdf) · [Metodologia](Metodologia.md) · [Licença](LICENSE.md)

![Visão geral da unidade fictícia, com volume e despesa por exame](imagens/visao-geral.png)

## Experimentar a versão 10.7

A aplicação é distribuída separadamente, mediante autorização. Este repositório contém os manuais, imagens e exemplos. Use **Issues → New issue → Pedir acesso ou autorização** para contactar a autora. Não publique dados reais ou anexos.

Com o pacote autorizado, abra o HTML localmente no Chrome. Não precisa de instalar um servidor. Selecione os livros [P03 de consultas](demo/P03_Demo.xlsx) e [P07 de exames](demo/P07_Demo.xlsx). Confirme «Unidade Fictícia — DEMO», janeiro a março de 2030, e escolha **Confirmar importação**. Todos os valores do exemplo são fictícios.

| Indicador | Resultado com as predefinições |
|---|---:|
| Consultas totais | 1 560 |
| Consultas presenciais | 1 240 |
| Exames prescritos | 1 670 |
| Valor SNS | 8 499 € |
| Exames por 100 consultas totais | 107,1 |

Em **Configurações → Metodologia**, escolha ambos os denominadores. A taxa passa para 134,7 por 100 consultas presenciais porque o denominador é menor. A quantidade de exames mantém-se. Em **Análise transversal**, compare a dispersão entre os oito códigos fictícios.

![Variabilidade das taxas de prescrição no exemplo fictício](imagens/variabilidade.png)

## Interpretar com prudência

Uma diferença de taxa pode justificar uma revisão do contexto. Não permite concluir se uma prescrição é clinicamente adequada. A aplicação funciona offline e guarda localmente a metodologia aplicada e as classificações manuais. O ambiente confirmado é Chrome em macOS. Consulte os [limites de utilização](DISCLAIMER.md) e a [validação técnica](docs/Validacao.md).

## Documentação

[Início rápido](Inicio.md) · [Manual de utilização](Utilizacao.md) · [Dicionário](docs/Dicionario.md) · [Notas da versão](CHANGELOG.md)

[Privacidade](PRIVACY.md) · [Segurança](SECURITY.md) · [Autoria e componentes](NOTICE.md)

## Como citar

Guimarães, Ana Beatriz (2026). *PrescriMetrics* (versão 10.7) [Software]. Consulte os [metadados de citação](CITATION.cff).

© 2026 Ana Beatriz Guimarães. Todos os direitos reservados sobre os elementos próprios. Utilização gratuita nas condições da licença.
