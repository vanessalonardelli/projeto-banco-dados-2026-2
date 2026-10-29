# Contrato técnico — C2 Banco de Dados (FAESA 2026/2)

**Estado:** base de integração acordada para implementação; conferir nomes e arquivos já existentes antes de criar novos.  
**Tema:** Sistema de Controle de Manutenção de Equipamentos.  
**Prazo de entrega do edital:** 30/10/2026.  
**Ambiente:** VM LabDatabase-FAESA, Ubuntu, Python 3.12, Oracle Database 21c XE via Docker.  
**Repositório do grupo:** `vanessalonardelli/projeto-banco-dados-2026-2`, branch principal `main`.

## 1. Fonte da verdade e compatibilidade

1. A modelagem/SQL entregue por Vanessa é a fonte de verdade para nomes de tabelas, colunas, chaves e sequências, desde que confirmado que é a última versão aprovada.
2. Antes de escrever arquivos, verificar o estado atual do repositório clonado e as diferenças remotas. **Não criar pastas duplicadas nem renomear arquivos dos colegas.**
3. Usar SQL explícito com driver Oracle, **sem ORM**. O FAQ do edital pede SQL montado com variável texto e concatenação de atributos; validar com o professor a aceitação de variáveis vinculadas (`bind variables`) para dados fornecidos pelo usuário, pois são mais seguras contra SQL injection.
4. Em `src/model`, seguir a convenção do exemplo do professor: arquivos no plural, classes no singular; em `src/controller`, arquivos `controller_...` no singular. Se alguém já criou outro nome, acordar a adaptação antes de alterar imports.
5. Na captura disponibilizada, o script está em `sql/create_tables_manutencao.sql`, com `sql` minúsculo. A pasta de **relatórios** proposta é `src/sql/` e não é a mesma pasta.
6. Não publicar senhas, chaves, tokens, `.venv`, dumps de banco ou credenciais no GitHub. Configuração de banco por ambiente/arquivo ignorado no git; nenhuma credencial em código versionado.

## 2. Esquema Oracle aprovado como referência

### `FORNECEDORES`
- `id_fornecedor` INTEGER PK NOT NULL — sequência `seq_fornecedores`.
- `nome` VARCHAR2(255) NOT NULL.
- `cnpj` VARCHAR2(14) NOT NULL UNIQUE.
- `telefone` VARCHAR2(20) NOT NULL.
- `email` VARCHAR2(255) NOT NULL.

### `EQUIPAMENTOS`
- `id_equipamento` INTEGER PK NOT NULL — sequência `seq_equipamentos`.
- `id_fornecedor` INTEGER FK NOT NULL → `fornecedores.id_fornecedor`.
- `nome` VARCHAR2(255) NOT NULL.
- `modelo` VARCHAR2(255) NOT NULL.
- `numero_serie` VARCHAR2(50) NOT NULL — marcado UNIQUE no diagrama, **ainda sem essa constraint no SQL fornecido**; Vanessa deve compatibilizar.
- `data_aquisicao` DATE NOT NULL.

### `MANUTENCOES`
- `id_manutencao` INTEGER PK NOT NULL — sequência `seq_manutencoes`.
- `id_equipamento` INTEGER FK NOT NULL → `equipamentos.id_equipamento`.
- `data_manutencao` DATE NOT NULL.
- `tipo_manutencao` VARCHAR2(20) NOT NULL.
- `status` VARCHAR2(20) NOT NULL.
- `descricao` VARCHAR2(255) NOT NULL.
- `custo` NUMBER(9,2) NOT NULL.

**Relacionamentos:** `FORNECEDORES 1:N EQUIPAMENTOS` e `EQUIPAMENTOS 1:N MANUTENCOES`. A manutenção não tem `id_fornecedor`; o fornecedor é obtido pelo equipamento.

**Pontos para validação com a Vanessa:** retirar a anotação incoerente “9 dígitos, 2 decimais” do campo FK `id_fornecedor` no diagrama; sincronizar `numero_serie` UNIQUE entre diagrama e SQL; determinar se haverá regra de custo não negativo e se os valores permitidos de `status` e `tipo_manutencao` serão validados no Python ou no banco. Não alterar a lógica do relacionamento sem aprovação do grupo.

## 3. Distribuição de responsabilidades aceita pelo grupo

| Responsável | Código e entregáveis principais |
|---|---|
| Vanessa | Diagrama e script SQL; modelo/controladora de fornecedores; menus e splash screen |
| Carlos Henrique | Modelo/controladora de equipamentos; conexão Oracle; relatório com `GROUP BY`; README |
| Lucas | Modelo/controladora de manutenções; relatório com `JOIN`; apoio à integração, testes e vídeo |
| Todos | `PROMPTS.md`, revisão da integração, testes e commits efetivos das respectivas contribuições |

**Nota:** não assumir que a atribuição de arquivo compartilhado autoriza editá-lo sem consultar o responsável. A integração do programa principal e o arquivo de relatórios compartilhado devem ter um integrador designado por vez.

## 4. Organização de arquivos e interfaces de integração

Os caminhos abaixo são **nomes convencionados para arquivos novos**; respeitar os já existentes após inspecionar o GitHub:

```
sql/create_tables_manutencao.sql         # existente, Vanessa
src/model/fornecedores.py                # classe Fornecedor, Vanessa
src/model/equipamentos.py                # classe Equipamento, Carlos
src/model/manutencoes.py                 # classe Manutencao, Lucas
src/controller/controller_fornecedor.py  # classe ControllerFornecedor, Vanessa
src/controller/controller_equipamento.py # classe ControllerEquipamento, Carlos
src/controller/controller_manutencao.py  # classe ControllerManutencao, Lucas
src/conexion/oracle_connection.py        # interface de conexão Oracle, Carlos (proposta)
src/sql/relatorio_agrupamento.sql        # Carlos (proposta)
src/sql/relatorio_manutencoes.sql         # Lucas (proposta)
src/reports/relatorios.py                # integração de relatórios: um responsável por vez
src/utils/config.py                      # Vanessa: menus
src/utils/splash_screen.py               # Vanessa: tela inicial
src/principal.py                         # integração, um responsável por vez
PROMPTS.md                               # todos; registrar uso real de IA
README.md                                # Carlos; preservar capitalização existente
requirements.txt                         # dependências reais utilizadas
```

### Modelos Python
- `Fornecedor`: propriedades para as cinco colunas de `fornecedores`.
- `Equipamento`: propriedades para as seis colunas de `equipamentos`; `fornecedor: Fornecedor` como associação de objeto, de acordo com o professor.
- `Manutencao`: propriedades para as sete colunas de `manutencoes`; `equipamento: Equipamento` como associação de objeto (não apenas `id_equipamento`).
- Usar construtores claros, `get_<atributo>`, `set_<atributo>` e `to_string()`; as chaves podem começar `None` até a inserção. Usar `datetime.date` para datas e `decimal.Decimal` para custo.

### Contrato proposto das controladoras
Padronizar para as três entidades (a assinatura exata só vira definitiva após checagem do código já existente):
- `__init__(self, conexao)` — receber a conexão Oracle; não criar conexões concorrentes em cada módulo.
- `existe(id: int) -> bool`.
- `buscar_por_id(id: int) -> objeto | None`.
- `listar() -> list[Objeto]`.
- `inserir(objeto) -> int` — devolver PK gerada com sequência Oracle.
- `atualizar(objeto) -> bool` — PK não é alterada; `False` quando não existe.
- `remover(id: int) -> bool` — remoção validada, com tratamento de integridade.

O módulo `src/conexion/oracle_connection.py` de Carlos deverá oferecer a **função proposta** `obter_conexao()` que retorna uma conexão compatível com cursor/commit/rollback/close. Se ele optar por outra interface, comunicar antes de começar a integrar os módulos.

### Comportamentos obrigatórios
- Todo `INSERT`, `UPDATE` e `DELETE` executa SQL no Oracle e confirma ou reverte transação adequadamente.
- Para remover registro pai com filhos dependentes, impedir a remoção com mensagem compreensível ou seguir procedimento com confirmação explícita, como no edital. Nunca excluir registros relacionados de forma silenciosa.
- Listar chave primária e descrição antes de atualizar/remover; pedir confirmação de exclusão; mostrar registro atualizado; permitir repetir ou voltar.
- Tela inicial deve consultar `COUNT(1)` de cada tabela e apresentar nome da aplicação, integrantes, professor, disciplina e semestre.
- Menus persistentes: relatórios, inserir, remover, atualizar, sair; submenus das entidades.
- Relatório de Lucas: `JOIN` entre `MANUTENCOES`, `EQUIPAMENTOS` e opcionalmente `FORNECEDORES`, sem inventar uma FK de manutenção para fornecedor.
- Relatório de Carlos: agregação real (`SUM`, `COUNT`) com `GROUP BY`.

## 5. Roteiro seguro de execução e versionamento

1. **Somente leitura:** confirmar autenticação no GitHub, clonar/atualizar o repositório real, listar árvore, branch e `git status`.
2. Não clonar dentro de uma pasta com arquivos conflitantes. Se a pasta vazia foi criada pelo Codex, clonar nela com `git clone <repo-ssh> .` e verificar branch `main`.
3. Criar branch de trabalho identificável, como `lucas/manutencoes`, a partir de `main` atualizada, se o fluxo acordado permitir.
4. Lucas implementa **primeiro** `src/model/manutencoes.py` e testes unitários do modelo; usa nomes exatos do SQL.
5. Depois implementa `controller_manutencao.py`, usando a conexão de Carlos e testes no Oracle; se a conexão ainda não estiver pronta, testar o módulo de forma isolada e listar a dependência pendente.
6. Implementa `src/sql/relatorio_manutencoes.sql` com `JOIN`; consulta também equipamento e fornecedor se aprovado.
7. Testa cenários: lista vazia, inclusão válida, FK inválida, atualização válida/inexistente, remoção confirmada/cancelada, custo com centavos, datas e relatório.
8. Documenta prompts utilizados, ferramenta/fonte e destino da resposta em `PROMPTS.md`, sem guardar dados de autenticação.
9. Faz commits pequenos de alterações **reais** sob seu próprio usuário, sem manipular datas, autoria ou métricas. Push e merge apenas com aprovação.
10. Ao integrar, designar uma pessoa para alterar por vez `principal.py`, menus e relatório principal; revisar e testar tudo na VM.

## 6. Critérios de pronto para a parte de Lucas

- [ ] Modelo `Manutencao` compila, corresponde ao SQL, tem getters/setters, `to_string()` e associação com `Equipamento`.
- [ ] Controladora insere, lista, busca, atualiza e remove corretamente no Oracle.
- [ ] IDs são obtidos da sequência Oracle e não informados manualmente como PK.
- [ ] FK de equipamento validada, consultas e transações tratadas corretamente.
- [ ] Relatório JOIN mostra resultados coerentes, inclusive com as relações corretas.
- [ ] Testes executados e resultados registrados, incluindo erros esperados.
- [ ] Alterações em arquivos próprios, sem sobrescrever trabalho dos colegas.
- [ ] Prompts utilizados devidamente registrados.
- [ ] Commits reais feitos por Lucas, quando autorizados, sem commits falsos.

## 7. Bloqueios que devem ser declarados (não presumidos)

- Acesso GitHub privado pela VM/Codex: **não confirmado nesta conversa**.
- Execução de `create_tables_manutencao.sql` em um schema Oracle de testes: **não confirmada**.
- Módulo de conexão Oracle de Carlos e esquema da assinatura dos métodos: **ainda não verificados no repositório**.
- Integração dos menus/relatórios com `principal.py`: **ainda não verificada**.
- Corrigir divergência diagrama/SQL sem alterar unilateralmente o trabalho da Vanessa.


## 8. Atualização de integração — 28/10/2026

As propostas e bloqueios anteriores registram o estado inicial do grupo. A
integração foi adaptada à main `41d63c5`, preservando os arquivos atuais dos colegas:

- A conexão real é `src/conexion/oracle_queries.py`, classe `OracleQueries`.
- As classes são `Controller_Fornecedor`, `Controller_Equipamento` e
  `Controller_Manutencao`. A busca usada é `Controller_Equipamento().busca_equipamento(oracle, id)`.
- Os dois relatórios SQL ficam em `sql/` da raiz, sem cópias duplicadas em `src/sql`.
- Manutenções recebe OracleQueries e mantém os métodos CRUD/consulta. As entradas
  interativas seguem os nomes inserir_manutencao, atualizar_manutencao e excluir_manutencao.
- O edital integral foi fornecido e conferido. SQL textual por concatenação,
  escape de aspas, sem ORM, e perguntas explícitas de repetição foram implementados.
- O modelo de manutenções usa date/Decimal; o modelo de equipamentos do Carlos
  conserva seu formato existente. Não se exigiu adaptação dos colegas ao módulo antigo.
- Vanessa já incluiu UNIQUE em numero_serie e retirou o bloco DROP do SQL atual.
- Acesso GitHub, integração e Oracle foram verificados. Passaram 67 testes por
  etapas, incluindo 22 execuções reais do programa completo.
- Credenciais locais foram retiradas do rastreamento. Rotação e tratamento do
  histórico compartilhado dependem da coordenação com a proprietária.
- Vídeo no YouTube, acesso do professor e integração da branch à main permanecem
  sujeitos às respectivas ações/aprovações; nenhum merge foi realizado.
