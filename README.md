# Django Aula Mobile

Aplicação acadêmica de cadastro de alunos com Django, SQLite, HTML, CSS e JavaScript.

## Requisitos

- Git.
- Python com pip e suporte a ambientes virtuais (testado com Python 3.14).
- Internet para instalar as dependências na primeira execução.

## Windows (PowerShell)

Execute os comandos abaixo, um por vez:

```powershell
git clone https://github.com/DevJuanD/DjangoAulaMobile.git
cd DjangoAulaMobile
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r Django_API_Mobile\requirements.txt
.\.venv\Scripts\python.exe Django_API_Mobile\manage.py migrate
.\.venv\Scripts\python.exe Django_API_Mobile\manage.py runserver
```

Se o comando `py` não estiver disponível, use `python -m venv .venv` no lugar de `py -3 -m venv .venv`. Não é necessário ativar o ambiente virtual.

## Linux/macOS

```bash
git clone https://github.com/DevJuanD/DjangoAulaMobile.git
cd DjangoAulaMobile
python3 -m venv .venv
.venv/bin/python -m pip install -r Django_API_Mobile/requirements.txt
.venv/bin/python Django_API_Mobile/manage.py migrate
.venv/bin/python Django_API_Mobile/manage.py runserver
```

No Ubuntu/Debian, se a criação do ambiente virtual falhar por falta de suporte a venv, instale o pacote `python3-venv` com o gerenciador de pacotes do sistema.

## Acessar e executar novamente

Abra http://127.0.0.1:8000/ no navegador. Para parar o servidor, pressione `Ctrl+C`.

Nas próximas execuções, entre na pasta `DjangoAulaMobile` e execute apenas o último comando correspondente ao seu sistema. Após atualizar o código, reinstale as dependências e execute `migrate` novamente.

O SQLite dispensa um servidor de banco separado. As migrações estão incluídas e permitem criar o banco do zero. O arquivo `db.sqlite3` incluído contém o estado do banco enviado com o projeto; alterações locais ficam no seu computador até serem versionadas explicitamente.

## Arquivos principais

- `Django_API_Mobile/requirements.txt`: dependências Python.
- `Django_API_Mobile/manage.py`: comandos do Django.
- `Django_API_Mobile/config/`: configuração e rotas.
- `Django_API_Mobile/alunos/`: modelos, migrações e API de alunos.
- `Django_API_Mobile/Templates/`: interface HTML.
- `Django_API_Mobile/static/`: CSS, JavaScript e Bootstrap local.

Ambientes virtuais e caches do Python são gerados em cada computador e não precisam ser enviados ao GitHub. Não é necessário clonar submódulos.

As configurações atuais são destinadas ao desenvolvimento local (`DEBUG=True` e chave didática). A publicação em produção exige configuração própria.

## Créditos

Projeto original de Gabri Silva (@gabri-silva), adaptado neste repositório para uso acadêmico.
