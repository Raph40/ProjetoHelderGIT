# ProjetoHelderGIT

Uma aplicação Python para gerir eventos, participantes e gerar certificados.

Este projeto disponibiliza uma interface web para organizar e participar em eventos. Permite aos utilizadores registar-se, iniciar sessão, consultar eventos, comprar bilhetes e descarregar certificados de participação. Os organizadores podem criar, editar e gerir eventos, bem como as respetivas atividades.

## Tecnologias utilizadas

- **Python**
- **Flask** – Framework web.
- **PyMongo** – Driver para MongoDB.
- **ReportLab** – Geração de documentos PDF.
- **Fitz** – Manipulação de documentos PDF.
- **Transformers** – Análise de sentimentos.
- **Googletrans** – Tradução.
- **Werkzeug** – Proteção e codificação de palavras-passe.
- **QR Code** – Geração de códigos QR.

## Instalação e execução

### 1. Instalar as dependências

```bash
pip install -r requirements.txt
```

> **Nota:** O ficheiro `requirements.txt` não está incluído no código-fonte original.

### 2. Configurar o MongoDB

Garantir que existe uma instância do MongoDB em execução no endereço:

```text
localhost:27017
```

### 3. Executar a aplicação

```bash
python Serviços.py
```

## Estrutura do projeto

```text
.
├── static/
│   └── styles.css
├── templates/
│   ├── AdicionarEventos.html
│   ├── ComprarBilhete.html
│   ├── EditarEventos.html
│   ├── EntrarEvento.html
│   ├── EventosDecorrer.html
│   ├── EventosFinalizados.html
│   ├── PaginaPDFs.html
│   ├── index_Aluno.html
│   ├── index_organizador.html
│   ├── login.html
│   └── register.html
├── AtividadesOOP.py
├── Connects.py
├── CriarPDF.py
├── EventosOOP.py
├── ParticipanteOOP.py
├── QRparaPDF.py
└── Serviços.py
```

## Principais funcionalidades e conceitos

### Gestão de eventos
**Ficheiros:** `EventosOOP.py`, `Serviços.py`

A classe `Evento` representa um evento e contém propriedades como nome, descrição, datas, capacidade e atividades associadas.

O ficheiro `Serviços.py` é responsável pela criação, consulta e alteração dos eventos na base de dados MongoDB.

### Autenticação e gestão de utilizadores
**Ficheiro:** `Serviços.py`

É utilizado o Flask-Login para gerir a autenticação dos utilizadores.

A aplicação contempla dois tipos de utilizadores:

- **Aluno:** Pode consultar eventos, participar e adquirir bilhetes.
- **Organizador:** Pode criar, editar e gerir eventos e respetivas atividades.

A proteção das palavras-passe é feita através do Werkzeug.

### Geração de certificados em PDF
**Ficheiros:** `CriarPDF.py`, `QRparaPDF.py`

A aplicação disponibiliza funcionalidades para gerar certificados de participação em formato PDF.

- `CriarPDF.py` utiliza Fitz para criar certificados com disposições específicas.
- `QRparaPDF.py` utiliza ReportLab para gerar documentos PDF e integrar códigos QR.

### Ligação à base de dados
**Ficheiros:** `Connects.py`, `Serviços.py`

A classe `Conexao`, definida em `Connects.py`, estabelece e gere a ligação à base de dados MongoDB.

São utilizadas as seguintes coleções:

- `TrabalhoHelder_Eventos`
- `TrabalhoHelder_Utilizadores`

O ficheiro `Serviços.py` utiliza esta ligação para executar operações CRUD (criação, consulta, atualização e eliminação de dados).

### Gestão de participantes
**Ficheiros:** `ParticipanteOOP.py`, `Serviços.py`

A classe `Participante` representa um participante e contém informações como nome, idade, NIF e número de telefone.

Inclui também funcionalidades para gerar códigos de acesso e gerir comentários, sendo aplicada análise de sentimentos aos comentários através da biblioteca Transformers.

## Licença

Este projeto não inclui um ficheiro `LICENSE`. Consequentemente, não está especificada qualquer licença para a utilização, modificação ou distribuição do código-fonte.
