# projeto-banco-dados-2026-2

Projeto acadêmico de integração entre linguagem de programação e banco de dados para a disciplina de Banco de Dados. O sistema gerencia fornecedores, equipamentos e manutenções, com operações de cadastro, consulta, atualização, exclusão e relatórios.

## Execução no Linux

Requisitos: VM da disciplina com Python 3.12, suporte a ambientes virtuais e Oracle Database 21c XE em execução, com o serviço XEPDB1 acessível.

### 1. Preparar o ambiente Python

Abra um terminal na raiz da pasta do projeto e execute, na ordem:

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r requirements.txt
```

### 2. Preparar o banco de dados

Na primeira instalação, conecte-se pelo SQL Developer ao schema Oracle que será usado pela aplicação. Abra [sql/create_tables_manutencao.sql](sql/create_tables_manutencao.sql) e execute o arquivo como script (F5). Ele cria as três tabelas, os relacionamentos e as sequências, insere registros de exemplo e confirma a transação.

Execute esse script somente em um schema vazio, com permissão para criar tabelas e sequências. Se as tabelas já estiverem preparadas, siga para a configuração da conexão, preservando os dados existentes.

### 3. Configurar a conexão

Na raiz do projeto, crie a configuração local a partir do modelo:

```bash
cp -n .env.example .env
chmod 600 .env
```

Edite o arquivo `.env` com o usuário e a senha do schema preparado no passo anterior e o endereço do serviço Oracle:

```dotenv
ORACLE_USER=seu_usuario
ORACLE_PASSWORD=sua_senha_local
ORACLE_DSN=127.0.0.1:1521/XEPDB1
```

Os valores acima são exemplos. Ajuste o host, a porta e o serviço ao Oracle disponível na VM. Variáveis de ambiente com esses nomes têm prioridade sobre o `.env`. Mantenha as credenciais apenas na configuração local; `.env` e `.venv/` são ignorados pelo Git.

### 4. Iniciar a aplicação

Com o banco disponível, execute a partir da raiz do projeto:

```bash
source .venv/bin/activate
cd src
python3 principal.py
```

Nas próximas execuções, basta repetir este passo; a instalação das dependências e a criação das tabelas não precisam ser refeitas.

## Utilização

A tela inicial apresenta os integrantes e a quantidade de registros em cada tabela. O menu principal oferece relatórios, inserção, atualização, remoção e saída. Os submenus permitem escolher fornecedores, equipamentos ou manutenções, repetir operações e retornar ao menu principal.

Cadastre primeiro o fornecedor, depois o equipamento e, por fim, a manutenção. Os IDs são gerados por sequências Oracle. Para atualizar ou remover, selecione o registro listado e siga as solicitações do menu. A exclusão solicita confirmação; quando houver registros relacionados, há uma confirmação adicional. Para preservar os registros dependentes, responda `N`.

Os relatórios disponíveis são:

- **Custo Total de Manutenções por Equipamento:** utiliza agrupamento (`GROUP BY`) para mostrar a quantidade de manutenções e o custo total por equipamento.
- **Manutenções com Equipamento e Fornecedor:** utiliza junção (`JOIN`) para apresentar os dados relacionados das três tabelas.

As consultas dos relatórios estão na pasta `sql/` da raiz.

## Testes

Para executar os testes unitários, abra um terminal na raiz do projeto:

```bash
source .venv/bin/activate
python3 -m unittest discover -s tests -t . -v
```

Os testes de integração com Oracle utilizam configuração separada e não são necessários para iniciar a aplicação. Os detalhes estão na [documentação técnica](docs/MANUTENCOES_LUCAS.md).

## Documentação

- [Diagrama relacional](docs/diagrama_relacional_manutencao.png)
- [Script de criação do banco](sql/create_tables_manutencao.sql)
- [Registro de uso de IA](PROMPTS.md)
- [Roteiro de demonstração](docs/ROTEIRO_VIDEO.md)

## Vídeo demonstrativo

Link do YouTube: a adicionar após a publicação.
