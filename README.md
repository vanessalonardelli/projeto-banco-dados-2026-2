# projeto-banco-dados-2026-2
Projeto acadêmico de integração entre linguagem de programação e banco de dados para a disciplina de Banco de Dados.

## Execução no Linux

Requisitos: Python 3.12 e Oracle Database 21c XE, serviço XEPDB1, com o schema
preparado pelo SQL da pasta `sql/`. Não execute o script de criação sobre um
schema já existente. Os três modelos e relacionamentos seguem o SQL da Vanessa.

Na raiz do repositório:

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r requirements.txt
cp -n .env.example .env
chmod 600 .env
```

Edite `.env` localmente com `ORACLE_USER`, `ORACLE_PASSWORD` e `ORACLE_DSN`.
O DSN tem o formato `127.0.0.1:1521/XEPDB1`; ajuste a porta ao seu Oracle.
Não publique o `.env` nem o arquivo local de autenticação. Variáveis de ambiente
com esses nomes têm prioridade sobre o `.env`. Credenciais não são exibidas pelo programa.

Com o ambiente virtual ativado:

```bash
cd src && python3 principal.py
```

Na VM LabDatabase-FAESA o projeto existente foi localizado em
`/home/labdatabase/Documents/Workspace/projeto-banco-dados-2026-2`.
Seu `.env` local já foi preparado para o schema exclusivo de testes/demonstração.
O contêiner é `faesa-c2-lucas-oracle-test-20261025`. Se estiver parado, inicie-o
com `docker start faesa-c2-lucas-oracle-test-20261025` e aguarde ficar `healthy`.
Não é necessário recriar tabelas nem sequências para usar o sistema.

## Utilização

A tela inicial mostra integrantes e contagem das três tabelas. O menu permite
relatórios, inserção, atualização, remoção e saída. Há submenus para fornecedores,
equipamentos e manutenções, com pergunta de repetição das operações e retorno
ao menu principal. Cadastre fornecedor antes de equipamento e equipamento antes
de manutenção. IDs são gerados por sequências Oracle.

Os relatórios são Custo Total de Manutenções por Equipamento (GROUP BY, Carlos)
e Manutenções com Equipamento e Fornecedor (JOIN, Lucas). As duas consultas
ficam na pasta `sql/` da raiz. A remoção de registros relacionados pede confirmação
adicional; para preservar os filhos, responda N.

## Testes e demonstração

Na raiz, com o ambiente virtual ativado:

```bash
python3 -m unittest discover -s tests -t . -v
```

Os testes Oracle exigem um schema local exclusivo `LUCAS_C2_TEST` e autorização
explícita pela variável abaixo. A configuração privada fica em `.env.oracle-test`:

```bash
FAESA_ORACLE_TESTS=1 python3 -m unittest discover -s tests -t . -v
```

Na validação de 28/10/2026 passaram 52 testes unitários, 12 testes Oracle de
manutenções e 3 testes completos com 22 execuções reais do programa. Os testes
limpam somente os registros próprios e não reinicializam tabelas ou sequências.

O guia de integração está em [docs/MANUTENCOES_LUCAS.md](docs/MANUTENCOES_LUCAS.md).
O roteiro de demonstração está em [docs/ROTEIRO_VIDEO.md](docs/ROTEIRO_VIDEO.md).
O uso de IA está registrado em [PROMPTS.md](PROMPTS.md).
O diagrama está em [docs/diagrama_relacional_manutencao.png](docs/diagrama_relacional_manutencao.png).

Vídeo: gravação e publicação no YouTube pendentes; inserir o link real após publicar.
A proprietária deve confirmar o acesso do professor `howardroatti` ao repositório privado.
