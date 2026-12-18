# Curso TMW Git & GitHub 2026

Um curso para iniciantes aprenderem a trabalhar com versionamento de códigos e repositórios remotos com GitHub.

Além disso, vamos trabalhar com GitFlow ao final do curso e Visual Studio Code, apresentando padrões de trabalhos.

segue abaixo link do curso:

[teomewhy.org](http://teomewhy.org/schedule)

## Fluxo de trabalho Git Local:

1. git checkout -b <nova_branch>
2. cria ou atualiza arquivos
3. git status
4. git add .
5. git status
6. git commit -m "minha mensagem"
7. git checkout main
8. git merge nova_branch

## Fluxo de trabalho GitHub <> Local (projeto próprio ou da sua empresa):

1. git clone <endereço do projeto>
2. git checkout -b <nova_branch>
3. alterações de arquivos
4. git status
5. git add *arquivos*
6. git status
7. git commit -m "nova mensagem"
8. git push origin <nova_branch>
9. abrir Pull Request no GitHub para main
10. excluir <nova_branch> origin
11. git checkout main
12. git branch -D <nova_branch>

## Fluxo de trabalho <> Local (projetos open-source):

1. Fork do projeto para o seu próprio GitHub
2. git clone <endereço do projeto>
3. git checkout -b <nova_branch>
4. alterações de arquivos
5. git status
6. git add "arquivos"
7. git status
8. git commit -m "nova mensagem"
9. git push origin <nova_branch>
10. abri Pull Request no GitHub da branch fork para a main do projeto
11. ecxcluir <nova_branch> origin
12. git checkout main
13. git branch -D <nova_branch>

----





