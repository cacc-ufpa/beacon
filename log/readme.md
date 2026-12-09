Registros de Turmas
===================

As matérias neste diretório estão agrupados em semestres (`1-sem/`, `2-sem/`, `3-sem`, ...), conforme o [Projeto Pedagógico de 2024](https://computacao.ufpa.br/images/pdf/2024_PPC_CC.pdf).

Dentro de cada semestre do projeto pedagógico, estão os subdiretórios das matérias daquele semestre, discriminadas por docente. Nomes de matérias e docentes estão abreviados. Veja a [tabela de abreviação](abbreviations.md).

Ao adicionar ou alterar recursos dentro de alguma turma, o tipo de conteúdo provavelmente vai ser de:

 - **Orientação**: aulas, materiais, atividades ou avaliações de interesse geral, para contribuir de volta ao repositório original.
 - **Implementação**: de interesse particular do próprio aluno, com base em algo que já está registrado.

Seja qual for o caso, ao mexer no conteúdo de alguma turma, crie uma branch separada para cada tipo. Caso queira adicionar os dois tipos de conteúdo, crie ambas as branchs (a de orientação primeiro, a de implementação depois).

| Formato da branch | Tipo |
|-|-|
| `log/class-teacher-lead` | Orientação (interesse geral) |
| `log/class-teacher-impl` | Implementação (interesse pessoal) |

`class`: nome abreviado da matéria.

`teacher`: nome abreviado do professor.

```sh
# Atualize o histórico remoto.
git fetch upstream

# Crie uma branch para o conteúdo de orientação.
git switch -c log/class-teacher-lead upstream/main

# Troque `x-sem` pelo semestre da matéria previsto no projeto pedagógico.
mkdir log/x-sem/class-teacher
cd log/x-sem/class-teacher

# Adicione conteúdo de orientação e empurre a branch para o fork.
touch readme.md
touch exam-yyyy-mm-dd.typ
mkdir task-foo
touch task-foo/readme.md
git add readme.md exam-2026.typ
git commit -m "log/class-teacher: adiciona resumo, 1ª prova (yyyy-mm-dd) e tarefa foo"
git push -u origin log/class-teacher-lead

# Crie a branch de implementação.
git switch -c class-teacher-impl class-teacher-lead

# Adicione conteúdo de implementação e empurre a branch para o fork.
touch solved-exam-yyyy-mm-dd.typ
git add solved-exam-yyyy-mm-dd.typ
git commit -m "log/class-teacher: resolve a prova do dia yyyy-mm-dd"
touch task-foo/report.typ
git add task-foo/report.typ
git commit -m "log/class-teacher: adiciona relatório da tarefa foo"
git push -u origin class-teacher-impl

# Mescle a solução na branch main do fork.
git switch main
git merge class-teacher-impl

# No Github, abra uma pull request da branch de orientação.
# Seja feliz :D
```

