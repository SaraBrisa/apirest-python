# apirest-python
Aula Carlão

Aula de Técnica Avançadas Fatec Taquaritinga

##Como baixar o projeto: copie o link do repositório, link aqui: https://github.com/sarabrisa/apirest-python.git

acesse a pasta de destino do projeto e execute um git clone: 

-- git clone https://github.com/sarabrisa/apirest-python.git

###criar o ambiente virtual vamos utilizar a biblioteca venv, para criar o ambiente, utilize o comando abaixo:

-- python -m venv myvenv 

ativar o ambiente virtual: 

-- source ./venv/Scripts/activate

pip install flask

pip freeze

pip freeze > requeriments.txt 

pip install -r requeriments.txt

git pull checkout -b ""

git status git add . git commit -m "" git push

git checkout main git merge "" git push

user test . http


user.name


--git rm --cached myvenv


git status

git pull

git checkout -b feat/aula-27

git status
git add .
git commit -m "feat/aula-27"
git puch
git puch -istream origin feat
git checkout main
git marge feat/aula-27
git puch
git puch producao


git init



### rotina comandos git

pip install flask_cors

git push --set-upstream origin [branch]
## drive

pip install mysql-connector-python

```python
def get_mysql_connection():
    conn = mysql.connector.connect(
        host=app.config['MYSQL_HOST'],
        user=app.config['MYSQL_USER'],
        password=app.config['MYSQL_PASSWORD'],
        database=app.config['MYSQL_DB']
    )
    return conn

@app.route('/')
def index():
    conn = get_mysql_connection()
    cursor = conn.cursor()
    cursor.execute("SELECT * FROM sua_tabela")
    results = cursor.fetchall()
    cursor.close()
    conn.close()
    return str(results)
```