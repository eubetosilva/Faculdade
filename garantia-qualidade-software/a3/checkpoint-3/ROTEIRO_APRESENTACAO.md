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
> Fechar a parte de números: 237 testes, 3 defeitos críticos, 85% de cobertura de instruções no JaCoCo.

**Slide 6 — Quality Decision** (Ian)
> A decisão é Conditional — base sólida, mas o bug do Owner impede aprovar pra produção. Passar a palavra pro Samuel.

**Slide 7 — Relatório de Inspeção** (Samuel)
> O problema mais simples que encontrei na inspeção de código: NamedEntity sem validação nem unicidade. Mostrar o antes e depois do código.

**Slide 8 — Bug Tracking + Defect Triage** (Samuel)
> Os 3 bugs registrados no Jira, com a prioridade de cada um — Owner é crítica, os outros dois são média.

**Slide 9 — Refatoração** (Samuel)
> Um único fix na superclasse NamedEntity resolve dois bugs ao mesmo tempo. O bug do Owner ainda está em investigação.

**Slide 10 — Evidências — Build e Fix Reais** (Samuel)
> Print real do terminal rodando os 237 testes e o diff real do código que apliquei. Passar a palavra pro Armando.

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
