# Matriz CRUD
|                                   | Aluno | Professor | Turma | Prova | Instituição |
| --------------------------------- | ----- | --------- | ----- | ----- | ----------- |
| Cadastro de Alunos                | C     |           |       |       |             |
| Listar alunos                     | R     |           |       |       |             |
| Alterar propriedades do aluno     | U     |           |       |       |             |
| Excluir aluno                     | D     |           |       |       |             |
| Cadastro de Professores           |       | C         |       |       |             |
| Listar professores                |       | R         |       |       |             |
| Alterar propriedades do professor |       | U         |       |       |             |
| Excluir professores               |       | D         |       |       |             |
| Criar prova                       |       |           |       | C     |             |
| Editar Prova                      |       |           |       | U     |             |
| Ver a prova                       |       |           |       | R     |             |
| Excluir prova                     |       |           |       | D     |             |
| Criar turma                       |       |           | C     |       |             |
| Editar turma                      |       |           | U     |       |             |
| Excluir turma                     |       |           | D     |       |             |
| Ver turma                         |       |           | R     |       |             |
| Criar Instituição                 |       |           |       |       | C           |
| Editar instituição                |       |           |       |       | U           |
| Excluir instituição               |       |           |       |       | D           |
| Ver Instituição                   |       |           |       |       | R           |

# Matriz perfil x Funcionalidade

|                                   | Aluno | Professor | Instituição |
| :-------------------------------- | :---: | :-------: | :---------: |
| Cadastro de Alunos                |       |           |      x      |
| Listar alunos                     |       |           |      x      |
| Alterar propriedades do aluno     |       |           |      x      |
| Excluir aluno                     |       |           |      x      |
| Cadastro de Professores           |       |           |      x      |
| Listar professores                |       |           |      x      |
| Alterar propriedades do professor |       |           |      x      |
| Criar prova                       |       |     x     |             |
| Editar Prova                      |   x   |     x     |             |
| Ver a prova                       |   x   |     x     |             |
| Excluir prova                     |       |     x     |             |
| Criar turma                       |       |           |      x      |
| Editar turma                      |       |           |      x      |
| Excluir turma                     |       |           |      x      |
| Ver turma                         |   x   |     x     |      x      |
| Criar Instituição                 |       |           |      x      |
| Editar instituição                |       |           |      x      |
| Excluir instituição               |       |           |      x      |
| Ver Instituição                   |       |           |      x      |

# Prioridade dos Requisitos
No software GEPETO, a manutenção da prova é a principal funcionalidade agregar valor. Porém, são necessárias a criação, alteração exclusão dos usuários: Professores e Alunos, e assim a relação entre eles (manutenção de turmas). Por último, a instituição não tem prioridade, pois pode ser feita por nós, direto na base de dados.

1. Criar Prova
2. Editar Prova (professor alterar/aluno fazer)
3. Ver Prova (resultados)
4. Excluir Prova
5. Cadastrar Professor
6. Cadastrar Alunos
7. Criar Turma
8. Editar Turma