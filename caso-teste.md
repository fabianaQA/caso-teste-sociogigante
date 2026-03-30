## 🧪 CT-001 – Login com credenciais válidas no Sociogigante

**Pré-condição:**  
Usuário cadastrado e acesso ao site Sociogigante  

**Dados de teste:**  
- Email: fabiana_fag@yahoo.com.br  
- Senha: 12345  

**Passos:**  
1. Acessar sociogigante.com  
2. Inserir o email: fabiana_fag@yahoo.com.br  
3. Inserir a senha: 12345  
4. Clicar no botão **"Log In"**

**Resultado esperado:**  
Usuário é redirecionado para a página inicial logada  

**Status:** ✅ Passou  

---

## 🧪 CT-002 – Login com email inválido no Sociogigante

**Pré-condição:**  
Usuário cadastrado e acesso ao site Sociogigante  

**Dados de teste:**  
- Email: fabiana_fabi@yahoo.com.br  
- Senha: 12345  

**Passos:**  
1. Acessar sociogigante.com  
2. Inserir email inválido: fabiana_fabi@yahoo.com.br  
3. Inserir a senha: 12345  
4. Clicar no botão **"Log In"**

**Resultado esperado:**  
Exibir mensagem de erro:  
> Por favor, confirme seus dados. Dados incorretos.

**Status:** ❌ Não passou  

---

## 🧪 CT-003 – Login com senha inválida no Sociogigante

**Pré-condição:**  
Usuário cadastrado e acesso ao site Sociogigante  

**Dados de teste:**  
- Email: fabiana_fag@yahoo.com.br  
- Senha: 1234567  

**Passos:**  
1. Acessar sociogigante.com  
2. Inserir o email: fabiana_fag@yahoo.com.br  
3. Inserir senha inválida: 1234567  
4. Clicar no botão **"Log In"**

**Resultado esperado:**  
Exibir mensagem de erro:  
> Por favor, confirme seus dados. Dados incorretos.

**Status:** ❌ Não passou  

Se quiser, posso também formatar isso em tabela Markdown (ótimo para GitHub/Jira) ou em formato de BDD (Gherkin).
