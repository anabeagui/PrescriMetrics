# Dicionário de dados e estruturas

## Contrato de entrada

Um XLSX por relatório, uma folha visível e nenhuma outra, metadados em A, cabeçalhos específicos, detalhe e linha A = Total no fim. Validar o filtro Mês com meses AAAA-MM distintos e comparar a lista e os filtros Unidade Funcional / Polo Hospitalar, Mês e Flag Médico Família. No P03, Médico Familia e Mobilidade exigem Total. O conteúdo determina o tipo. Os nomes dos livros não são chaves.

A contém o código textual em ambos. O importador não conserva B no registo analítico. Uma letra maiúscula de A a Z seguida de inteiro positivo sem zero inicial identifica o médico. A primeira letra define a equipa. Sufixo exatamente 1 indica especialista e os restantes indicam interno, por convenção do projeto. Códigos inválidos são rejeitados no processamento.

## P03.R04 | Consultas e Utilizadores

Uma linha por código A e local C. Há duas linhas de cabeçalho. D, Tipo Contacto / Métrica, deve estar vazio no detalhe.

- E e F correspondem a consultas diretas, usadas como presenciais, e utilizadores diretos.
- G e H correspondem a consultas indiretas e utilizadores indiretos.
- I e J correspondem a consultas totais e utilizadores totais. I suporta a elegibilidade. As somas de utilizadores não identificam pessoas distintas entre linhas.

Se E e I estiverem disponíveis, I inferior a E ou E + G diferente de I com G conhecido invalida as componentes de consultas afetadas. Chaves duplicadas comprometem a agregação individual.

## P07.01.R02 | MCDTs Prescritos

Uma linha por A, área C e designação D. E é a coluna Métrica, vazia no detalhe. F contém SNS Exames Prescritos em euros, convertido em cêntimos inteiros. G e H identificam PVP e taxa moderadora no cabeçalho e ficam fora das medidas importadas. I conta exames e J requisições. J não é uma contagem deduplicada de requisições entre exames.

As contagens são inteiros não negativos. Admitem-se números e texto localizado, com milhares por ponto ou espaço e vírgula decimal até duas casas para SNS. Vazio torna-se null. Um formato numérico inválido bloqueia a importação. O total publicado fica separado do detalhe. Para as seis medidas P03 e três P07, diferença = publicado − detalhe e percentagem = 100 × diferença / publicado se positivo.

## Do livro à análise

Cada fonte conserva tipo, folha, metadados, unidade, meses, filtros, detalhe e total. Cada registo guarda linha, campos originais selecionados e valores normalizados. A medida associa n a estado observado, zero assumido, desconhecido ou inválido. A reconciliação e os eventos acompanham os agregados.

O catálogo usa o par original [C,D] serializado em JSON. O índice de apresentação é temporário. A classificação automática começa por análises clínicas e anatomia patológica como laboratoriais. Depois reserva «Punção aspirativa» inicial para revisão, antes de classificar radiologia e medicina nuclear como imagiológicos. Em EXAMES COMUNS usa prefixos, por exemplo Ecografia para imagem e Espirometria para outros. As áreas adicionais enumeradas em processamento.js são Outros MCDTs. O restante fica Por classificar. A correção manual prevalece para a chave exata.

A expansão médico × exame cria pares mesmo sem linha. Equipa × exame agrega membros. A unidade resume o conjunto. Cada nível comparativo tem perspetivas TA, TM, PA e PM, combinando totais ou presenciais com agregada ou mediana. Cada par guarda observado, consultas, esperado, desvios, custo e 64 estados (+, −, 0 ou ?). Ver [regras analíticas](../Metodologia.md).
