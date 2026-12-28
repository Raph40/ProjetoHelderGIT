# ProjetoHelderGIT

A Python application for managing events, participants, and generating certificates.

This project provides a web interface for organizing and participating in events. It allows users to register, log in, view events, purchase tickets, and download participation certificates. Organizers can create, edit, and manage events and their associated activities.

## Tech Stack

* Python
* Flask (Web framework)
* PyMongo (MongoDB driver)
* ReportLab (PDF generation)
* Fitz (PDF manipulation)
* Transformers (Sentiment analysis)
* Googletrans (Translation)
* Werkzeug (Password hashing)
* QR Code generation

## Quick Start

1. **Install Dependencies:**
 ```bash
 pip install -r requirements.txt
 ```
 (Note: `requirements.txt` is not provided in the source, so this command is inferred.)

2. **Set up MongoDB:** Ensure a MongoDB instance is running on `localhost:27017`.

3. **Run the Application:**
 ```bash
 python Serviços.py
 ```

## Project Structure

```
.
├── static/
│ └── styles.css
├── templates/
│ ├── AdicionarEventos.html
│ ├── ComprarBilhete.html
│ ├── EditarEventos.html
│ ├── EntrarEvento.html
│ ├── EventosDecorrer.html
│ ├── EventosFinalizados.html
│ ├── PaginaPDFs.html
│ ├── index_Aluno.html
│ ├── index_organizador.html
│ ├── login.html
│ └── register.html
├── AtividadesOOP.py
├── Connects.py
├── CriarPDF.py
├── EventosOOP.py
├── ParticipanteOOP.py
├── QRparaPDF.py
└── Serviços.py
```

## Key Concepts

* **Event Management (`EventosOOP.py`, `Serviços.py`):** The `Evento` class models an event with properties like name, description, dates, capacity, and associated activities. The `Serviços.py` file handles the creation, retrieval, and modification of these events in the MongoDB database.
* **User Authentication and Roles (`Serviços.py`):** Flask-Login is used for user authentication. Users have roles ('aluno' or 'organizador'), which determine their access to different parts of the application. Password hashing is handled by Werkzeug.
* **PDF Certificate Generation (`CriarPDF.py`, `QRparaPDF.py`):** Two modules are responsible for generating PDF certificates. `CriarPDF.py` uses `fitz` to create certificates with specific layouts, while `QRparaPDF.py` uses `reportlab` for a different certificate generation approach.
* **Database Interaction (`Connects.py`, `Serviços.py`):** The `Conexao` class in `Connects.py` establishes and manages the connection to a MongoDB database. It defines collections for events (`TrabalhoHelder_Eventos`) and users (`TrabalhoHelder_Utilizadores`). `Serviços.py` uses this connection to perform CRUD operations.
* **Participant Handling (`ParticipanteOOP.py`, `Serviços.py`):** The `Participante` class represents a participant with details like name, age, NIF, and phone number. It also includes functionality for generating access codes and handling comments, with sentiment analysis applied to comments.

## License

This project does not appear to have a LICENSE file.
