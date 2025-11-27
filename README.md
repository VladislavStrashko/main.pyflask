from flask import Flask

app = Flask(__name__)

fact1 = "Большинство людей, страдающих технологической зависимостью, испытывают сильный стресс, когда они находятся вне зоны покрытия сети или не могут использовать свои устройства."

@app.route("/")
def hello_world():
    return '<h1>Hello, World!</h1><a href="/page2"> нажми на меня я ссылка </a>'

@app.route("/page2")
def fact_text():
    return f'''
    <h1>Это вторая страница</h1>
    <p>{fact1}</p>
    <a href="/"> Вернуться обратно на первую страницу </a>'''

app.run(debug=True)
