# Roteiro de gravação — C2 Banco de Dados FAESA

Objetivo: mostrar o Sistema de Manutenção de Equipamentos e todos os menus em
funcionamento, conforme o edital. Não é necessário explicar código-fonte.
Use o schema isolado da VM. Não mostre arquivos .env, credenciais, chaves ou tokens.

## Preparação

1. Confira que o contêiner Oracle de testes está healthy.
2. Na pasta do projeto, ative `.venv` e execute `cd src && python3 principal.py`.
3. Amplie o terminal e deixe a fonte legível. A aplicação permanece no console.
4. Anote os IDs que o programa gerar; não suponha que começam em 1.
5. Os exemplos abaixo são dados fictícios; use CNPJ e número de série ainda livres.

## Ordem de demonstração

| Passo | Ação na tela | O que explicar |
|---|---|---|
| 1 | Mostrar o splash | Objetivo do sistema, integrantes, professor, disciplina, semestre e contagens reais |
| 2 | Exibir menu principal e digitar uma opção inválida | O programa informa o erro e permite continuar |
| 3 | Inserir um fornecedor | CNPJ com 14 dígitos, nome, telefone e e-mail; ID gerado pelo Oracle |
| 4 | Responder S e inserir um equipamento | Selecionar o fornecedor pelo ID e informar nome, modelo, série e aquisição |
| 5 | Responder S e inserir uma manutenção | Selecionar o equipamento, data, tipo, status, descrição e custo 280,50 |
| 6 | Responder S e inserir outra manutenção de 150,00 para o mesmo equipamento | Demonstrar repetição; responder N para voltar ao principal |
| 7 | Abrir Relatórios → Custo Total por Equipamento | Mostrar duas manutenções e total 430,50; Enter retorna ao submenu |
| 8 | Abrir Manutenções com Equipamento e Fornecedor | Mostrar o relacionamento correto entre as três tabelas; 0 volta ao principal |
| 9 | Atualizar fornecedor, equipamento e manutenção, repetindo com S | Selecionar pelos IDs listados; manter campos vazios quando permitido; mudar manutenção para Concluida e custo 300,00; mostrar registros atualizados |
| 10 | Abrir os dois relatórios novamente | O total esperado do equipamento passa a 450,00; JOIN reflete os novos dados |
| 11 | Pedir remoção de uma manutenção e responder N | Exclusão cancelada e retorno ao principal; registro preservado |
| 12 | Pedir remoção do equipamento com manutenções | Confirmar a seleção, mas responder N à exclusão dos filhos; mostrar bloqueio da remoção |
| 13 | Remover as duas manutenções com confirmação, repetindo S | Mostrar listagem, seleção, confirmação e desaparecimento dos registros |
| 14 | Repetir para remover equipamento e fornecedor | Excluir na ordem filhos → pais, somente os registros desta demonstração |
| 15 | Escolher Sair | Mostrar contagens atualizadas e encerramento normal |

Sugestão de apresentação: “O sistema controla fornecedores, equipamentos e suas
manutenções. O Oracle mantém os relacionamentos e gera os identificadores. Vamos
mostrar cadastros, alterações, exclusões e os relatórios de custo e de manutenção.”

Se quiser mostrar exclusão conjunta, use registros fictícios adicionais e confirme
explicitamente os filhos. Não faça isso sobre registros de outras pessoas.

## Após gravar

- Confira se todos os menus aparecem funcionando, o áudio está legível e nenhum
  segredo apareceu na gravação.
- Publique o vídeo no YouTube com acesso permitido ao professor e obtenha o link real.
- Inclua esse link no README; não invente URL nem declare publicação antes de fazê-la.
- A proprietária deve confirmar o colaborador `howardroatti` no repositório privado.
- Entrega no AVA até 30/10/2026: link do GitHub, conforme o edital. Não publicar
  o repositório ou reescrever seu histórico sem a autorização correspondente.
