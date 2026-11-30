# Roteiro de Apresentação — 3º Checkpoint A3 (Spring PetClinic)

Script completo, slide a slide, pra ler e treinar antes da apresentação. Fala em primeira pessoa, já com o texto pronto — só ajustar com suas palavras se quiser.

---

## Slide 1 — Capa (BETO)

> "Boa tarde a todos. Hoje a gente vai apresentar o terceiro checkpoint da nossa A3 de Garantia da Qualidade de Software, em cima do sistema Spring PetClinic, com front em Angular e back em REST/Java. Nesse checkpoint a gente seguiu testando o sistema, encontramos defeitos novos, corrigimos parte deles e vamos mostrar tudo isso com números reais e prints de tela."

---

## Slide 2 — Agenda (BETO)

> "Rapidinho, o roteiro de hoje: eu começo mostrando os casos de teste que encontramos. Depois o Ian fala dos testes automatizados, das métricas e da decisão de qualidade. Em seguida o Samuel assume a parte mais técnica — inspeção de código, bug tracking e a refatoração que fizemos. E pra fechar, o Armando mostra as evidências, o post no LinkedIn, o cronograma e encerra a apresentação."

---

## Slide 3 — Casos de Teste (BETO)

> "Nos testes exploratórios que fizemos no sistema rodando — Angular por cima, backend em Docker por trás — encontramos 3 defeitos. O primeiro, CT-01, é no cadastro de Owner: a gente preenche os dados certinhos, manda submeter, e o sistema simplesmente não processa a inclusão. Esse é o mais grave, porque trava o fluxo principal do cliente. O segundo, CT-02, é em Pet Types e Specialties: o sistema aceita números no nome e aceita nomes repetidos, quando não deveria. E o terceiro, CT-03, é parecido, só que em Veterinários — dá pra cadastrar o mesmo veterinário duas vezes. Com isso, passo a palavra pro Ian, que vai mostrar como a gente testou isso de forma automatizada."

---

## Slide 4 — Testes Automatizados (IAN)

> "Valeu, Beto. Então, além dos testes manuais que o Beto mostrou, a gente também criou um teste automatizado novo em JUnit, focado especificamente no defeito de Pet Type aceitando caracteres alfanuméricos — esse teste manda um PetType com nome 'Cachorro123' e espera que o sistema devolva Bad Request. E não paramos só nesse teste novo: rodamos a suíte inteira do projeto com o comando mvn test, e o resultado foi 237 testes executados, 0 falhas, BUILD SUCCESS. A gente rodou isso em duas máquinas diferentes da equipe pra garantir que não era coincidência, e o resultado bateu igual nas duas."

---

## Slide 5 — Relatório de Métricas (IAN)

> "Fechando a parte de números: no total, 237 testes automatizados rodando sem nenhuma falha. Encontramos 3 defeitos críticos — sendo 1 bloqueante, que é o do Owner, e 2 de integridade de dados, que são os de Pet Type/Specialty e Vet duplicado. E em relação à cobertura de código, medimos com o JaCoCo e chegamos a 85% de cobertura de instruções e 66% de cobertura de branches."

---

## Slide 6 — Quality Decision (IAN)

> "Com base nesses números, a nossa decisão de qualidade pra essa versão é Conditional, ou seja, condicional. Isso porque o sistema tem uma arquitetura de base sólida e uma boa cobertura de testes de integração, mas o bloqueio no cadastro de Owners e a falta de integridade de dados nos cadastros impedem a gente de aprovar essa versão direto pra produção. Agora passo a palavra pro Samuel, que vai mostrar o que a gente encontrou olhando o código e o que já foi corrigido."

---

## Slide 7 — Relatório de Inspeção (SAMUEL)

> "Valeu, Ian. Na etapa de inspeção de código, o ponto mais direto que a gente identificou está numa classe chamada NamedEntity, que é uma superclasse herdada por PetType e Specialty. No código antes da correção, o atributo name dessa classe tinha só duas anotações: @Column(name = "name") e @NotEmpty. Isso garantia só que o campo não fosse enviado vazio, mas não impedia que alguém cadastrasse números no nome, nem impedia nomes repetidos. Na versão depois, a gente adicionou unique = true direto na anotação @Column, pra garantir a unicidade no banco de dados, e incluiu também um @Pattern com uma expressão regular que aceita só letras e espaços, bloqueando qualquer caractere numérico ou especial. Uma coisa importante: o Vet não estende NamedEntity, ele estende Person — então essa correção não cobre a duplicidade de veterinários, que é um caso à parte."

---

## Slide 8 — Bug Tracking + Defect Triage (SAMUEL)

> "A partir desses testes, a gente registrou 3 cartões no nosso board do Jira, seguindo o fluxo de triagem: Novo, Em Análise, Em Correção, Em Verificação e Fechado ou Adiado. O BUG-CP3-01, que é a falha bloqueante no cadastro de Owner, recebeu prioridade Crítica/Máxima e já está em correção. Já o BUG-CP3-02, de Pet Type aceitando número e duplicidade, e o BUG-CP3-03, de veterinário duplicado, ficaram com prioridade Média e seguem em análise."

---

## Slide 9 — Refatoração (SAMUEL)

> "O ganho dessa refatoração é que uma única alteração na superclasse NamedEntity resolve o CT-02, de Pet Type e Specialty, já que as duas estendem essa classe. Preciso ser transparente num ponto: o CT-03, de veterinário duplicado, não é resolvido por esse fix. O Vet estende uma classe diferente, chamada Person, e o nome dele vem de firstName e lastName — campos que não têm nenhuma restrição de unicidade hoje. O próximo passo pra esse caso é levar essa mesma validação pra Person. Já o CT-01, do cadastro de Owner, é outro caso à parte: a causa raiz ainda não foi isolada, então o próximo passo da equipe é reproduzir o cadastro acompanhando os logs do backend em tempo real, pra entender exatamente onde a requisição está falhando."

---

## Slide 10 — Evidências: Build e Fix Reais (SAMUEL)

> "Pra não ficar só na palavra, aqui estão as evidências reais, direto do terminal. Do lado esquerdo, o comando mvn test rodando a suíte inteira com 237 testes e zero falhas, fechando com BUILD SUCCESS — isso rodou em duas máquinas diferentes da equipe, com o mesmo resultado. Do lado direito, o git diff mostrando o fix de verdade aplicado no arquivo NamedEntity.java, com o @Pattern e o unique = true que expliquei agora pouco. Com isso, passo a palavra pro Armando."

---

## Slide 11 — Evidências: Cadastros Duplicados (ARMANDO)

> "Valeu, Samuel. Aqui temos os prints de tela confirmando os defeitos que o Beto apresentou lá no início. Na tela de Specialties, o nome 'cirurgião' aparece cadastrado duas vezes. E na tela de Veterinarians, o 'Ian Furtado' também está duplicado, com a mesma especialidade — isso confirma exatamente o CT-03."

---

## Slide 12 — Evidências: Pet Types e Owner (ARMANDO)

> "Na tela de Pet Types, dá pra ver o 'snake' duplicado e também o 'snake 123', com número no nome — isso confirma o CT-02. E aqui a gente é transparente: ainda não temos o print do bug de Owner, porque a causa raiz dele ainda está sendo investigada pelo Ian. Assim que isolarmos o problema, a gente anexa a evidência."

---

## Slide 13 — Post no LinkedIn (ARMANDO)

> "A gente também publicou um post no LinkedIn contando sobre esse checkpoint — o link e o print do post publicado estão aqui na tela, pra quem quiser conferir o conteúdo completo."

---

## Slide 14 — Cronograma (ARMANDO)

> "Pra fechar, esse é o nosso cronograma até a entrega final. Isolar a causa raiz do bug de Owner está em desenvolvimento, com o Ian. O fix em NamedEntity e a execução da suíte completa com o relatório do JaCoCo já estão concluídos. Ainda ficam pendentes a correção definitiva do bug de Owner, com o Samuel, e a consolidação do relatório final e da apresentação, comigo."

---

## Slide 15 — Encerramento (ARMANDO)

> "Resumindo: aplicamos um fix real que resolveu dois dos três defeitos encontrados, validamos a suíte inteira com 237 testes passando, e medimos a cobertura de código. Ainda falta resolver o bug de cadastro de Owner antes da entrega final, e isso já está sendo trabalhado. Muito obrigado pela atenção — ficamos à disposição para perguntas."
