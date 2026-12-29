![PrescriMetrics — Análise da prescrição em cuidados de saúde primários](imagens/banner.svg)

# PrescriMetrics

**Versão 10.7 · Ana Beatriz Guimarães · Portugal** · [English overview](docs/English.md)

O PrescriMetrics ajuda médicos de família, internos e equipas de saúde a perceber como varia a prescrição de meios complementares de diagnóstico e terapêutica (MCDT). A partir de dois relatórios Excel do MIM@uf, permite comparar exames, atividade assistencial e despesa SNS.

**Utilização gratuita mediante autorização · Funciona offline no Chrome em macOS · Sem instalação da aplicação**

## Obter a aplicação

Este repositório contém manuais e exemplos fictícios. **O ZIP do botão Code não inclui a aplicação.** O ficheiro HTML é entregue separadamente a quem tiver autorização.

Os pedidos ficam associados ao perfil GitHub e, num repositório público, podem ser lidos por qualquer pessoa. Não inclua contactos, identificação da unidade, dados clínicos ou anexos.

[**Pedir acesso gratuito**](https://github.com/anabeagui/PrescriMetrics/issues/new?template=acesso.yml) · [Condições de acesso](docs/ACESSO.md) · [Perguntas frequentes](docs/FAQ.md) · [Licença](LICENSE.md)

## O que pode explorar

- **Visão geral e Exame** — identifique os exames mais frequentes ou dispendiosos e compare as respetivas taxas.
- **Médico e Equipa** — relacione a prescrição com o volume de consultas e observe diferenças dentro da equipa.
- **Análise transversal e Configurações** — compare a dispersão, mude de referência e investigue o efeito dos limiares.

[![Exemplo fictício de volume de exames e despesa SNS](imagens/visao-geral.png)](imagens/visao-geral.png)

[Ver os seis separadores em tamanho integral](docs/Galeria.md)

## Porque muda a taxa quando se contam apenas consultas presenciais?

Com o pacote autorizado, abra PrescriMetrics.html no Chrome. Selecione os livros [P03 de consultas](demo/P03_Demo.xlsx) e [P07 de exames](demo/P07_Demo.xlsx). Confirme «Unidade Fictícia — DEMO», janeiro a março de 2030, e escolha **Confirmar importação**. Os dados e preços são fictícios.

Em **Configurações → Metodologia**, escolha ambos os denominadores e aplique as alterações.

| Base | Consultas | Exames | Exames por 100 consultas |
|---|---:|---:|---:|
| Total | 1 560 | 1 670 | 107,1 |
| Presencial | 1 240 | 1 670 | 134,7 |

O volume de exames e a despesa de 8 499 € mantêm-se. A taxa aumenta porque se divide a mesma quantidade por menos consultas. Uma diferença estatística, por si só, não demonstra inadequação clínica.

[![Dispersão das taxas entre oito códigos fictícios](imagens/variabilidade.png)](imagens/variabilidade.png)

## Privacidade e limites

A aplicação processa os relatórios localmente e guarda no navegador a metodologia aplicada e as classificações manuais. Não carregue relatórios reais no GitHub. A validação externa e a avaliação integral da acessibilidade continuam por realizar.

[Privacidade](docs/PRIVACY.md) · [Segurança](SECURITY.md) · [Validação técnica](docs/Validacao.md) · [Limites](docs/DISCLAIMER.md)

## Documentação e contacto

[Guia PDF](docs/Guia.pdf) · [Início rápido](docs/Inicio.md) · [Manual](docs/Utilizacao.md) · [Metodologia](docs/Metodologia.md) · [Dicionário](docs/Dicionario.md) · [Notas da versão](CHANGELOG.md)

O contacto é feito exclusivamente pelo GitHub. [Pedir autorização especial](https://github.com/anabeagui/PrescriMetrics/issues/new?template=autorizacao.yml) · [Colocar uma dúvida ou sugerir uma melhoria](https://github.com/anabeagui/PrescriMetrics/issues/new?template=duvidas.yml)

## Como citar

Guimarães, A. B. (2026). *PrescriMetrics* (versão 10.7) [Software]. GitHub. https://github.com/anabeagui/PrescriMetrics

[Metadados de citação](CITATION.cff) · [Autoria e componentes](docs/NOTICE.md)

© 2026 Ana Beatriz Guimarães. Todos os direitos reservados sobre os elementos próprios.
