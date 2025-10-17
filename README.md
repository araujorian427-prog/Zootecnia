# Zootecnia — Sistema Desktop (Java Swing)

Este repositório contém um **protótipo de sistema de zootecnia** para cadastro e consulta de **lotes** e **tipos de alimentação**, com **telas em Java Swing** e **persistência** (a ser evoluída) via **JDBC/MySQL**.

> **Status:** projeto acadêmico/protótipo. Há trechos a completar (métodos `TODO`, campos ainda não usados, e componentes de UI em desenvolvimento).

---

## 📦 Estrutura do projeto

```
src/
├── classes/                 # Núcleo de domínio e lógica
│   ├── Alimentacao.java     # Modelo de tipo de alimentação (proteína/kg, custo/kg)
│   ├── Lote.java            # Modelo de lote (raça, pesos, datas, etc. + esboço de persistência)
│   ├── Relatorio.java       # Estrutura para armazenar/retornar lotes antigos
│   ├── Sistema.java         # "Orquestrador" em memória (usuários, alimentação, lotes)
│   ├── Usuario.java         # Modelo de usuário + validação simples de senha (em memória)
│   └── Main.java            # Execução de exemplo em console
│
├── zootecnia/               # Camada de interface (Swing) e infraestrutura
│   ├── TelaDeAcesso.java    # Tela de login; validação simples e exemplo de acesso ao banco
│   ├── TelaDeOpcoes.java    # Menu principal (navega para cadastros/relatórios)
│   ├── CadastroDeLote.java  # Tela de cadastro de lote (campos, combos de data etc.)
│   ├── CadastroDeAlimentacao.java  # Tela de cadastro de alimentação (UI inicial)
│   ├── Relatorios.java      # Tela de relatórios (busca por lote — protótipo)
│   └── ConexaoDB.java       # Conexão JDBC com MySQL (DriverManager)
│
└── module-info.java         # Módulo Java: `module Zootecnia { requires java.desktop; requires java.sql; }`
```

---

## 🧠 Conceitos & responsabilidades

- **`classes.Sistema`**: mantém coleções **em memória** (`List`) de `Usuario`, `Alimentacao` e `Lote`. Expõe métodos para cadastrar/listar e **validar login** (comparação direta de senha).
- **`classes.Usuario`**: modelo de usuário. **Atenção:** senha é mantida em **texto puro** (somente para protótipo).
- **`classes.Alimentacao`**: tipo de alimentação (proteína/kg, custo/kg). Possui _stubs_ (`TODO`) para `getId()` e `getTipo()`.
- **`classes.Lote`**: modelo com campos de identificação, raça, pesos, datas etc. Há trechos de **persistência via JDBC** (uso de `PreparedStatement`) esboçados.
- **`classes.Relatorio`**: estrutura simples para guardar e recuperar uma lista de lotes antigos.
- **Camada Swing (`zootecnia.*`)**:
  - **`TelaDeAcesso`**: login visual. Exemplo de como abrir conexão (`ConexaoDB.getConnection()`) e navegar para `TelaDeOpcoes` ao autenticar.
  - **`TelaDeOpcoes`**: menu com botões que abrem as telas de **Cadastro de Lote**, **Cadastro de Alimentação** e **Relatórios**.
  - **`CadastroDeLote`** / **`CadastroDeAlimentacao`**: formulários para entrada de dados (a persistência ainda deve ser conectada ao banco).
  - **`Relatorios`**: tela de pesquisa por nome/ID do lote (retornos _mockados_ para demonstração).
- **`zootecnia.ConexaoDB`**: centraliza a URL, usuário e senha do MySQL e retorna um `Connection` via `DriverManager`.

---

## 🛠️ Pré‑requisitos

- **JDK 17+** (o projeto usa módulos Java)
- **MySQL 8+** rodando localmente
- **Driver JDBC do MySQL** disponível no _module path_ / _class path_ (ex.: `mysql-connector-j`)
- IDE (IntelliJ/Eclipse/VS Code) **ou** uso de `javac/java` via terminal

> **Importante (segurança):** `ConexaoDB.java` contém **credenciais hardcoded**. Em produção, use variáveis de ambiente, arquivos de configuração externos ou um cofre de segredos, e **nunca** faça _commit_ de senhas.

---

## 🗄️ Configuração do Banco (esboço)

O código referencia o banco `sistema_zootecnia` (host `localhost:3306`). Crie o schema antes de executar:

```sql
CREATE DATABASE IF NOT EXISTS sistema_zootecnia
  DEFAULT CHARACTER SET utf8mb4
  DEFAULT COLLATE utf8mb4_0900_ai_ci;
```

> As **tabelas** e **DDL completas** **não estão incluídas** no projeto. Como ponto de partida, você pode criar tabelas para `usuarios`, `lotes` e `alimentacoes`, e então conectar as telas/DAOs para inserir/consultar via JDBC.

---

## ▶️ Como compilar e executar (via terminal)

### 1) Compilar
No diretório raiz do projeto:
```bash
# Linux/macOS (ajuste o caminho do connector do MySQL)
javac -d out   --module-path lib:mysql-connector-j-8.x.x.jar   --module-source-path src $(find src -name "*.java")
```

No Windows (PowerShell), algo como:
```powershell
$files = Get-ChildItem -Recurse -Filter *.java | ForEach-Object { $_.FullName }
javac -d out `
  --module-path "lib;mysql-connector-j-8.x.x.jar" `
  --module-source-path src $files
```

### 2) Executar
Há **dois pontos de entrada** úteis:

- **Console de exemplo** (não abre UI): `classes.Main`
```bash
java -p out:mysql-connector-j-8.x.x.jar -m Zootecnia/classes.Main
```

- **Aplicação com UI (Swing)**: `zootecnia.TelaDeAcesso` (tela de login)
```bash
java -p out:mysql-connector-j-8.x.x.jar -m Zootecnia/zootecnia.TelaDeAcesso
```

> Se preferir, abra o projeto na sua IDE, configure o **Module SDK** (JDK 17+) e adicione o **MySQL Connector** ao module/class path; depois rode a classe `TelaDeAcesso`.

---

## 🧭 Fluxo de uso (UI)

1. **Login** (`TelaDeAcesso`) — valida usuário/senha (protótipo) e pode abrir conexão JDBC.
2. **Menu** (`TelaDeOpcoes`) — opções para **Cadastrar Lote**, **Cadastrar Alimentação** e **Relatórios**.
3. **Cadastros** — telas de formulário; a ligação com o banco deve ser finalizada (DAO/CRUD).
4. **Relatórios** — busca simples por lote (retorno _mockado_).

---

## 🔐 Observações de segurança e qualidade

- **Senhas em claro**: `Usuario` compara senhas em texto puro. Em produção, use **hash seguro** (ex.: BCrypt/Argon2) + _salt_.
- **Credenciais no código**: evite credenciais em `ConexaoDB`. Use **variáveis de ambiente** ou arquivo `application.properties`/`.env`.
- **Tratamento de erros**: prefira `try-with-resources` ao usar `Connection/PreparedStatement/ResultSet`.
- **Validação**: valide entradas das telas (campos obrigatórios, formatos, limites numéricos).
- **Camadas**: extraia a persistência para classes DAO/Repository; mantenha UI → Serviço → DAO bem separados.
- **Módulos**: `module-info.java` já declara `java.desktop` e `java.sql`.

---

## ✅ Próximos passos sugeridos

1. **Definir DDL** (tabelas `usuarios`, `lotes`, `alimentacoes`, `lotes_alimentacoes` se necessário).
2. **Criar DAOs** com CRUD completo e mapear as telas para esses DAOs.
3. **Implementar stubs** em `Alimentacao` (ex.: `getId()`, `getTipo()`), concluir campos pendentes em `Lote` e telas.
4. **Aplicar validação** e mensagens de erro/amigáveis nas telas.
5. **Autenticação real** (hash de senha; talvez perfis/permissões).
6. **Relatórios reais** com consultas SQL (ex.: filtros por data/raça/peso).

---

## 📄 Licença

Não há um arquivo de licença no projeto. Se for distribuir, considere adicionar uma licença (ex.: MIT, Apache-2.0).

---

## 💬 Dúvidas

Se quiser, posso **gerar o DDL inicial**, criar os **DAOs** e **conectar as telas** ao MySQL.
