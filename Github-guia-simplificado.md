Este é um guia de bolso/consulta 
Para aprender como funciona o Git qualquer um desses tutorias são muito bons:

[LCAD-UFES/GIT-Wiki](https://github.com/LCAD-UFES/GIT-Wiki)  
[Documentacao praticamente oficial](https://git-scm.com/book/en/v2/Git-Branching-Branching-Workflows)  
[Atlassian](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)  
[Video Git #1 - Introdução](https://www.youtube.com/watch?v=C18qzn7j4SM&ab_channel=RodrigoBranas)  

### Desfazendo commits

- Voltar para commit antigo de apenas uma pasta / diretorio
```
git checkout <commit ID> -- path/to/the/folder/
```
Isso vai já jogar as alterações no stage (como se já tivesse dado git add) Para manter as alterações e subir faça o commit.
Caso só queira testar e voltar ao mais atual para reverter faça:
```
git reset HEAD path/to/the/folder/
```
- Resetando commits
O comando git reset, como o próprio nome diz, reseta o repositório para o estado do último commit, ou outro commit. Ou seja, com ele podemos desfazer commits.

Vamos desfazer o último commit de um repositório para exemplificar. Há dois modos de usar o get reset aqui. 
Use:
```
git reset HEAD~1
```
Veja que o commit foi desfeito mas as alterações nos arquivos ainda ficaram. Neste caso você pode fazer um novo commit com o conteúdo do commit desfeito.

https://brorlandi.github.io/git-desfazendo-commits

