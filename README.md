# Comandos úteis do git

| comando                 | descrição                                                        |
|-------------------------|------------------------------------------------------------------|
| `git log`               | Exibe o histórico de commits da branch atual                     |
| `git status`            | Mostra o status dos arquivos (modificados, staged, untracked)   |
| `git add <arquivo>`     | Adiciona arquivos ao staging para o próximo commit               |
| `git commit -m "msg"`   | Cria um commit com a mensagem fornecida                          |
| `git checkout <branch>` | Muda para a branch especificada                                  |
| `git checkout -b <branch>` | Cria e muda para uma nova branch                              |
| `git branch`            | Lista as branches locais                                          |
| `git branch -d <branch>`| Deleta uma branch local (se mesclada)                            |
| `git fetch`             | Baixa atualizações do repositório remoto, sem alterar seu código |
| `git pull`              | Baixa e mescla atualizações do remoto na branch atual            |
| `git push`              | Envia commits locais para o repositório remoto                   |
| `git reset --soft <commit>` | Move o HEAD para um commit, mantendo arquivos staged          |
| `git reset --hard <commit>` | Move o HEAD para um commit, descartando alterações locais     |
| `git merge <branch>`    | Mescla a branch especificada na branch atual                      |
| `git stash`             | Salva temporariamente mudanças não commitadas                    |
| `git stash pop`         | Aplica as mudanças salvas no stash e remove do stash             |

