# Roteiro de Apresentação — 3º Checkpoint A3 (Spring PetClinic)

**Slide 1 — Capa** (Beto)
> Apresentar o tema: fechamos mais uma etapa testando e corrigindo bugs no Spring PetClinic. Esse é o terceiro checkpoint da A3.

**Slide 2 — Agenda** (Beto)
> Mostrar rapidamente o roteiro e quem fala cada parte.

**Slide 3 — Casos de Teste** (Beto)
> Os 3 defeitos que achamos nos testes exploratórios: Owner não salva, Pet Type/Specialty aceitando número e duplicado, Vet duplicado. Passar a palavra pro Ian.

**Slide 4 — Testes Automatizados** (Ian)
> Além da suíte nativa, criamos um teste novo (JUnit) focado no defeito de alfanumérico. A suíte inteira roda com 237 testes, 0 falhas, confirmado em duas máquinas da equipe.

**Slide 5 — Relatório de Métricas** (Ian)
> Fechar a parte de números: 237 testes, 3 defeitos confirmados, 85% de cobertura de instruções no JaCoCo.

**Slide 6 — Quality Decision** (Ian)
> A decisão é Conditional — base sólida, mas o bug do Owner impede aprovar pra produção. Passar a palavra pro Samuel.

**Slide 7 — Relatório de Inspeção** (Samuel)
> Na etapa de inspeção de código, o ponto mais direto que identificamos está na superclasse NamedEntity, que é herdada por PetType, Specialty e Vet. No código antes, o atributo name tinha apenas @Column(name = "name") e @NotEmpty — isso garantia apenas que o campo não fosse enviado vazio, mas permitia cadastrar números e registros repetidos. Na versão depois, adicionamos unique = true na anotação @Column para garantir a unicidade no banco de dados e incluímos o @Pattern com uma expressão regular que aceita apenas letras e espaços, bloqueando caracteres alfanuméricos.

**Slide 8 — Bug Tracking + Defect Triage** (Samuel)
> A partir dos testes, registramos 3 cartões no board do Jira seguindo o fluxo de triagem: Novo, Em Análise, Em Correção, Em Verificação e Fechado ou Adiado. O BUG-CP3-01, que é a falha bloqueante no cadastro de Owner, foi classificado com prioridade Crítica/Máxima e já está em correção. Já o BUG-CP3-02, de Pet Type aceitando números e duplicidade, e o BUG-CP3-03, de cadastro duplicado de veterinários, ficaram com prioridade Média e seguem em análise.

**Slide 9 — Refatoração** (Samuel)
> O ganho arquitetural dessa refatoração é que uma única alteração na superclasse NamedEntity resolve dois defeitos ao mesmo tempo: tanto o CT-02, de PetType e Specialty, quanto o CT-03, de veterinários duplicados, já que todas essas entidades estendem essa classe. Quanto ao CT-01, no cadastro de Owner, a causa raiz ainda não foi isolada, então o próximo passo é reproduzir a requisição acompanhando os logs do backend.

**Slide 10 — Evidências — Build e Fix Reais** (Samuel)
> Aqui temos as evidências reais da execução em terminal. À esquerda, o comando mvn test rodando toda a suíte com 237 testes e zero falhas, resultando em BUILD SUCCESS — resultado validado em duas máquinas da equipe. À direita, o git diff mostrando o fix aplicado de fato no arquivo NamedEntity.java com o @Pattern e o unique = true. Com isso, passo a palavra para o Armando.

**Slide 11 — Evidências — Cadastros Duplicados** (Armando)
> Os prints confirmando as duplicidades em Specialties e Veterinarians.

**Slide 12 — Evidências — Pet Types e Owner** (Armando)
> O print de Pet Types confirmando CT-02, e o aviso de que o print do bug de Owner (CT-01) ainda está pendente.

**Slide 13 — Post do Checkpoint** (Armando)
> O post publicado no LinkedIn sobre esse checkpoint.

**Slide 14 — Cronograma** (Armando)
> As próximas atividades até a Entrega Final, com responsável e status de cada uma.

**Slide 15 — Encerramento** (Armando)
> Fechar com o resumo: fix aplicado, suíte validada, falta resolver o bug de Owner. Abrir para perguntas.
