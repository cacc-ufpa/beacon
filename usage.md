Uso
===

Esse repositório tem vários casos de uso. Leia sobre o panorama geral aqui, e depois veja mais a fundo cada caso.

| Diretório | Escopo |
|-|-|
| [`log/`](log/readme.md) | Turmas (aulas, materiais, atividades, avaliações) |
| [`prob/`](prob/readme.md) | Banco de problemas (enunciados) |
| [`code/`](code/readme.md) | Banco de códigos |
| [`awesome/`](awesome/readme.md) | Seleção de repositórios de discentes do curso |
| [`doc/`](doc/readme.md) | Orientações sobre o curso |

Contexto
--------

Os comandos daqui assumem que você está em um ambiente Linux. Se você estiver usando Windows, leia sobre o [WSL](https://learn.microsoft.com/pt-br/windows/wsl/install) e ative-o no seu sistema.

Adicionalmente, se você caiu de paraquedas aqui, dê uma lida sobre [Markdown](https://www.markdownguide.org/getting-started/), [LaTeX](https://www.latex-project.org/about/), [Typst](https://typst.app/) e [Git](https://git-scm.com/). Isso tudo é software aberto, então você vai encontrar bastante informação e tutoriais pela internet.

Visualização
------------

Boa parte desse repositório consiste em arquivos Markdown, e pode ser visualizada diretamente no Github. Mas ainda existe conteúdo que precisa ser dinamicamente gerado, como os PDFs de documentos Typst.

Você pode visualizar o conteúdo no site do [Github Pages do CACC](https://cacc-ufpa.github.io/beacon/). O repositório contém um [script](.github/workflows/pages.yml) de geração de site estático que atualiza o Github Pages sempre que alterações forem adicionadas. E ele compila os documentos Typst para PDF automaticamente.

Você também pode clonar esse repositório para o seu ambiente local para visualizar os arquivos Markdown e Typst com seus programas de preferência.

```sh
git clone "https://github.com/cacc-ufpa/beacon.git" ufpa-comput
```

Se você usa o Obsidian, dá para visualizar os documentos Typst pelo plugin [Typstian](https://community.obsidian.md/plugins/typstian).

O [gerador de site](https://github.com/cacc-ufpa/webgen-nanoc) também funciona localmente, então você pode usá-lo para navegar pelo repositório na sua máquina.

Note que, se você pretende modificar ou adicionar coisas, é recomendado que crie um fork desse repositório e clone ele para a sua máquina ao invés de clonar o repositório original.

Edição
------

Ao clonar o seu fork para o ambiente local, você passa a poder adicionar e modificar conteúdo como quiser, com seu editor de texto de preferêcia.
Se você usa Visual Studio Code, pode usar o plugin [Tinymist Typst](https://marketplace.visualstudio.com/items?itemName=myriad-dreamin.tinymist) para compilar os documentos Typst para PDF junto com o [vscode-pdf](https://marketplace.visualstudio.com/items?itemName=tomoki1207.pdf) para visualizar o PDF gerado. O IntelliJ IDEA também tem plugins para renderizar Typst.

Antes de começar a editar, você vai precisar de um pouco de conhecimento de Git [Git](https://git-scm.com/) para manter as coisas organizadas. Leia um sobre, caso ainda não conheça, e configure na sua máquina.

Note que você pode usar o Git de algumas formas diferentes:

 - Pelo terminal (o comando `git`).
 - Por alguma interface gráfica própria ([Gitnuro](https://github.com/JetpackDuba/Gitnuro/), [Git Butler](https://gitbutler.com/), [Gittyup](https://murmele.github.io/Gittyup/), [Sourcegit](https://github.com/sourcegit-org/sourcegit)...).
 - Por alguma IDE que suporte Git, como [Visual Studio Code](https://code.visualstudio.com/docs/sourcecontrol/overview) e [IntelliJ IDEA](https://www.jetbrains.com/help/idea/working-with-git-tutorial.html#create-test-prj).

Depois, crie uma conta no Github, caso ainda não tenha, e crie o seu fork do repositório. Traga-o para o ambiente local e deixe dois repositórios remotos configurados:

 - `origin`: referência para o fork, já vem por padrão após a clonagem para o ambiente local.
 - `upstream`: referência para o original, de onde o fork veio, mantido pelo CACC.

```sh
git clone "https://github.com/nick/ufpa" ufpa; cd ufpa;
git remote add upstream "https://github.com/cacc-ufpa/beacon"
```

Por padrão, o fork vem com uma cópia da branch principal do repositório do CACC, a `main`. Ela existe no fork e no original, mas com usos diferentes:

 - A `main` do CACC serve para registrar informações de utilidade geral.
 - A `main` do fork tem o que a`main` do CACC tem, mais o material pessoal.

Você frequentemente vai querer trazer alterações de `upstream/main` para a sua `origin/main`, enquanto também mescla alterações de suas próprias branches em `origin/main`.

No geral, essas mesclas não vão causar conflitos, a não ser que você coloque alterações em um arquivo de `origin/main` que veio de `upstream/main`, e esse arquivo também seja alterado lá em `upstream/main` por outra pessoa. Ao puxar as atualizações de `upstream` para `origin`, você vai precisar escolher quais alterações quer manter: as suas, ou as de lá.

Para inspecionar o estado "limpo" do repositório, você pode trocar para `upstream/main`.

```sh
git switch upstream/main
```

