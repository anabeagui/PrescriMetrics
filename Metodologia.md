# Manual metodológico

## Que atividade entra na comparação?

O período reúne M meses distintos indicados nos filtros. Os valores são do período inteiro. Não se reconstrói uma série mensal. As quantidades referem-se a exames prescritos. Uma requisição pode incluir vários exames. Os utilizadores não servem de denominador.

O universo descritivo parte da união dos códigos válidos. A cobertura comum exige presença nos dois livros. O mínimo individual usa consultas totais / M, mesmo para uma análise presencial. Por defeito exige pelo menos 20 por mês em média. O mínimo configurável é inteiro e não negativo. Atividade desconhecida impede a elegibilidade individual. A unidade e as equipas conservam membros abaixo do mínimo. A referência entre equipas calcula-se sobre equipas, cada uma agregando os membros utilizáveis.

Para cada exame e base, some apenas parcelas com quantidade O conhecida e consultas C positivas no mesmo médico. Some os respetivos denominadores uma vez por médico. Para SNS, repita a associação com montante conhecido. A cobertura pode diferir. Nas seleções conjuntas, exige-se que a medida esteja disponível para todos os exames selecionados no médico antes de o agregar. Um total bruto pode incluir parcelas sem base associável.

## Zeros e indisponibilidade

- Um zero explícito é observado. Para um médico presente no P07 sem linha de determinado exame do catálogo, assumem-se zero exames e zero SNS. O zero assinalado com asterisco merece atenção se a fonte estiver incompleta.
- Sem médico no P07 não se preenche a ausência com zeros. Um vazio numa linha existente é desconhecido. ND indica valor indisponível. Dentro de cada agregado individual, uma parcela em falta invalida a soma dessa medida. Entre médicos somam-se parcelas conhecidas.
- Sem O, C positivo ou referência, o desvio não é avaliável. Se o esperado for zero, ainda pode haver diferença absoluta com sinal algébrico, mas a percentagem e a sinalização são NA. «Não sinalizado» pressupõe comparação avaliável.

## Taxas e referências

Taxa = 100 × O / C. A base inicial é consultas totais. Pode escolher presenciais ou apresentar ambas separadamente. A taxa pode ultrapassar 100. A referência inicial R é 100 × soma(O) / soma(C) sobre entidades válidas, incluindo a própria. A alternativa é a mediana das taxas individuais do nível escolhido, com igual peso por entidade e média dos dois centros quando o número é par.

Esperado E = C × R / 100. Desvio Δ = O − E. Desvio relativo = 100 × Δ / E quando E > 0. A ordenação por magnitude usa |Δ|. As decisões usam frações inteiras antes do arredondamento apresentado.

Exemplo fictício. Com 12 e 8 exames em 40 e 60 consultas, as taxas são 30 e 13,33 por 100. A referência agregada é 20 e a mediana é cerca de 21,67. Pela agregada, a primeira entidade tem E = 8, Δ = +4 e +50%. No modo fixo inicial falta atingir o limite de 10 exames de diferença. O par é avaliável e fica sem sinal.

## Limiares e sensibilidade

A combinação inicial 22 usa 50%, 10 e 5 em modo fixo. Exige simultaneamente |100 × Δ / E| ≥ p, |Δ| ≥ a × f e E ≥ e × f. O fator f é 1 em modo fixo e M / 12 em proporcional. Só os dois critérios quantitativos variam com o período. A igualdade conta. Δ positivo sinaliza acima e negativo abaixo.

A grelha cruza p em 25, 50, 75 ou 100%, a em 5, 10, 20 ou 50 e e em 1, 5, 10 ou 20. São 64 combinações por perspetiva. Entradas e saídas comparam o conjunto de pares sinalizados com a configuração em vigor. Cobertura = 100 × avaliáveis / pares. Frequência de sinais = 100 × sinalizados / avaliáveis. Sem divisor positivo não há percentagem. Janelas curtas carecem de validação empírica.

## Dispersão, concentração e economia

Nos valores válidos ordenados, o quantil de ordem q interpola os vizinhos da posição q × (n − 1), contando desde zero. AIQ = Q3 − Q1. AIQ relativo = 100 × AIQ / mediana se positiva. Com menos de quatro taxas a apresentação estatística omite quartis e amplitude. A curva ordena exames por quantidade ou SNS decrescente. Peso = 100 × valor / total da seleção. Os cortes indicam o primeiro número de exames que atinge 50%, 80% ou 90% do total positivo.

Custo por 100 = 100 × SNS em euros / consultas associadas ao SNS. O valor unitário do exame usa SNS da unidade em euros / quantidade positiva total desse exame. Fica indisponível se faltar SNS para alguma quantidade positiva ou faltar uma base válida. Diferença estimada = Δ × valor unitário. No exemplo, a 2 euros por exame, +4 corresponde a +8 euros, mesmo sem sinal.

Some separadamente diferenças positivas e negativas conhecidas no âmbito apresentado. Na sensibilidade contam apenas pares sinalizados. O volume de desvios soma |Δ|. Não confunda estimativas com despesa observada ou poupança realizável. A comparação é descritiva, sem ajustamento clínico individual ou teste de significância. Não permite concluir sobre adequação, qualidade ou causalidade.
