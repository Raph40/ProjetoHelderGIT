# Gestão de Eventos

Uma aplicação web desenvolvida em Python para a gestão de eventos, atividades e participantes, com geração de certificados de participação em formato PDF.

A aplicação permite que alunos consultem eventos disponíveis, adquiram bilhetes, participem em atividades e obtenham certificados. Os organizadores podem criar, editar e gerir os seus eventos, incluindo as respetivas atividades e participantes.

## Tecnologias utilizadas

| Tecnologia | Utilização |
|---|---|
| Python | Linguagem de programação |
| Flask | Desenvolvimento da aplicação web |
| Flask-Login | Autenticação e gestão de sessões |
| MongoDB | Base de dados NoSQL |
| PyMongo | Ligação e interação com MongoDB |
| ReportLab | Geração de documentos PDF |
| PyMuPDF (Fitz) | Manipulação e extração de conteúdo de PDFs |
| Transformers | Análise de sentimentos |
| PyTorch | Suporte aos modelos de inteligência artificial |
| Googletrans | Tradução de conteúdos |
| Werkzeug | Proteção de palavras-passe |
| QR Code | Geração de códigos QR |
| Pillow | Processamento de imagens |

## Funcionalidades principais

### Gestão de utilizadores
- Registo e autenticação de utilizadores.
- Diferenciação entre alunos e organizadores.
- Controlo de acesso de acordo com o tipo de utilizador.
- Proteção de palavras-passe através de hashing.

### Gestão de eventos
- Criação e edição de eventos.
- Definição de datas, capacidade e condições de participação.
- Associação de atividades aos eventos.
- Remoção de eventos.
- Importação de eventos através de ficheiros CSV.

### Gestão de participantes
- Registo de participantes nos eventos.
- Emissão de bilhetes com códigos de acesso.
- Validação da entrada nos eventos.
- Controlo da capacidade dos eventos.
- Registo de comentários dos participantes.

### Certificados e documentos PDF
- Geração de certificados de participação.
- Descarregamento de certificados em formato PDF.
- Tradução de documentos para outros idiomas.
- Geração de códigos QR associados aos eventos.

### Análise de sentimentos
- Análise automática dos comentários dos participantes através de modelos Transformers.
- Classificação dos comentários numa escala de 1 a 5 estrelas.
- Geração de mensagens de resposta de acordo com a classificação obtida.

## Estrutura do projeto

```text
ProjetoHelderGIT/
│
├── static/
│   └── styles.css
│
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
│
├── AtividadesOOP.py
├── Connects.py
├── CriarPDF.py
├── EventosOOP.py
├── ParticipanteOOP.py
├── QRparaPDF.py
├── Serviços.py
└── requirements.txt
```

## Organização do código

| Ficheiro | Responsabilidade |
|---|---|
| `Serviços.py` | Aplicação Flask, rotas, autenticação e operações sobre os eventos e utilizadores. |
| `Connects.py` | Estabelecimento e gestão da ligação à base de dados MongoDB. |
| `EventosOOP.py` | Classe `Evento` e respetiva gestão de propriedades e atividades. |
| `AtividadesOOP.py` | Classe `Atividades` e gestão das atividades associadas aos eventos. |
| `ParticipanteOOP.py` | Classe `Participante`, validação de dados e geração de códigos de acesso. |
| `CriarPDF.py` | Criação e manipulação de certificados e documentos PDF. |
| `QRparaPDF.py` | Geração de documentos PDF com integração de códigos QR. |

## Instalação e execução

### Pré-requisitos

- Python instalado.
- MongoDB instalado e em execução.

### 1. Clonar o repositório

```bash
git clone https://github.com/Raph40/ProjetoHelderGIT.git
```

Entrar na pasta do projeto:

```bash
cd ProjetoHelderGIT
```

### 2. Criar um ambiente virtual

```bash
python -m venv venv
```

Ativar o ambiente virtual:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux:**
```bash
source venv/bin/activate
```

### 3. Instalar as dependências

```bash
pip install -r requirements.txt
```

### 4. Configurar a base de dados

A aplicação utiliza MongoDB e estabelece a ligação através do seguinte endereço:

```text
mongodb://localhost:27017/
```

A base de dados utilizada é `Eventos_Helder`, com as seguintes coleções:

- `collEventos`
- `collUtilizadores`

### 5. Executar a aplicação

```bash
python Serviços.py
```

Após iniciar a aplicação, esta ficará disponível através do endereço local apresentado pelo Flask, normalmente:

```text
http://127.0.0.1:5000
```

## Licença

Este repositório não contém um ficheiro `LICENSE`. A utilização, modificação e distribuição do código não estão abrangidas por uma licença explícita.
