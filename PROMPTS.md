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

---

## Lucas Aguiar — registros técnicos de IA

Fonte: Codex (OpenAI), executado na VM LabDatabase-FAESA. Os pedidos abaixo são transcrições dos textos técnicos desta conversa; respostas e aplicações são resumos identificados. O pedido enviado em arquivo de texto foi transcrito a partir desse arquivo. Os registros anteriores da Vanessa foram preservados.

### Prompt Lucas 001 — Análise inicial e acesso ao repositório

Data: 24/10/2026

Fonte: Codex (OpenAI)

Pedido (texto integral):

````text
Trabalhe diretamente na VM LabDatabase-FAESA, na pasta /home/labdatabase/Workspace/projeto-banco-dados-2026-2.\
\
Projeto C2 de Banco de Dados FAESA, entrega 30/10/2026, valor 8 pontos.\
Repositório privado: https\://github.com/vanessalonardelli/projeto-banco-dados-2026-2, branch principal.\
\
Primeiro examine a pasta. Se estiver vazia, tente clonar o repositório nela com autenticação autorizada. Se não conseguir, informe o erro e não crie projeto paralelo.\
\
Sistema de manutenção de equipamentos em Python e Oracle Database 21c XE, tabelas FORNECEDORES, EQUIPAMENTOS e MANUTENCOES. Diagrama e script SQL são responsabilidade da Vanessa: preserve-os e respeite os nomes e relacionamentos reais.\
\
Desenvolva somente a parte de Lucas: classe de modelo de manutenções, controladora com inserir/atualizar/excluir, relatório JOIN e testes. Siga o edital: orientação a objetos, getters/setters, to_string, SQL explícito sem ORM, validação de existência, chaves estrangeiras, menus repetitivos e tratamento de erros. Registre os prompts em PROMPTS.md.\
\
Trabalhe e teste diretamente na VM, sem executar SQL destrutivo sobre dados existentes. Não altere arquivos dos outros integrantes sem necessidade. Não faça commits nem push sem minha autorização.\
\
Analise o repositório e, estando acessível, comece a implementação. Relate resultados e dependências pendentes.



**Orientações adicionais sobre GitHub e desenvolvimento**

Quero que o desenvolvimento seja organizado, progressivo e compatível com um trabalho acadêmico realizado por estudantes de ADS.

- Desenvolva o projeto por etapas pequenas e funcionais, sem gerar todo o código em uma única alteração.
- Após concluir cada etapa, mostre os arquivos alterados, explique o que foi implementado e informe quais testes passaram.
- Sugira commits separados para contribuições reais, com mensagens simples e descritivas.
- Não crie commits artificiais, não altere datas e não simule atividade ou participação de integrantes.
- Não faça commits nem push sem minha autorização.
- Preserve o código dos outros integrantes e utilize os nomes e a estrutura já existentes no repositório.
- Registre corretamente o uso de IA no PROMPTS.md.
- Mantenha o código organizado, compreensível e adequado ao nível da disciplina, sem adicionar complexidade desnecessária.

Quero acompanhar cada etapa, compreender o código produzido e conseguir explicar seu funcionamento ao professor.
````

Resposta recebida (resumo): A pasta estava vazia e a autenticação HTTPS falhou. Não foi criado projeto paralelo.

O que foi feito com a resposta: Diagnóstico de autenticação e preservação da pasta, sem criar código alternativo.

Responsável: Lucas Aguiar

### Prompt Lucas 002 — Contrato técnico e início do módulo

Data: 25/10/2026

Fonte: Codex (OpenAI)

Pedido (texto integral):

````text
Vamos iniciar a implementação da minha parte da C2.

O contrato técnico do grupo está definido. O banco será Oracle 21c XE, a branch principal é `principal` e minha responsabilidade é o módulo de manutenções.

**Primeiro:** verifique o estado atual da pasta `/home/labdatabase/Workspace/projeto-banco-dados-2026-2` e teste o acesso ao repositório privado `vanessalonardelli/projeto-banco-dados-2026-2`.

Se ainda não houver autenticação GitHub, diagnostique o problema e indique a ação necessária para autorizá-la. Não crie um projeto paralelo.

**Quando conseguir acessar o repositório:**

1. Examine os arquivos existentes e siga seus nomes reais, sem sobrescrever trabalho dos colegas.
2. Confira o script Oracle e os campos da tabela MANUTENCOES.
3. Desenvolva `src/model/manutencoes.py`, com a classe `Manutencao`, getters, setters, `to_string()` e associação com `Equipamento`.
4. Execute testes do modelo e corrija os problemas encontrados.
5. Desenvolva `src/controller/controller_manutencao.py`, respeitando a interface de conexão que o Henrique estiver utilizando.
6. Implemente inserção, consulta, atualização e remoção de manutenções, com validações e tratamento de erros.
7. Desenvolva `src/sql/relatorio_manutencoes.sql`, utilizando JOIN.
8. Teste as operações no Oracle, utilizando um ambiente de testes e sem executar scripts destrutivos sobre dados existentes.
9. Documente corretamente o uso de IA em PROMPTS.md.

Trabalhe por etapas reais, mostrando os arquivos alterados, os testes executados e os resultados.

Não faça commit ou push sem minha autorização. Não altere os arquivos da Vanessa ou do Henrique desnecessariamente.

Pode executar a implementação e os testes dentro desse escopo sem pedir confirmação a cada comando de rotina. Solicite minha intervenção apenas para credenciais, permissões, decisões do grupo ou ações destrutivas.
````

Resposta recebida (resumo): O contrato foi examinado; o acesso GitHub ainda impedia iniciar a implementação.

O que foi feito com a resposta: Contrato utilizado como referência de tabelas, responsabilidades e nomes; dependência de acesso declarada.

Responsável: Lucas Aguiar

### Prompt Lucas 003 — Preparação da autenticação SSH

Data: 25/10/2026

Fonte: Codex (OpenAI)

Pedido (texto integral):

````text
Prepare o acesso SSH desta VM ao GitHub.

1. Crie uma chave Ed25519 exclusiva em `~/.ssh/github_faesa`, sem sobrescrever arquivos existentes.
2. Configure `~/.ssh/config` para utilizar essa chave com o host `github.com` e usuário `git`.
3. Configure as permissões dos arquivos SSH corretamente.
4. Mostre somente a chave pública `~/.ssh/github_faesa.pub`.

Nunca mostre a chave privada. Não faça alterações no projeto nem tente clonar antes que eu autorize a chave pública no GitHub.

Quando terminar, apresente a chave pública para que eu possa cadastrá-la.
````

Resposta recebida (resumo): Foi criada uma chave exclusiva e configurado SSH, apresentando somente a chave pública ao usuário.

O que foi feito com a resposta: Apenas configuração local da VM. Chave privada e credenciais não são incluídas neste registro.

Responsável: Lucas Aguiar

### Prompt Lucas 004 — Teste de acesso e clonagem

Data: 25/10/2026

Fonte: Codex (OpenAI)

Pedido (texto integral):

````text
A chave pública foi cadastrada na minha conta GitHub.
Teste a autenticação SSH com o GitHub e o acesso ao repositório privado `vanessalonardelli/projeto-banco-dados-2026-2`.
Se funcionar, clone o repositório na pasta vazia `/home/labdatabase/Workspace/projeto-banco-dados-2026-2`, preservando a branch `principal`.
Depois prossiga com a implementação da minha parte conforme o contrato técnico: modelo Manutencao, controladora CRUD, relatório JOIN e testes no Oracle.
Registre o uso de IA em PROMPTS.md. Não modifique arquivos dos colegas desnecessariamente nem faça commits ou push sem autorização.
Informe os testes realizados e eventuais dependências pendentes.
````

Resposta recebida (resumo): A autenticação funcionou. O remoto possuía main, e não principal; a divergência foi apresentada antes de implementar.

O que foi feito com a resposta: Clone do repositório real e confirmação posterior do usuário para utilizar main.

Responsável: Lucas Aguiar

### Prompt Lucas 005 — Branch de Lucas e implementação por etapas

Data: 25/10/2026

Fonte: Codex (OpenAI)

Pedido (texto integral):

````text
Utilize a branch `main` como base, desde que confirme que ela pertence ao repositório `vanessalonardelli/projeto-banco-dados-2026-2`.
Antes, confira `git remote -v`, `git branch -a` e `git status` para garantir que estamos no repositório correto e que não existem alterações pendentes de outros integrantes.
Crie uma branch própria chamada `lucas/manutencoes-c2`, baseada em `origin/main`, para desenvolver minha parte sem interferir nos arquivos dos colegas.
Atualize a referência do contrato técnico de `principal` para `main`, sem modificar a estrutura já existente.
Depois, prossiga com a implementação da minha parte: classe Manutencao, controladora CRUD, relatório JOIN e testes no Oracle, seguindo o edital e os arquivos existentes.
Não precisa interromper para decisões técnicas rotineiras. Desenvolva e teste o código diretamente na VM, registre os prompts de IA e preserve os arquivos dos colegas.
Não faça commits ou push sem minha autorização. Ao concluir, apresente os arquivos desenvolvidos, testes realizados e eventuais pendências.
````

Resposta recebida (resumo): A branch própria foi criada, com modelo, CRUD, relatório JOIN, submenu e testes. Passaram 45 testes, incluindo 12 no Oracle isolado, na versão então disponível.

O que foi feito com a resposta: Modelo, controladora, relatório e testes de Lucas; validações com date e Decimal; registro dos resultados e pendências de integração daquela data.

Responsável: Lucas Aguiar

### Prompt Lucas 006 — Auditoria antes dos commits

Data: 26/10/2026

Fonte: Codex (OpenAI)

Pedido (texto integral):

````text
A implementação foi concluída. Antes dos commits, faça uma auditoria final da minha parte.

1. Liste os 16 arquivos criados ou modificados, explicando a função de cada um.
2. Confira se o código está adequado ao nível da disciplina, sem complexidade desnecessária.
3. Verifique se todos os requisitos relacionados à minha parte foram cumpridos conforme o edital e o contrato técnico.
4. Confirme que nenhum arquivo original da Vanessa ou do Henrique foi sobrescrito.
5. Verifique se o PROMPTS.md registra corretamente o uso de IA e as atividades realizadas.
6. Confira git status, branch atual e git diff --stat.
7. Proponha uma sequência de commits lógicos, separando as contribuições reais: modelo, controladora, relatório, submenu, testes e documentação, conforme os arquivos efetivamente alterados.
8. Informe o que já funciona de maneira independente e o que ainda depende da integração com os outros integrantes.

Não altere datas, não crie commits fictícios e não simule contribuições. Não faça commit nem push ainda.

Apresente um relatório objetivo para minha aprovação. Quero revisar e depois publicar minha parte na branch lucas/manutencoes-c2.
````

Resposta recebida (resumo): A revisão preservou os arquivos e repetiu 33 testes unitários. Detectou InterfaceError/rollback e decimal.Overflow não tratados; nenhuma correção ou commit foi feito nessa auditoria.

O que foi feito com a resposta: Dois problemas reproduzidos em memória e relatados ao usuário para correção posterior, sem afirmar conformidade integral com um edital ainda não disponível.

Responsável: Lucas Aguiar

### Prompt Lucas 007 — Finalização e integração autorizadas

Data: 28/10/2026

Fonte: Codex (OpenAI)

Pedido (texto integral):

````text
# FINALIZAÇÃO DA C2 — FAESA — LUCAS

Você tem minha autorização para executar as alterações de código, correções, integrações, testes e commits necessários à conclusão da minha parte do projeto, dentro dos limites descritos abaixo.

**Prazo de entrega: 30/10/2026.**

Quero que você trabalhe diretamente na VM LabDatabase-FAESA, com o Oracle Database, preservando o trabalho dos colegas e seguindo o edital do professor Howard Cruz Roatti.

## 1. Repositório e atualização

Repositório: `vanessalonardelli/projeto-banco-dados-2026-2`

Branch de trabalho: `lucas/manutencoes-c2`

Branch principal atual: `main`, conforme a cópia baixada do GitHub.

Primeiro, execute `git fetch` e examine o repositório remoto atualizado, pois Vanessa e Carlos realizaram novos commits.

Verifique os arquivos locais e não rastreados antes de atualizar. Preserve toda a implementação já desenvolvida por mim com sua assistência.

Não descarte arquivos ou alterações locais. Não utilize reset destrutivo, limpeza indiscriminada ou force push.

Trabalhe sempre sobre a versão mais recente do grupo, adaptando meu código a ela, e nunca exigindo que os colegas adaptem o projeto ao meu módulo antigo.

## 2. Padrões reais do projeto

O sistema utiliza Python e Oracle Database 21c XE.

As três tabelas são FORNECEDORES, EQUIPAMENTOS e MANUTENCOES.

A estrutura existente usa:

- `src/model/fornecedores.py` — classe `Fornecedor`.
- `src/model/equipamentos.py` — classe `Equipamento`.
- `src/controller/controller_fornecedor.py` — classe `Controller_Fornecedor`.
- `src/controller/controller_equipamento.py` — classe `Controller_Equipamento`.
- `src/conexion/oracle_queries.py` — classe `OracleQueries`.
- `src/utils/config.py` — menus.
- `src/utils/splash_screen.py` — tela inicial.
- `src/reports/relatorios.py` — classe `Relatorio`.
- `src/principal.py` — entrada da aplicação.

O método do Carlos `Controller_Equipamento().busca_equipamento(oracle, id)` já existe e deve ser utilizado na integração.

O módulo de conexão utiliza métodos como `connect()`, `sqlToDataFrame()` e `write()`, com seus atributos de conexão e cursor.

Adapte minha controladora à interface real, em vez de desenvolver uma nova camada de conexão paralela.

Confirme os nomes atuais antes de modificar os arquivos, pois podem existir commits mais recentes.

## 3. Minha parte — Manutenções

Minha responsabilidade é:

- `src/model/manutencoes.py`
- `src/controller/controller_manutencao.py`
- Relatório SQL com JOIN.
- Integração ao programa principal.
- Testes gerais.
- Preparação do vídeo demonstrativo.

A classe deverá se chamar `Manutencao` e possuir os atributos definidos pelo SQL da Vanessa.

O atributo `equipamento` deverá representar um objeto `Equipamento`, não apenas o ID da chave estrangeira.

Use getters, setters e `to_string()` conforme o exemplo do professor.

A controladora deverá seguir a nomenclatura do grupo, preferencialmente `Controller_Manutencao`, e oferecer inserção, atualização, remoção, busca, listagem e verificação de existência conforme necessário.

Integre a busca de equipamentos utilizando o método real desenvolvido pelo Carlos.

Use `seq_manutencoes.NEXTVAL` para gerar o ID.

Preserve o SQL explícito e não utilize ORM. Verifique as regras específicas do edital sobre a construção de consultas antes de modificar o padrão do grupo.

## 4. Correções da auditoria anterior

Verifique se já foram implementadas. Se ainda estiverem pendentes, corrija:

**A. Tratamento de conexão Oracle**

Tratar `InterfaceError`, conexão encerrada e falha durante rollback, com mensagens compreensíveis e comportamento adequado dos menus.

**B. Validação de custo**

Impedir que valores extremos provoquem `decimal.Overflow` não tratado.

Respeitar a precisão de `NUMBER(9,2)` e validar entradas inválidas.

Crie ou ajuste os testes correspondentes.

Não reescreva código funcional sem necessidade.

## 5. Integração com o programa real

Na versão anterior, `src/principal.py` ainda contém referências a Cliente, Produto, Pedido e ItemPedido, herdadas do exemplo.

Adapte esse arquivo ao Sistema de Manutenção de Equipamentos.

Utilize os menus da Vanessa e preserve sua organização.

A aplicação deve funcionar executando:

`cd src && python3 principal.py`

Ela precisa apresentar o splash screen, os menus de relatórios, inserção, atualização, remoção e saída, e os submenus das três entidades.

As operações devem permitir continuar ou voltar ao menu principal conforme os critérios do edital.

Não permita que uma entrada inválida encerre inesperadamente a aplicação.

O programa precisa conseguir utilizar os controladores da Vanessa, do Carlos e o meu.

No módulo `src/reports/relatorios.py`, substitua as referências a relatórios antigos inexistentes pelos dois relatórios atuais:

1. Custo Total de Manutenções por Equipamento — GROUP BY, do Carlos.
2. Manutenções com Equipamento e Fornecedor — JOIN, do Lucas.

O relatório GROUP BY já possui uma consulta em `sql/relatorio_custo_por_equipamento.sql` na versão recebida. Verifique a localização atual antes de configurar os caminhos.

O meu relatório JOIN deve utilizar os relacionamentos FORNECEDORES → EQUIPAMENTOS → MANUTENCOES.

Evite relatórios duplicados, caminhos inconsistentes ou arquivos desnecessários.

## 6. Alterações nos arquivos dos colegas

Você pode modificar arquivos compartilhados quando isso for necessário para integrar o programa, especialmente `principal.py` e `reports/relatorios.py`.

Preserve a implementação original sempre que possível.

Se encontrar erros nos módulos dos colegas que impeçam a execução, faça a correção mínima necessária na minha branch, acompanhada de teste, e documente exatamente o que foi alterado.

Não realize refatorações gerais apenas por preferência de estilo.

Não substitua trabalho de outro integrante por uma implementação nova sem necessidade.

## 7. Comentários e organização

Quero um projeto acadêmico objetivo, com código compreensível e alinhado ao exemplo do professor.

Mantenha comentários realmente úteis para explicar regras, relacionamentos, validações ou pontos importantes da integração.

Retire comentários redundantes, instruções temporárias ou observações direcionadas ao processo de desenvolvimento que não façam sentido no código entregue.

Não retire comentários técnicos necessários nem créditos de código de referência.

Não acrescente arquitetura complexa, funcionalidades extras, APIs, interfaces gráficas ou dependências que não sejam necessárias ao edital.

Os arquivos de testes podem permanecer se forem úteis e estiverem organizados.

Não inclua ambientes virtuais, caches, logs temporários, arquivos privados ou credenciais no Git.

## 8. Segurança das credenciais

Foi identificado no ZIP um arquivo versionado chamado `src/conexion/passphrase/authentication.oracle`, contendo credenciais em texto legível.

Verifique seu rastreamento e prepare uma solução segura para utilização local, mantendo o programa executável na VM.

Não imprima senhas ou tokens nos resultados.

Não torne o repositório público.

Se a credencial estiver no histórico Git, informe a necessidade de coordenação com a proprietária para remover o segredo do histórico e substituí-lo. Não reescreva o histórico compartilhado automaticamente.

## 9. Registro de IA

O professor permite IA e exige transparência em `PROMPTS.md`.

A Vanessa já adotou registros com título, ferramenta, pedido resumido, resposta e aplicação no projeto.

Siga uma apresentação profissional, fiel ao uso efetivo das ferramentas e compatível com as regras do edital.

Registre as solicitações técnicas relativas ao desenvolvimento, correção, integração e testes. Não inclua conversas pessoais sem relação com o trabalho.

Não invente prompts, respostas, autoria ou ações. Não apresente um resumo como transcrição literal.

Caso o edital exija o texto integral de todos os prompts técnicos, respeite essa exigência.

Organize meus registros em seção identificada, sem alterar indevidamente os registros da Vanessa.

## 10. Commits — autorização concedida

Autorizo commits reais das alterações necessárias na branch `lucas/manutencoes-c2`.

Utilize a identidade Git configurada da minha conta.

Faça commits por etapas funcionais efetivamente concluídas, com mensagens simples e objetivas, como:

- Adiciona modelo de manutenções
- Implementa controladora de manutenções
- Adiciona relatório JOIN
- Integra manutenções aos menus
- Corrige validações e erros
- Ajusta integração do programa principal

Adapte as mensagens ao conteúdo realmente alterado.

Não simule períodos de atividade, não altere datas nem atribua a terceiros contribuições que não realizaram.

Não utilize `git add .` sem conferir os arquivos incluídos.

Pode realizar push para minha branch após conferir os testes pertinentes.

Não faça merge na `main` sem autorização específica. Se for necessário, prepare um pull request.

## 11. Testes completos

Primeiro execute os testes unitários, incluindo os casos corrigidos.

Depois execute o sistema completo na VM com Oracle.

Teste:

- Splash e contagem das três tabelas.
- Inserção de fornecedor, equipamento e manutenção.
- Atualização das três entidades.
- Exclusão das três entidades.
- Confirmação e cancelamento.
- Integridade de chaves estrangeiras.
- Repetição de inserção, atualização e remoção.
- Retorno aos menus.
- Relatório GROUP BY.
- Relatório JOIN.
- Entradas inválidas.
- Execução real de `python3 principal.py` a partir de `src`.

Use dados de teste apropriados e preserve os dados existentes. Não execute DROP TABLE, DROP SEQUENCE ou recriações destrutivas no banco de trabalho.

Não declare que algo funciona sem executar e conferir.

## 12. Vídeo demonstrativo

Após concluir a integração, prepare um roteiro objetivo para gravar a demonstração exigida no edital.

O vídeo deve mostrar o objetivo do sistema e todos os menus funcionando, sem necessidade de explicar o código-fonte.

Prepare uma ordem de demonstração que inclua cadastro, alteração, exclusão, consultas, relatórios e retorno aos menus.

Quero ter o programa pronto para gravação antes de 30/10.

## 13. Execução e conclusão

Você está autorizado a executar as tarefas rotineiras de programação, testes e correções necessárias, sem solicitar confirmação a cada comando simples.

Peça autorização adicional para ações destrutivas, reescrita de histórico compartilhado, divulgação de credenciais, publicação pública ou merge direto na main.

Se surgir uma decisão que dependa da Vanessa ou do Carlos, informe o bloqueio e continue as atividades independentes que forem possíveis.

No encerramento, apresente:

1. Arquivos criados e modificados.
2. Erros encontrados e soluções.
3. Testes executados e resultados reais.
4. Commits e branch publicada.
5. Funcionalidades prontas.
6. Pendências dos outros integrantes.
7. Comando exato para executar o programa.
8. Roteiro de gravação do vídeo.

**Prioridade absoluta: entregar um sistema funcional e compatível com o edital até sexta-feira.**

Não quero funcionalidades extras nem mudanças cosméticas desnecessárias. Quero a integração correta do que os três integrantes desenvolveram.
````

Resposta recebida (resumo): O projeto foi localizado no novo caminho Documents/Workspace, preservado em backup e atualizado para a main do grupo. Foram integrados OracleQueries, a busca real de equipamentos, os menus e os relatórios. As correções foram verificadas por testes unitários e Oracle, e commits reais foram criados sob autorização.

O que foi feito com a resposta: Modelo Manutencao, Controller_Manutencao, telas, OracleQueries, principal.py e Relatorio; remoção do rastreamento da credencial; preservação dos menus, modelos e consulta GROUP BY dos colegas. Sem reescrever histórico nem fazer merge na main.

Responsável: Lucas Aguiar

### Prompt Lucas 008 — Continuidade com o edital integral

Data: 28/10/2026

Fonte: Codex (OpenAI)

Pedido (texto integral):

````text
Continue a finalização da C2 de onde parou, preservando todas as alterações já realizadas.

Uma revisão independente comparou dois ZIPs consecutivos da branch main. A única alteração identificada entre eles foi em `src/reports/relatorios.py`, com a adição do relatório GROUP BY do Carlos.

Foram identificados os seguintes problemas na versão baixada:

1. `src/reports/relatorios.py` contém delimitadores Markdown (` ```python ` e ` ``` `), provocando SyntaxError.
2. Esse arquivo ainda tenta carregar consultas SQL do antigo sistema de pedidos.
3. A consulta `relatorio_custo_por_equipamento.sql` está na pasta `sql/` da raiz, mas o carregamento atual presume outro caminho.
4. `src/principal.py` ainda importa controladoras de clientes, produtos, pedidos e itens de pedidos que não existem no projeto atual.
5. O arquivo de credenciais Oracle ainda aparece na cópia do repositório e precisa ser protegido antes de qualquer publicação pública.

Você já recebeu autorização para corrigir, integrar, testar e realizar commits reais na minha branch.

Antes de continuar, execute `git status`, confira a branch atual e faça `git fetch` para identificar todos os commits mais recentes de Vanessa e Carlos. Preserve meu código e as alterações ainda não publicadas.

Corrija os problemas encontrados com alterações mínimas, sem reescrever os módulos dos colegas desnecessariamente.

Integre meu módulo de manutenções à arquitetura real da aplicação, incluindo Controller_Equipamento, OracleQueries, menus compartilhados, relatório JOIN e principal.py.

Verifique também as duas correções da auditoria anterior: InterfaceError/rollback e decimal.Overflow.

O PROMPTS.md existente possui registros da Vanessa. Acrescente os registros técnicos reais da minha participação, seguindo a organização utilizada no arquivo e as exigências do edital, sem modificar os registros dos demais.

Confirme que todos os scripts e imports funcionam executando `cd src && python3 principal.py`.

Realize os testes necessários no Oracle da VM, sem apagar dados existentes.

Você pode criar commits das contribuições reais e fazer push somente para `lucas/manutencoes-c2`, conforme minha autorização anterior. Não faça merge na main.

Priorize deixar o sistema completo funcionando para a gravação do vídeo até a entrega de 30/10/2026.

Ao terminar, informe objetivamente o que está pronto, quais testes realmente passaram, os commits publicados e o que ainda impede a gravação do vídeo.
````

Resposta recebida (resumo): O edital foi lido. Manutenções foi alinhada ao SQL textual por concatenação e às perguntas explícitas de repetição. Foram aprovados 52 testes unitários, 12 testes de manutenções no Oracle e 3 testes completos que executaram o programa real 22 vezes. Documentação e roteiro de vídeo foram preparados; o envio à branch é verificado no encerramento.

O que foi feito com a resposta: Testes de todas as entidades, confirmação/cancelamento, FK, relatórios, repetição, entradas inválidas e execução cd src && python3 principal.py; documentação Linux no README, guia do módulo e roteiro de gravação. Nenhum vídeo foi gravado ou publicado pelo Codex.

Responsável: Lucas Aguiar

### Fontes técnicas consultadas

- Edital C2 de Banco de Dados, professor Howard Roatti, atualização de 05/10/2026, fornecido em PDF pelo usuário em 28/10/2026.
- Contrato técnico do grupo e SQL/modelos/controladoras da main, revisão 41d63c5.
- Documentação do driver: <https://python-oracledb.readthedocs.io/en/latest/user_guide/sql_execution.html>.
- Chaves de servidor GitHub: <https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints>.
- Ambiente isolado Oracle XE: <https://github.com/gvenzl/oci-oracle-xe>.

O código é assistido por IA. Lucas deve estudar e compreender o código e os testes para a apresentação. Este registro não atribui revisão humana nem contribuições de código aos outros integrantes.


### Prompt Lucas 009 — Revisão das instruções de execução

Data: 29/10/2026

Fonte: ChatGPT Work (OpenAI)

Contexto: revisão do README integrado à main, com instruções gerais de execução no Linux e retirada de detalhes particulares do ambiente de desenvolvimento.

Pedido (texto integral das instruções de execução desta revisão):

```text
pode começar e seje rapido e discreto, sem deixar mensagens como "eu(eu nesse caso é vc chat) alterei, fis tal coisa, vanessa cuida disso"
```

```text
assume ai, ja deixei dentro do repositorio do trabalho
```

Resposta recebida (resumo): instruções organizadas para preparação do ambiente Python, criação inicial do banco com o script existente, configuração local da conexão e execução do programa.

O que foi feito com a resposta: revisão do README após conferência dos arquivos do repositório e do edital. Retirados caminhos pessoais, identificadores do ambiente de testes e recados internos. Preservados os links da documentação e o espaço para o vídeo. Formatação conferida na prévia do GitHub; sem execução de testes ou acesso à VM nesta revisão.

Responsável: Lucas Aguiar
