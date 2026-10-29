# Manutenções e integração — Lucas

Finalização validada em 28/10/2026 na VM LabDatabase-FAESA.
Base do grupo: `origin/main`, revisão `41d63c5`.
Branch de trabalho: `lucas/manutencoes-c2`; nenhum merge na main.

## Implementação

- `src/model/manutencoes.py`: classe `Manutencao`, getters/setters, associação a
  `Equipamento`, data com `date`, custo com `Decimal` e `to_string()`.
- `src/controller/controller_manutencao.py`: classe `Controller_Manutencao`, recebe
  `OracleQueries`, utiliza `Controller_Equipamento().busca_equipamento(oracle, id)`
  e oferece consulta, existência, listagem, inclusão, atualização e remoção.
- `src/view/menu_manutencoes.py`: coleta de dados e confirmação de exclusão,
  compartilhadas entre a controladora e o submenu isolado de testes.
- `sql/relatorio_manutencoes.sql`: JOIN manutenção → equipamento → fornecedor,
  na mesma pasta das consultas atuais do grupo; não há FK direta para fornecedor.
- `src/principal.py`: entrada real, controladoras das três entidades, menus da
  Vanessa e perguntas explícitas de repetição conforme os itens 6.b–6.d do edital.
- `src/reports/relatorios.py`: somente os relatórios GROUP BY do Carlos e JOIN do
  Lucas, sem marcadores Markdown ou consultas antigas. Caminhos relativos ao arquivo.

Os textos SQL da aplicação são construídos explicitamente com concatenação dos
atributos, conforme o FAQ e a etapa 3 do edital. No módulo de manutenções, IDs são
validados como inteiros positivos, datas são produzidas por `date.isoformat()`,
custos são formatados com duas casas e ponto decimal, e aspas de texto são
substituídas por duas aspas. Não há ORM. Os testes verificam armazenamento literal
de texto com aspas e trechos de SQL. A sequência é `seq_manutencoes.NEXTVAL`.

O ID só é atribuído ao objeto após o commit. Atualizações não alteram a PK.
A existência do equipamento é conferida antes da escrita, e a FK do Oracle
continua protegendo a integridade. Use conexão sem autocommit e sem alterações
pendentes de outro fluxo: commit/rollback afetam a transação inteira.

O SQL atual permite custo negativo; não foi criada regra extra nem lista fechada
para status/tipo. Custo deve caber em `NUMBER(9,2)`, sem fração de centavo. A
validação usa `copy_abs()` e trata exceções decimais, inclusive entradas extremas.
`InterfaceError`, erro de escrita e falha no rollback são tratados sem esconder o
erro original ou encerrar o menu inesperadamente.

## Alterações necessárias em arquivos compartilhados

| Arquivo | Alteração de Lucas |
|---|---|
| `src/principal.py` | Substituição das referências a clientes/produtos/pedidos pelas três entidades e controle de repetição/erros |
| `src/reports/relatorios.py` | Remoção dos delimitadores Markdown e referências antigas; carregamento das duas consultas atuais |
| `src/conexion/oracle_queries.py` | Configuração por ambiente/.env, caminho local robusto, fechamento de cursor e conexão, contexto e rollback protegido |
| `src/controller/controller_fornecedor.py` | Somente retornos False/True no cancelamento/sucesso da exclusão, para voltar corretamente ao principal |
| `src/controller/controller_equipamento.py` | Somente os mesmos retornos de confirmação de exclusão |
| `.gitignore` | Exclusão de configurações privadas e caches |
| `PROMPTS.md` | Registros anteriores da Vanessa preservados integralmente; oito pedidos técnicos integrais de Lucas acrescentados |
| `README.md` | Instruções Linux, configuração privada, execução e testes acrescentadas ao texto existente |

Os modelos `Fornecedor` e `Equipamento`, os menus de `config.py`, o splash, o
script de criação, os diagramas e a consulta GROUP BY não foram substituídos.
A Vanessa já retirou o bloco DROP do script e incluiu UNIQUE no número de série
na main atual. O script completo não foi executado sobre dados existentes.

## Ambiente desta VM

A pasta foi movida para
`/home/labdatabase/Documents/Workspace/projeto-banco-dados-2026-2`.
A implementação local anterior foi copiada com manifesto de hashes para um
backup em `/tmp/faesa-lucas-pre-integracao-20261028-5yqcvmkh` antes do fast-forward.
Os caminhos SQL e de configuração da aplicação não dependem do diretório antigo.

O contêiner `faesa-c2-lucas-oracle-test-20261025` permanece disponível e em execução
para a gravação. Imagem `gvenzl/oracle-xe:21-slim-faststart`, Oracle XE 21.3.0.0.0,
serviço `XEPDB1`, porta dinâmica ligada apenas a 127.0.0.1, schema `LUCAS_C2_TEST`.
Somente a UNIQUE já existente no SQL atual foi acrescentada ao schema de testes
antigo, após conferir que EQUIPAMENTOS estava vazia. Nenhum DROP ou reset foi usado.

O `.env` local aponta para esse schema de demonstração; `.env.oracle-test` guarda
sua configuração privada de testes. Ambos têm permissão 600 e são ignorados.
Não substituímos a credencial local antiga. Ela foi retirada do rastreamento Git.

O arquivo de autenticação já está no histórico compartilhado do grupo. A
proprietária deve coordenar substituição da senha exposta e eventual remoção do
segredo do histórico. Nenhum histórico compartilhado foi reescrito nesta tarefa.
Não torne o repositório público nem publique configurações privadas.

## Execução

Na raiz do projeto:

```bash
source .venv/bin/activate
cd src && python3 principal.py
```

Em uma instalação nova, siga o preparo no README. O arquivo `requirements.txt`
da raiz aponta para `src/requirements.txt`, que é a lista de dependências do grupo.
Se o Oracle estiver parado, inicie o contêiner e aguarde ficar healthy.

## Testes executados

Python 3.12.3, python-oracledb 26.0.1 e pandas 3.1.0.

| Grupo | Resultado em 28/10/2026 |
|---|---|
| Modelo | 11 aprovados |
| Controladora de manutenções | 17 aprovados |
| Telas de manutenções | 10 aprovados |
| OracleQueries | 5 aprovados |
| Principal/menus compartilhados | 9 aprovados |
| Manutenções no Oracle, com equipamento/fornecedor reais | 12 aprovados |
| Programa completo em subprocessos | 3 aprovados, com 22 execuções reais |
| Total | **67 testes aprovados**, executados por etapas |

A suíte unitária foi executada antes da integração Oracle. Os testes completos
executam literalmente `cd src && python3 principal.py`, com o Python do ambiente
virtual no PATH e as credenciais do schema de testes somente no ambiente do processo.
Verificam os efeitos no banco, em vez de depender apenas das mensagens de sucesso.

Foram testados splash/contagens, CRUD das três entidades, repetição de inserção,
atualização e remoção, confirmação/cancelamento, exclusão de filhos somente após
confirmação, bloqueio de FK, relatórios GROUP BY/JOIN, datas, centavos, custo
extremo, opções inválidas e retorno aos menus. Uma segunda conexão conferiu commits.
Um trigger exclusivo de teste provocou erro real para comprovar rollback, sendo
removido em seguida. A limpeza exclui somente IDs/CNPJs e marcas criados pelos
próprios testes. Não se reinicializam tabelas ou sequências.

Para testes unitários, na raiz com ambiente ativado:

```bash
python3 -m unittest discover -s tests -t . -v
```

Os 15 testes de Oracle ficam desativados sem autorização explícita. Para rodá-los
no schema exclusivo já configurado:

```bash
FAESA_ORACLE_TESTS=1 python3 -m unittest discover -s tests -t . -v
```

`tests/preparar_oracle.py` serve somente para schema de testes vazio e recusa
schema já inicializado. Não é necessário executá-lo novamente nesta VM.

## Entrega e gravação

O roteiro está em `docs/ROTEIRO_VIDEO.md`. O programa está preparado para gravação;
a gravação, a publicação real no YouTube e a inclusão do link ainda são tarefas
humanas. A proprietária também deve confirmar o acesso de `howardroatti` e conduzir
a revisão/integração da branch à main. Nenhum merge na main foi autorizado.
