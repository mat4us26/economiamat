# Site da disciplina de Economia Matemática

Site estático (MkDocs Material) publicado no GitHub Pages. Não é preciso instalar nada no computador: tudo se faz pelo GitHub, e o site atualiza-se sozinho em 1 a 2 minutos.

## Publicar os materiais de uma aula (o que farás mais vezes)

Cada aula tem a sua pasta: `docs/aulas/aula-01`, `aula-02`, ... `aula-12`. Basta **carregar os PDFs para a pasta da aula, com estes nomes exatos**:

| Ficheiro | O que aparece no site |
|---|---|
| `apontamento.pdf` | cartão *Apontamento da aula* |
| `ficha.pdf` | cartão *Ficha de exercícios* |
| `slides.pdf` | cartão *Apresentação da aula* (Beamer, versão sem pausas) |
| `resolucoes.pdf` | cartão *Resolução da ficha* (só quando quiseres libertá-la) |

Passos: abre a pasta da aula no GitHub → **Add file → Upload files** → arrasta os PDFs (já com o nome certo) → **Commit changes**. Os cartões e a tabela da página *Aulas* aparecem sozinhos. Para retirar um documento, apaga o ficheiro.

Só estes quatro nomes são publicados. Qualquer outro ficheiro que lá puseres (por exemplo, a versão do professor) **não aparece** no site, mas continua visível a quem conhecer o endereço direto, porque o repositório é público.

Pelo navegador cabem ficheiros até cerca de 25 MB.

## Atualizar o estado de uma aula

Abre `docs/aulas/aula-NN/index.md`, clica no lápis e muda, no início, a linha `estado:` (por exemplo, de `"Prevista"` para `"Lecionada"` ou `"Materiais disponíveis"`). Podes também preencher `data: "7 de dezembro de 2026"`. Faz **Commit changes**.

## Mudar o texto de uma página

Abre o ficheiro `.md`, clica no lápis, edita e faz *Commit changes*.

## Ativar o GitHub Pages (uma vez)

*Settings → Pages → Build and deployment → Source: GitHub Actions.*

## Prova de treino

A página *Prova de treino* (`docs/treino/index.md`) é um exercício interativo, corrigido no navegador do aluno, com perguntas das Aulas 1 a 5 e números novos a cada versão. As perguntas estão em `docs/javascripts/treino.js`: cada pergunta é uma pequena função, agrupada por aula na lista `GER`. Nada é guardado nem enviado.

## Jogo EcoMat+

O jogo está em `docs/jogo/` (é uma página única, `index.html`, que funciona sozinha, mais o manifesto, os ícones e o `sw.js` para uso sem internet) e é apresentado na página `docs/jogo-ecomat.md`. Para atualizar o jogo, substitui `docs/jogo/index.html` pela versão nova. O progresso dos alunos fica guardado no próprio dispositivo. Se alterares o jogo e quiseres que os telemóveis recebam logo a versão nova, muda o número da versão no `sw.js` (`ecomat-v1` para `ecomat-v2`).

## O que NÃO deve ir para este repositório

O site e o repositório são **públicos**. Não coloques versões do professor, resoluções de provas futuras, listas de alunos, notas, nem livros e artigos protegidos por direitos de autor.

## Ver o site no computador (opcional)

```
pip install -r requirements.txt
mkdocs serve
```
