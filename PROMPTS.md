Vanessa Lonardelli

Prompt 001 — Análise do edital e roteiro de execução
Fonte: Claude (Anthropic)
Pedido (resumo): Análise do edital da C2 de Banco de Dados e do tema escolhido (Sistema de Manutenção de Equipamentos), com sequenciamento das etapas do projeto em formato incremental e validação do entendimento a cada etapa.
Resposta recebida: Roteiro de execução em etapas (organização do repositório, estudo do projeto de exemplo, modelagem, script SQL, camadas model/controller/reports/utils e entregáveis) e levantamento dos requisitos de avaliação mais o  prazo de entrega.
O que foi feito com a resposta: Adotei o roteiro como ordem de trabalho e defini o Oracle como banco do projeto, por já estar instalado na VM da disciplina e ser o utilizado no exemplo do professor.
Responsável: Vanessa Lonardelli

Prompt 002 — Estudo do projeto de exemplo do professor
Fonte: Claude (Anthropic)
Pedido (resumo): Explicação da estrutura do repositório de exemplo.
Resposta recebida: Descrição das camadas do projeto (model, controller, conexion, sql, reports, utils e principal) e leitura guiada do diagrama, incluindo a regra de que a chave estrangeira fica na tabela do lado "N" do relacionamento.
O que foi feito com a resposta: Clonei o exemplo na VM apenas para consulta e usei a organização e a notação do diagrama como referência de padrão para o modelo do sistema.
Responsável: Vanessa Lonardelli

Prompt 003 — Divisão de responsabilidades do grupo
Fonte: Claude (Anthropic)
Pedido (resumo): Sugestão de divisão das entregas do edital entre os três integrantes, de forma equilibrada e com participação de todos.
Resposta recebida: Critérios de divisão (código repartido por tabela, entregas menores distribuídas e vídeo acompanhado de tarefa de código, com riscos e medidas de mitigação.
O que foi feito com a resposta: Defini a divisão preliminar do grupo: diagrama relacional e script SQL comigo, vídeo com o Lucas e README com o Henrique; código-fonte e PROMPTS.md compartilhados entre todos.
Responsável: Vanessa Lonardelli

Prompt 004 — Modelagem das entidades e definição dos campos
Fonte: Claude (Anthropic)
Pedido (resumo): Proposta de modelo relacional para o tema (entidades, atributos, tipos, chaves e cardinalidades), discutida tabela por tabela.
Resposta recebida: Proposta inicial com três entidades (FORNECEDORES, EQUIPAMENTOS e MANUTENCOES), com tipos de dados, restrições NOT NULL e UNIQUE e o relacionamento inicial com o fornecedor ligado às manutenções.
O que foi feito com a resposta: Avaliei e ajustei cada tabela: adotei chave primária substituta (ID) em vez do CNPJ, mantendo o CNPJ como único; incluí MODELO em EQUIPAMENTOS e STATUS em MANUTENCOES (Agendada, Em andamento ou Concluída); e defini a cadeia Fornecedor → Equipamento → Manutenção, com o fornecedor como origem do equipamento, divergindo da proposta inicial. Retirei o campo LOCALIZACAO para reduzir a complexidade dos menus.
Responsável: Vanessa Lonardelli

Prompt 005 — Diagrama relacional em Mermaid e versionamento
Fonte: Claude (Anthropic)
Pedido (resumo): Revisão do diagrama desenvolvido, diagnóstico de erro de sintaxe no preview, e procedimento de versionamento.
Resposta recebida: Explicação da sintaxe erDiagram, correção do erro de sintaxe (espaço entre o tipo e o tamanho em varchar (14)), revisão do diagrama com sugestões de padronização (caixa dos nomes, tamanhos de varchar, UK em número de série) e fluxo de commit.
O que foi feito com a resposta: Mantive o diagrama que escrevi, aplicando as correções de sintaxe e de padronização, e exportei a imagem PNG pelo Mermaid Preview.
Responsável: Vanessa Lonardelli

Prompt 006 — Script SQL de criação das tabelas
Fonte: Claude (Anthropic)
Pedido (resumo): Ajuda na criação do script  (sequences, tabelas e restrições PK, FK e UNIQUE) e de registros de teste a partir do diagrama, com instruções de execução.
Resposta recebida: Script para Oracle com três sequences, três tabelas com restrições nomeadas, registros de exemplo.
O que foi feito com a resposta: Com as sugestões, criei o script, versionei no repositório e executei no Oracle, conferindo as tabelas e os registros criados.
Responsável: Vanessa Lonardelli

Prompt 007 — Recuperação do ambiente e envio ao GitHub
Fonte: Claude (Anthropic)
Pedido (resumo): Diagnóstico do travamento da VM e da falha no git push, com o commit local funcionando normalmente.
Resposta recebida: Procedimento de desligamento seguro da VM e reinício do contêiner Oracle; testes de conectividade, que indicaram bloqueio de ICMP pela rede da instituição; orientação para revisar o adaptador de rede do VirtualBox; e autenticação no GitHub por token.
O que foi feito com a resposta: Reiniciei a VM e o Oracle e mantive os commits locais íntegros. Primeiro reconectei o adaptador em modo Bridge; como a falha voltou a ocorrer, troquei o adaptador para NAT, o que restabeleceu a conexão. Concluí o push autenticando pelo VS Code.
Responsável: Vanessa Lonardelli

Prompt 008 — Diagnóstico para continuidade do projeto
Fonte: Claude (Anthropic)
Pedido (resumo): Análise do edital e do planejamento do grupo (modelo, diagrama e script SQL) em uma nova conversa, para levantar o estado atual do projeto, as pendências e os riscos, sem alterar nada.
Resposta recebida: Diagnóstico com as tarefas concluídas e pendentes, o prazo de entrega e três inconsistências entre o diagrama e o script.
O que foi feito com a resposta: Conferi as inconsistências apontadas e defini a ordem das etapas restantes: diagrama, banco, repositório e aplicação.
Responsável: Vanessa Lonardelli

Prompt 009 — Estrutura da aplicação e planejamento do código
Fonte: Claude (Anthropic)
Pedido (resumo): Validação da divisão do código-fonte definida pelo grupo e proposta de estrutura de pastas baseada no projeto de exemplo do professor.
Resposta recebida: Análise das dependências entre as partes (conexão, modelos, controladoras e programa principal), padronização dos nomes das classes e indicação de quais módulos do exemplo reaproveitar (conexion) e quais adaptar (utils, reports, principal.py).
O que foi feito com a resposta: Montei a estrutura src/ no repositório e organizei com o grupo o cronograma e a lista de tarefas de cada integrante.
Responsável: Vanessa Lonardelli

Prompt 010 — Classe Fornecedor
Fonte: Claude (Anthropic)
Pedido (resumo): Adaptação da classe de modelo do projeto de exemplo para a tabela FORNECEDORES, baseado no exemplo do professor.
Resposta recebida: Classe Fornecedor com atributos, getters, setters e o método to_string.
O que foi feito com a resposta: Revisei a correspondência dos atributos com o script SQL e criei src/model/fornecedores.py.
Responsável: Vanessa Lonardelli

Prompt 011 — Controladora de fornecedores
Fonte: Claude (Anthropic)
Pedido (resumo): Adaptação da controladora do exemplo para as operações de inserção, atualização e exclusão de fornecedores, baseado no exemplo do professor.
Resposta recebida: Sugestão de controladora com SQL por concatenação, listagem dos registros, seleção por ID, validação de CNPJ, confirmação de exclusão e verificação de FK em EQUIPAMENTOS, com opção de remover os registros filhos.
O que foi feito com a resposta: Revisei o código e criei src/controller/controller_fornecedor.py. Disponibilizei o método busca_fornecedor para uso na controladora de equipamentos. O teste no Oracle será realizado na integração.
Responsável: Vanessa Lonardelli

Prompt 012 — Splash screen e menus
Fonte: Claude (Anthropic)
Pedido (resumo): Adaptação da tela inicial e dos menus do exemplo para o Sistema de Manutenção de Equipamentos baseados no exemplo do professor.
Resposta recebida: Splash screen com a contagem de registros das três tabelas (select count(1) as total_{tabela} from {tabela}), os integrantes, o professor, a disciplina e o semestre, além dos menus principal, de relatórios e de entidades.
O que foi feito com a resposta: Revisei os arquivos, as informações, fiz ajustes e alinhei os nomes dos relatórios com o grupo.
Responsável: Vanessa Lonardelli
