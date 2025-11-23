# Mapa de Objetivos 🎯

<img width="745" height="440" alt="obj" src="https://github.com/user-attachments/assets/5f571083-b086-4d2e-82a6-b8e66366994b" />

*_O objetivo Acessar sistema é feito na outra entrega [Acessar Sistema](https://github.com/enzzopp/CC8122-IHC/wiki/Modelo-Conceitual)_

*_O diagrama de consolidação é feito na outra entrega [Acessar Sistema](https://github.com/enzzopp/CC8122-IHC/wiki/Modelo-Conceitual)_

---

# Design Centrado na Comunicação ✏️  

## **Nome do Cenário:** Criar Conta na Plataforma

| tópico > subtópico (diálogo) | falas e signos |
| :---- | :---- |
| Ir ao login| U: Já tenho conta. Como faço login? <br><br>D: É só clicar em **“Fazer login”** <br><br>U: Cliquei. <br><br>D: Pronto! Você foi direcionado para a **tela de login**. |
| Criar Conta | U: Quero criar uma nova conta para acessar o XAI4MED. <br><br>D: Certo! Você está na **tela de criação de conta**. Preencha os campos obrigatórios para continuar. |
| > Preencher informações pessoais | D: Comece informando seu **nome completo** no primeiro campo. <br><br>U: Ok, acabei de digitar meu nome. <br><br>D: Agora digite o seu **email**. <br><br>U: Certo, email digitado. <br><br>D: Agora crie uma **senha**. Você pode clicar no **ícone de olho** para visualizar a senha enquanto digita. <br><br>U: Ok, senha criada. <br><br>D: Por fim, informe seu **CPF** no último campo. <br><br>U: Preenchi tudo. |
| > Confirmar criação da conta | D: Muito bem! Agora clique no botão **“Criar Conta”** para finalizar seu cadastro. <br><br>U: Cliquei em “Criar Conta”. <br><br>D: Tudo certo! Sua conta foi criada com sucesso. Você será direcionado automaticamente para a **tela inicial do sistema**.<br><br> U: Ok, estou vendo a página inicial. |
---

## **Nome do Cenário:** Realizar Login na Plataforma

| tópico > subtópico (diálogo) | falas e signos |
| :---- | :---- |
| Ir ao cadastro | U: Não tenho conta ainda. Como faço? <br><br>D: É só clicar em **“Criar cadastro”**. <br><br>U: Cliquei. <br><br>D: Pronto! Você foi direcionado para a **tela de criação de conta**. |
| Realizar Login | U: Quero acessar o sistema. <br><br>D: Certo! Você está na **tela de login**. |
| > Preencher credenciais | D: Primeiro, clique no campo **“Digite seu email”** e insira o endereço cadastrado. <br><br>U: Email inserido. <br><br>D: Agora clique no campo **“Digite sua senha”**. Você pode usar o **ícone de olho** para visualizar sua senha. <br><br>U: Senha digitada. |
| > Confirmar login| D: Ótimo! Clique no botão **“Acessar”** para entrar na plataforma. <br><br>U: Cliquei no botão. <br><br>D: Validando as informações... Você será direcionado automaticamente para a **tela inicial do sistema**.<br><br> U: Ok, estou vendo a página inicial. |


# Esquema Conceitual de Signos 👁️

## **Tela de Cadastro – Criar Conta (C)**

| **Signo** | **Origem** | **Observações** | **Tipo de conteúdo** | **Restrição sobre conteúdo** | **Valor default** | **Prevenção e Recuperação** |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| título “Criar uma conta” | Aplicação | Identifica a tela e orienta o usuário sobre a ação atual. | Texto | Não interativo. | Exibido ao carregar a tela. | - |
| campo “Nome completo” | Convencionais | Campo de entrada de texto para identificação do usuário. | Input de texto | Não pode ser vazio. | Vazio | PP: placeholder orienta sobre conteúdo esperado. |
| campo “Email” | Convencionais | Campo destinado ao email. | Input de texto | Deve seguir formato válido (ex: nome@domínio). | Vazio | PA: validação em tempo real evita avanço com email inválido. |
| campo “Senha” | Convencionais | Campo para criação da senha. | Input protegido | - | Vazio | - |
| ícone “olho” | Convencionais | Permite visualizar ou ocultar a senha digitada. | Ícone clicável | - | Oculto (senha mascarada) | PP: evita erros ao digitar senha. |
| campo “CPF” | Convencionais | Identificador pessoal do usuário. | Input de texto | Deve seguir máscara padrão (000.000.000-00). | Vazio | PA: máscara automática reduz erro. |
| botão “Criar Conta” | Aplicação | Finaliza cadastro e registra usuário. | Botão | Ativado somente com todos os campos válidos. | Inativo | PA + AL: evita envio incompleto ou inválido. |
| link “Fazer login” | Convencionais | Direciona para a tela de login caso o usuário já tenha conta. | Link de texto| - | Ativo | - |

---

## **Tela de Login – Acessar Plataforma (L)**

| **Signo** | **Origem** | **Observações** | **Tipo de conteúdo** | **Restrição sobre conteúdo** | **Valor default** | **Prevenção e Recuperação** |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| título “Entrar na plataforma” | Aplicação | Identifica a tela e orienta o usuário sobre a ação atual. | Texto | Não interativo. | Exibido ao carregar a tela. | - |
| campo “Email” | Convencionais | Campo destinado ao email. | Input de texto | Deve seguir formato válido (ex: nome@domínio). | Vazio | PA: validação em tempo real evita avanço com email inválido. |
| campo “Senha” | Convencionais | Entrada de senha do usuário. | Input protegido | Deve corresponder à senha cadastrada. | Vazio | PA: feedback em caso de falha no login. |
| ícone “olho” | Convencionais | Permite visualizar ou ocultar a senha digitada. | Ícone clicável | - | Oculto (senha mascarada) | PP: evita erros ao digitar senha. |
| botão “Acessar” | Aplicação | Realiza tentativa de login. | Botão | Ativo somente após ambos os campos estarem preenchidos. | Inativo | PA + AL: impede tentativa de login incompleta. |
| link “Criar cadastro” | Convencionais | Navega para a tela de criação de conta. | Link de texto | - | Ativo | - |


