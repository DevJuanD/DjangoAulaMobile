]📱 Django Mobile

Projeto desenvolvido utilizando Python, Django, HTML, CSS e Bootstrap, com o objetivo de criar uma aplicação web responsiva, organizada e intuitiva, integrando funcionalidades de backend e uma interface adaptável para dispositivos móveis.

🚀 Tecnologias utilizadas
Python – Linguagem de programação.
Django – Framework para desenvolvimento web.
Bootstrap 5 – Framework CSS para criação de interfaces responsivas.
HTML5 – Estruturação das páginas.
CSS3 – Estilização da aplicação.
JavaScript – Interatividade das páginas.
SQLite – Banco de dados (padrão do Django, caso não tenha sido substituído).
📂 Estrutura do projeto
text
Django_API_Mobile/
│
├── manage.py
├── db.sqlite3
├── requirements.txt
│
├── projeto/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
└── app/
    ├── migrations/
    ├── templates/
    ├── static/
    ├── models.py
    ├── views.py
    ├── urls.py
    └── admin.py


Observação: a estrutura pode variar conforme a organização das aplicações Django.

⚙️ Como executar o projeto
1. Clonar o repositório
bash
git clone https://github.com/gabri-silva/Django_API_Mobile.git

2. Acessar a pasta
bash
cd Django_API_Mobile

3. Criar um ambiente virtual
bash
python -m venv venv

4. Ativar o ambiente virtual

Windows:

bash
venv\Scripts\activate


Linux/macOS:

bash
source venv/bin/activate

5. Instalar as dependências
bash
pip install -r requirements.txt

6. Executar as migrações
bash
python manage.py migrate

7. Iniciar o servidor
bash
python manage.py runserver


Acesse a aplicação pelo navegador:

http://127.0.0.1:8000/

🎨 Interface com Bootstrap

O projeto utiliza Bootstrap para proporcionar:

Layout responsivo.
Compatibilidade com dispositivos móveis.
Componentes visuais reutilizáveis.
Navegação intuitiva.
Organização e padronização das páginas.
📱 Responsividade

A interface é desenvolvida considerando diferentes tamanhos de tela, como:

Computadores (Desktop).
Tablets.
Smartphones.
👨‍💻 Autor

Gabri Silva

GitHub: @gabri-silva

📄 Licença

Este projeto foi desenvolvido para fins acadêmicos e educacionais.

⭐ Se este projeto foi útil, considere deixar uma estrela no repositório!
