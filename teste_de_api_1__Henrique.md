<img width="769" height="623" alt="image" src="https://github.com/user-attachments/assets/4c2fc9e1-6bc7-40f3-ab44-14d733284fc3" />
<img width="766" height="479" alt="image" src="https://github.com/user-attachments/assets/82f95dee-e2ff-4caa-aa72-b4eb081f2825" />
<img width="763" height="466" alt="image" src="https://github.com/user-attachments/assets/b7b672b8-5ddc-4619-9acc-f8f7e5d30727" />
<img width="763" height="449" alt="image" src="https://github.com/user-attachments/assets/e4231600-f13f-470d-b508-a7d6adbf007e" />
<img width="682" height="499" alt="image" src="https://github.com/user-attachments/assets/2642216b-a130-421c-a054-ec21f7a0f339" />
API EM PYTHON 

Arquivo: app.py

from flask import Flask, request, jsonify
from datetime import datetime
import uuid

app = Flask(__name__)

# ==========================================
# FUNÇÃO AUXILIAR
# ==========================================

def gerar_timestamp():
    return datetime.utcnow().strftime("%Y-%m-%dT%H:%M:%SZ")


# ==========================================
# ROTA PRINCIPAL
# ==========================================

@app.route('/')
def home():
    return jsonify({
        "status": "sucesso",
        "mensagem": "Servidor funcionando"
    })


# ==========================================
# API DE CADASTRO
# ==========================================

@app.route('/cadastro', methods=['POST'])
def cadastro():

    dados = request.get_json()

    email = dados.get('email')
    senha = dados.get('senha')
    data_nascimento = dados.get('dataNascimento')

    # EMAIL INVÁLIDO
    if '@' not in email:

        return jsonify({
            "status": "erro",
            "mensagem": "Email inválido",
            "codigoErro": "EMAIL_INVALIDO",
            "timestamp": gerar_timestamp()
        }), 400

    # SENHA INVÁLIDA
    if senha == "11111111":

        return jsonify({
            "status": "erro",
            "mensagem": "Senha inválida",
            "codigoErro": "SENHA_INVALIDA",
            "timestamp": gerar_timestamp()
        }), 400

    # DATA INVÁLIDA
    try:

        nascimento = datetime.strptime(
            data_nascimento,
            '%Y-%m-%d'
        )

    except:

        return jsonify({
            "status": "erro",
            "mensagem": "Data de nascimento inválida",
            "codigoErro": "DATA_INVALIDA",
            "timestamp": gerar_timestamp()
        }), 400

    # IDADE
    idade = datetime.now().year - nascimento.year

    if idade < 18:

        return jsonify({
            "status": "erro",
            "mensagem": "Idade insuficiente",
            "codigoErro": "IDADE_INSUFICIENTE",
            "timestamp": gerar_timestamp()
        }), 400

    return jsonify({
        "status": "sucesso",
        "mensagem": "Registrado com sucesso",
        "dados": {
            "idUsuario": str(uuid.uuid4()),
            "email": email,
            "dataCriacao": gerar_timestamp()
        }
    }), 201


# ==========================================
# API DE LOGIN
# ==========================================

@app.route('/login', methods=['POST'])
def login():

    dados = request.get_json()

    email = dados.get('email')
    senha = dados.get('senha')

    # USUÁRIO INVÁLIDO
    if email != "admin@email.com":

        return jsonify({
            "status": "erro",
            "mensagem": "Usuário não encontrado",
            "codigoErro": "USUARIO_NAO_ENCONTRADO",
            "timestamp": gerar_timestamp()
        }), 404

    # SENHA INCORRETA
    if senha != "123456":

        return jsonify({
            "status": "erro",
            "mensagem": "Senha incorreta",
            "codigoErro": "SENHA_INCORRETA",
            "timestamp": gerar_timestamp()
        }), 401

    return jsonify({
        "status": "sucesso",
        "mensagem": "Login realizado com sucesso",
        "dados": {
            "token": str(uuid.uuid4()),
            "email": email,
            "dataLogin": gerar_timestamp()
        }
    }), 200


# ==========================================
# EXECUÇÃO
# ==========================================

if __name__ == '__main__':

    app.run(
        host='0.0.0.0',
        port=8080,
        debug=True
    )

RESULTADO ESPERADO
Running on http://127.0.0.1:8080
<html>
<body>
<!--StartFragment--><h1 data-section-id="j0ghif" data-start="4175" data-end="4204">TESTE NO POSTMAN — CADASTRO</h1>
<h2 data-section-id="1hryvda" data-start="4206" data-end="4212">URL</h2>
<pre class="overflow-visible! px-0!" data-start="4214" data-end="4260"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>POST http://localhost:8080/cadastro</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h2 data-section-id="1hqoei1" data-start="4262" data-end="4272">Headers</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Key | Value
-- | --
Content-Type | application/json

</div></div>
<hr data-start="4337" data-end="4340">
<h1 data-section-id="1sh4ygw" data-start="4342" data-end="4366">CT01 — CADASTRO VÁLIDO</h1>
<h2 data-section-id="1xvz4wl" data-start="4368" data-end="4375">Body</h2>
<pre class="overflow-visible! px-0!" data-start="4377" data-end="4480"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>{</span><br><span>  "email": </span><span class="ͼk">"usuario@email.com"</span><span>,</span><br><span>  "senha": </span><span class="ͼk">"12345678"</span><span>,</span><br><span>  "dataNascimento": </span><span class="ͼk">"2000-05-10"</span><br><span>}</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h2 data-section-id="xlct5s" data-start="4482" data-end="4490">Tests</h2>
<pre class="overflow-visible! px-0!" data-start="4492" data-end="4759"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼm">pm</span><span class="ͼg">.</span><span>test(</span><span class="ͼk">"Status code deve ser 201"</span><span>, </span><span class="ͼg">function</span><span> () {</span><br><span>    </span><span class="ͼm">pm</span><span class="ͼg">.</span><span>response</span><span class="ͼg">.</span><span>to</span><span class="ͼg">.</span><span>have</span><span class="ͼg">.</span><span>status(</span><span class="ͼj">201</span><span>);</span><br><span>});</span><br><br><span class="ͼm">pm</span><span class="ͼg">.</span><span>test(</span><span class="ͼk">"Mensagem de sucesso"</span><span>, </span><span class="ͼg">function</span><span> () {</span><br><br><span>    </span><span class="ͼg">var</span><span> </span><span class="ͼm">json</span><span> </span><span class="ͼg">=</span><span> </span><span class="ͼm">pm</span><span class="ͼg">.</span><span>response</span><span class="ͼg">.</span><span>json();</span><br><br><span>    </span><span class="ͼm">pm</span><span class="ͼg">.</span><span>expect(</span><span class="ͼm">json</span><span class="ͼg">.</span><span>mensagem)</span><br><span>        </span><span class="ͼg">.</span><span>to</span><span class="ͼg">.</span><span>eql(</span><span class="ͼk">"Registrado com sucesso"</span><span>);</span><br><span>});</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="4761" data-end="4764">
<h1 data-section-id="hupulx" data-start="4766" data-end="4789">CT02 — EMAIL INVÁLIDO</h1>
<h2 data-section-id="1xvz4wl" data-start="4791" data-end="4798">Body</h2>
<pre class="overflow-visible! px-0!" data-start="4800" data-end="4902"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>{</span><br><span>  "email": </span><span class="ͼk">"usuarioemail.com"</span><span>,</span><br><span>  "senha": </span><span class="ͼk">"12345678"</span><span>,</span><br><span>  "dataNascimento": </span><span class="ͼk">"2000-05-10"</span><br><span>}</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h2 data-section-id="xlct5s" data-start="4904" data-end="4912">Tests</h2>
<pre class="overflow-visible! px-0!" data-start="4914" data-end="5177"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼm">pm</span><span class="ͼg">.</span><span>test(</span><span class="ͼk">"Status code deve ser 400"</span><span>, </span><span class="ͼg">function</span><span> () {</span><br><span>    </span><span class="ͼm">pm</span><span class="ͼg">.</span><span>response</span><span class="ͼg">.</span><span>to</span><span class="ͼg">.</span><span>have</span><span class="ͼg">.</span><span>status(</span><span class="ͼj">400</span><span>);</span><br><span>});</span><br><br><span class="ͼm">pm</span><span class="ͼg">.</span><span>test(</span><span class="ͼk">"Mensagem email inválido"</span><span>, </span><span class="ͼg">function</span><span> () {</span><br><br><span>    </span><span class="ͼg">var</span><span> </span><span class="ͼm">json</span><span> </span><span class="ͼg">=</span><span> </span><span class="ͼm">pm</span><span class="ͼg">.</span><span>response</span><span class="ͼg">.</span><span>json();</span><br><br><span>    </span><span class="ͼm">pm</span><span class="ͼg">.</span><span>expect(</span><span class="ͼm">json</span><span class="ͼg">.</span><span>mensagem)</span><br><span>        </span><span class="ͼg">.</span><span>to</span><span class="ͼg">.</span><span>eql(</span><span class="ͼk">"Email inválido"</span><span>);</span><br><span>});</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="5179" data-end="5182">
<h1 data-section-id="6s0h8n" data-start="5184" data-end="5207">CT03 — SENHA INVÁLIDA</h1>
<h2 data-section-id="1xvz4wl" data-start="5209" data-end="5216">Body</h2>
<pre class="overflow-visible! px-0!" data-start="5218" data-end="5321"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>{</span><br><span>  "email": </span><span class="ͼk">"usuario@email.com"</span><span>,</span><br><span>  "senha": </span><span class="ͼk">"11111111"</span><span>,</span><br><span>  "dataNascimento": </span><span class="ͼk">"2000-05-10"</span><br><span>}</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h2 data-section-id="xlct5s" data-start="5323" data-end="5331">Tests</h2>
<pre class="overflow-visible! px-0!" data-start="5333" data-end="5596"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼm">pm</span><span class="ͼg">.</span><span>test(</span><span class="ͼk">"Status code deve ser 400"</span><span>, </span><span class="ͼg">function</span><span> () {</span><br><span>    </span><span class="ͼm">pm</span><span class="ͼg">.</span><span>response</span><span class="ͼg">.</span><span>to</span><span class="ͼg">.</span><span>have</span><span class="ͼg">.</span><span>status(</span><span class="ͼj">400</span><span>);</span><br><span>});</span><br><br><span class="ͼm">pm</span><span class="ͼg">.</span><span>test(</span><span class="ͼk">"Mensagem senha inválida"</span><span>, </span><span class="ͼg">function</span><span> () {</span><br><br><span>    </span><span class="ͼg">var</span><span> </span><span class="ͼm">json</span><span> </span><span class="ͼg">=</span><span> </span><span class="ͼm">pm</span><span class="ͼg">.</span><span>response</span><span class="ͼg">.</span><span>json();</span><br><br><span>    </span><span class="ͼm">pm</span><span class="ͼg">.</span><span>expect(</span><span class="ͼm">json</span><span class="ͼg">.</span><span>mensagem)</span><br><span>        </span><span class="ͼg">.</span><span>to</span><span class="ͼg">.</span><span>eql(</span><span class="ͼk">"Senha inválida"</span><span>);</span><br><span>});</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="5598" data-end="5601">
<h1 data-section-id="er3tq9" data-start="5603" data-end="5625">CT04 — DATA INVÁLIDA</h1>
<h2 data-section-id="1xvz4wl" data-start="5627" data-end="5634">Body</h2>
<pre class="overflow-visible! px-0!" data-start="5636" data-end="5739"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>{</span><br><span>  "email": </span><span class="ͼk">"usuario@email.com"</span><span>,</span><br><span>  "senha": </span><span class="ͼk">"12345678"</span><span>,</span><br><span>  "dataNascimento": </span><span class="ͼk">"2026-15-40"</span><br><span>}</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h2 data-section-id="xlct5s" data-start="5741" data-end="5749">Tests</h2>
<pre class="overflow-visible! px-0!" data-start="5751" data-end="6026"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼm">pm</span><span class="ͼg">.</span><span>test(</span><span class="ͼk">"Status code deve ser 400"</span><span>, </span><span class="ͼg">function</span><span> () {</span><br><span>    </span><span class="ͼm">pm</span><span class="ͼg">.</span><span>response</span><span class="ͼg">.</span><span>to</span><span class="ͼg">.</span><span>have</span><span class="ͼg">.</span><span>status(</span><span class="ͼj">400</span><span>);</span><br><span>});</span><br><br><span class="ͼm">pm</span><span class="ͼg">.</span><span>test(</span><span class="ͼk">"Mensagem data inválida"</span><span>, </span><span class="ͼg">function</span><span> () {</span><br><br><span>    </span><span class="ͼg">var</span><span> </span><span class="ͼm">json</span><span> </span><span class="ͼg">=</span><span> </span><span class="ͼm">pm</span><span class="ͼg">.</span><span>response</span><span class="ͼg">.</span><span>json();</span><br><br><span>    </span><span class="ͼm">pm</span><span class="ͼg">.</span><span>expect(</span><span class="ͼm">json</span><span class="ͼg">.</span><span>mensagem)</span><br><span>        </span><span class="ͼg">.</span><span>to</span><span class="ͼg">.</span><span>eql(</span><span class="ͼk">"Data de nascimento inválida"</span><span>);</span><br><span>});</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="6028" data-end="6031">
<h1 data-section-id="1tcjs43" data-start="6033" data-end="6060">CT05 — IDADE INSUFICIENTE</h1>
<h2 data-section-id="1xvz4wl" data-start="6062" data-end="6069">Body</h2>
<pre class="overflow-visible! px-0!" data-start="6071" data-end="6174"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>{</span><br><span>  "email": </span><span class="ͼk">"usuario@email.com"</span><span>,</span><br><span>  "senha": </span><span class="ͼk">"12345678"</span><span>,</span><br><span>  "dataNascimento": </span><span class="ͼk">"2012-05-10"</span><br><span>}</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h2 data-section-id="xlct5s" data-start="6176" data-end="6184">Tests</h2>
<pre class="overflow-visible! px-0!" data-start="6186" data-end="6457"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼm">pm</span><span class="ͼg">.</span><span>test(</span><span class="ͼk">"Status code deve ser 400"</span><span>, </span><span class="ͼg">function</span><span> () {</span><br><span>    </span><span class="ͼm">pm</span><span class="ͼg">.</span><span>response</span><span class="ͼg">.</span><span>to</span><span class="ͼg">.</span><span>have</span><span class="ͼg">.</span><span>status(</span><span class="ͼj">400</span><span>);</span><br><span>});</span><br><br><span class="ͼm">pm</span><span class="ͼg">.</span><span>test(</span><span class="ͼk">"Mensagem idade insuficiente"</span><span>, </span><span class="ͼg">function</span><span> () {</span><br><br><span>    </span><span class="ͼg">var</span><span> </span><span class="ͼm">json</span><span> </span><span class="ͼg">=</span><span> </span><span class="ͼm">pm</span><span class="ͼg">.</span><span>response</span><span class="ͼg">.</span><span>json();</span><br><br><span>    </span><span class="ͼm">pm</span><span class="ͼg">.</span><span>expect(</span><span class="ͼm">json</span><span class="ͼg">.</span><span>mensagem)</span><br><span>        </span><span class="ͼg">.</span><span>to</span><span class="ͼg">.</span><span>eql(</span><span class="ͼk">"Idade insuficiente"</span><span>);</span><br><span>});</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="6459" data-end="6462">
<h1 data-section-id="2ukn95" data-start="6464" data-end="6490">TESTE NO POSTMAN — LOGIN</h1>
<h2 data-section-id="1hryvda" data-start="6492" data-end="6498">URL</h2>
<pre class="overflow-visible! px-0!" data-start="6500" data-end="6543"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>POST http://localhost:8080/login</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="6545" data-end="6548">
<h1 data-section-id="6f5hum" data-start="6550" data-end="6571">CT01 — LOGIN VÁLIDO</h1>
<h2 data-section-id="1xvz4wl" data-start="6573" data-end="6580">Body</h2>
<pre class="overflow-visible! px-0!" data-start="6582" data-end="6647"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>{</span><br><span>  "email": </span><span class="ͼk">"admin@email.com"</span><span>,</span><br><span>  "senha": </span><span class="ͼk">"123456"</span><br><span>}</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h2 data-section-id="xlct5s" data-start="6649" data-end="6657">Tests</h2>
<pre class="overflow-visible! px-0!" data-start="6659" data-end="6934"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼm">pm</span><span class="ͼg">.</span><span>test(</span><span class="ͼk">"Status code deve ser 200"</span><span>, </span><span class="ͼg">function</span><span> () {</span><br><span>    </span><span class="ͼm">pm</span><span class="ͼg">.</span><span>response</span><span class="ͼg">.</span><span>to</span><span class="ͼg">.</span><span>have</span><span class="ͼg">.</span><span>status(</span><span class="ͼj">200</span><span>);</span><br><span>});</span><br><br><span class="ͼm">pm</span><span class="ͼg">.</span><span>test(</span><span class="ͼk">"Mensagem login sucesso"</span><span>, </span><span class="ͼg">function</span><span> () {</span><br><br><span>    </span><span class="ͼg">var</span><span> </span><span class="ͼm">json</span><span> </span><span class="ͼg">=</span><span> </span><span class="ͼm">pm</span><span class="ͼg">.</span><span>response</span><span class="ͼg">.</span><span>json();</span><br><br><span>    </span><span class="ͼm">pm</span><span class="ͼg">.</span><span>expect(</span><span class="ͼm">json</span><span class="ͼg">.</span><span>mensagem)</span><br><span>        </span><span class="ͼg">.</span><span>to</span><span class="ͼg">.</span><span>eql(</span><span class="ͼk">"Login realizado com sucesso"</span><span>);</span><br><span>});</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="6936" data-end="6939">
<h1 data-section-id="1dlq0va" data-start="6941" data-end="6972">CT02 — USUÁRIO NÃO ENCONTRADO</h1>
<h2 data-section-id="1xvz4wl" data-start="6974" data-end="6981">Body</h2>
<pre class="overflow-visible! px-0!" data-start="6983" data-end="7048"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>{</span><br><span>  "email": </span><span class="ͼk">"teste@email.com"</span><span>,</span><br><span>  "senha": </span><span class="ͼk">"123456"</span><br><span>}</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h2 data-section-id="xlct5s" data-start="7050" data-end="7058">Tests</h2>
<pre class="overflow-visible! px-0!" data-start="7060" data-end="7330"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼm">pm</span><span class="ͼg">.</span><span>test(</span><span class="ͼk">"Status code deve ser 404"</span><span>, </span><span class="ͼg">function</span><span> () {</span><br><span>    </span><span class="ͼm">pm</span><span class="ͼg">.</span><span>response</span><span class="ͼg">.</span><span>to</span><span class="ͼg">.</span><span>have</span><span class="ͼg">.</span><span>status(</span><span class="ͼj">404</span><span>);</span><br><span>});</span><br><br><span class="ͼm">pm</span><span class="ͼg">.</span><span>test(</span><span class="ͼk">"Usuário não encontrado"</span><span>, </span><span class="ͼg">function</span><span> () {</span><br><br><span>    </span><span class="ͼg">var</span><span> </span><span class="ͼm">json</span><span> </span><span class="ͼg">=</span><span> </span><span class="ͼm">pm</span><span class="ͼg">.</span><span>response</span><span class="ͼg">.</span><span>json();</span><br><br><span>    </span><span class="ͼm">pm</span><span class="ͼg">.</span><span>expect(</span><span class="ͼm">json</span><span class="ͼg">.</span><span>mensagem)</span><br><span>        </span><span class="ͼg">.</span><span>to</span><span class="ͼg">.</span><span>eql(</span><span class="ͼk">"Usuário não encontrado"</span><span>);</span><br><span>});</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="7332" data-end="7335">
<h1 data-section-id="1yoph0s" data-start="7337" data-end="7361">CT03 — SENHA INCORRETA</h1>
<h2 data-section-id="1xvz4wl" data-start="7363" data-end="7370">Body</h2>
<pre class="overflow-visible! px-0!" data-start="7372" data-end="7437"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>{</span><br><span>  "email": </span><span class="ͼk">"admin@email.com"</span><span>,</span><br><span>  "senha": </span><span class="ͼk">"999999"</span><br><span>}</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h2 data-section-id="xlct5s" data-start="7439" data-end="7447">Tests</h2>
<pre class="overflow-visible! px-0!" data-start="7449" data-end="7705" data-is-last-node=""><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼm">pm</span><span class="ͼg">.</span><span>test(</span><span class="ͼk">"Status code deve ser 401"</span><span>, </span><span class="ͼg">function</span><span> () {</span><br><span>    </span><span class="ͼm">pm</span><span class="ͼg">.</span><span>response</span><span class="ͼg">.</span><span>to</span><span class="ͼg">.</span><span>have</span><span class="ͼg">.</span><span>status(</span><span class="ͼj">401</span><span>);</span><br><span>});</span><br><br><span class="ͼm">pm</span><span class="ͼg">.</span><span>test(</span><span class="ͼk">"Senha incorreta"</span><span>, </span><span class="ͼg">function</span><span> () {</span><br><br><span>    </span><span class="ͼg">var</span><span> </span><span class="ͼm">json</span><span> </span><span class="ͼg">=</span><span> </span><span class="ͼm">pm</span><span class="ͼg">.</span><span>response</span><span class="ͼg">.</span><span>json();</span><br><br><span>    </span><span class="ͼm">pm</span><span class="ͼg">.</span><span>expect(</span><span class="ͼm">json</span><span class="ͼg">.</span><span>mensagem)</span><br><span>        </span><span class="ͼg">.</span><span>to</span><span class="ͼg">.</span><span>eql(</span><span class="ͼk">"Senha incorreta"</span><span>);</span><br><span>});</span></code></pre></div></div></div></div></div></div></div></div></div></div></div></div></pre><!--EndFragment-->
</body>
</html>