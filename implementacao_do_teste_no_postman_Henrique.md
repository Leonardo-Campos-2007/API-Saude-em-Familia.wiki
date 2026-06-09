// CT01 — Sucesso (dados válidos)
pm.test("[CT01] Status code deve ser 201 - Sucesso", function () {
    pm.response.to.have.status(201);
});
pm.test("[CT01] Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Registrado com sucesso");
});

// CT01 sucesso
{
  "email": "usuario@email.com",
  "senha": "12345678",
  "dataNascimento": "2000-05-10"
}

// CT02 Email inválido
{
  "email": "usuarioemail.com",
  "senha": "12345678",
  "dataNascimento": "2000-05-10"
}

// CT03 Senha inválida
{
  "email": "usuario@email.com",
  "senha": "11111111",
  "dataNascimento": "2000-05-10"
}

// CT04 Data invalida 
{
  "email": "usuario@email.com",
  "senha": "12345678",
  "dataNascimento": "2026-15-40"
}

// CT05 Idade insuficiente 
{
  "email": "usuario@email.com",
  "senha": "12345678",
  "dataNascimento": "2012-05-10"
}





