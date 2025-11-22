# Criar Conta na Plataforma

Ao acessar a área de autenticação do XAI4MED, o usuário que ainda não possui cadastro é direcionado para a tela de **Criar Conta**, onde deve preencher um formulário simples com *Nome*, *Email*, *Senha* e *CPF*. Após completar os campos, o botão **“Criar Conta”** confirma o registro e permite que o usuário passe a acessar o sistema normalmente.

## 🔹 Análise Hierárquica de Tarefas (HTA)

<img width="1427" height="386" alt="htaDeatro-Copy of Page-1 drawio" src="https://github.com/user-attachments/assets/fe8a00e3-553b-4d31-bfd6-14c7ddedecf7" />

| Objetivos / Operações | Problemas Identificados | Recomendações / Ações |
|------------------------|-------------------------|------------------------|
| **0. Criar conta na plataforma** 1>2>3>4 | **Input:** entrada na tela “Cadastro”.<br> **Feedback:** formulário preenchido e retorno visual de confirmação.<br> **Plano:** acessar tela → preencher dados → enviar → receber confirmação. | Criar fluxo claro e objetivo, evitando ambiguidades entre cadastro e login. |
| **1. Acessar tela de cadastro** | Problema: durante o teste, houve confusão sobre onde clicar caso o usuário já tivesse conta ou não tivesse. | Incluir link visível **“Já tenho conta”** para alternar entre as telas. |
| **2. Preencher informações obrigatórias** 2.1>2.2>2.3>2.4 | Problema: campos podem não indicar obrigatoriedade ou formato esperado. | Inserir placeholders explicativos e validação em tempo real. |
| **2.1 Inserir nome** | Dúvida sobre nome completo ou abreviado. | Sugerir: “Digite seu nome completo”. |
| **2.2 Inserir email** | Email inválido pode impedir o cadastro sem aviso claro. | Validar formato e mostrar mensagem de erro. |
| **2.3 Criar senha** | Usuário pode inserir senha fraca ou esquecê-la. | Barra de força da senha e requisitos mínimos. |
| **2.4 Inserir CPF** | Erros de digitação são comuns. | Aplicar máscara automática (000.000.000-00). |
| **3. Confirmar criação da conta** | Pode ser clicado sem todos os campos preenchidos. | Ativar botão apenas após validações completas. |
| **4. Redirecionamento a tela inicial do sistema** | - | - |

## 🔹GOMS

### **GOAL 0:** Criar conta na plataforma XAI4MED

---

### GOAL 1: Acessar a tela de cadastro

**METHOD 1.A:** Acessar cadastro pela tela inicial  
*(SEL.RULE: o usuário chega pela primeira vez ao sistema e deseja criar uma conta)*

- **OP.1.A.1:** clicar em “Criar Conta” na tela inicial  
- **OP.1.A.2:** aguardar carregamento da tela de cadastro  

**METHOD 1.B:** Acessar cadastro vindo da tela de login  
*(SEL.RULE: o usuário entrou na tela de login mas ainda não possui conta)*  

- **OP.1.B.1:** clicar no link “Criar uma conta”  
- **OP.1.B.2:** aguardar carregamento da tela de cadastro  

---

### GOAL 2: Preencher informações 

- **OP.2.A.1:** clicar no campo “Nome”  
- **OP.2.A.2:** digitar o nome completo  
- **OP.2.A.3:** clicar no campo “Email”  
- **OP.2.A.4:** digitar o email no formato válido  
- **OP.2.A.5:** clicar no campo “Senha”  
- **OP.2.A.6:** criar a senha seguindo os requisitos mínimos  
- **OP.2.A.7:** clicar no campo “CPF”  
- **OP.2.A.8:** digitar o CPF completo  

---

### GOAL 3: Confirmar criação da conta

**METHOD 3.A:** Enviar formulário com todos os campos válidos  
*(SEL.RULE: todos os campos estão preenchidos corretamente)*  

- **OP.3.A.1:** verificar visualmente se todos os campos estão completos  
- **OP.3.A.2:** clicar no botão “Criar Conta”  
- **OP.3.A.3:** aguardar validação dos dados em tempo real  

**METHOD 3.B:** Corrigir erros de validação  
*(SEL.RULE: algum campo apresenta erro ou formato inválido)*  

- **OP.3.B.1:** identificar campo destacado com erro  
- **OP.3.B.2:** corrigir o conteúdo do campo informado  
- **OP.3.B.3:** reenviar clicando novamente em “Criar Conta”  

---

### GOAL 4: Receber confirmação do cadastro

**METHOD 4.A:** Confirmação com redirecionamento automático  
*(SEL.RULE: cadastro realizado com sucesso)*  

- **OP.4.A.1:** ler mensagem “Cadastro realizado com sucesso”  
- **OP.4.A.2:** aguardar redirecionamento para a tela inicial do sistema

**METHOD 4.B:** Retornar manualmente ao login  
*(SEL.RULE: usuário prefere clicar ao invés de aguardar)*  

- **OP.4.B.1:** clicar no botão/link “Ir para Login”  
- **OP.4.B.2:** aguardar carregamento da tela inicial do sistema 

---

## 🔹CTT

<img width="1234" height="441" alt="Untitled Diagram drawio (1)" src="https://github.com/user-attachments/assets/ad87a292-912a-46e2-86f0-300176779bb5" />

# Realizar Login na Plataforma

Ao acessar a área de autenticação do XAI4MED, o usuário que já possui conta é direcionado para a tela de **Entrar**, onde deve informar *Email* e *Senha*. Após preencher os campos, o botão **“Entrar”** confirma o acesso e abre o sistema, permitindo que o usuário continue o fluxo de trabalho normalmente.

## 🔹 Análise Hierárquica de Tarefas (HTA)

<img width="695" height="280" alt="htaDeatro-Copy of Copy of Page-1 drawio" src="https://github.com/user-attachments/assets/edd9ffe7-2cf3-4877-917d-81943f002a7f" />

| Objetivos / Operações | Problemas Identificados | Recomendações / Ações |
|------------------------|-------------------------|------------------------|
| **0. Realizar login na plataforma** 1>2>3 | **Input:** entrada na tela “Entrar”.<br> **Feedback:** campos preenchidos e transição para a tela seguinte.<br> **Plano:** acessar tela → preencher dados → confirmar login. | Fluxo deve ser simples, direto e sem distrações. |
| **1. Acessar tela de login** | Usuário pode se confundir caso não veja opção para criar conta. | Incluir link visível **“Criar conta”** para alternar entre as telas. |
| **2. Preencher credenciais** 2.1>2.2 | Problema: email ou senha podem ser inválidos sem aviso claro. | Exibir mensagens específicas de erro. |
| **2.1 Inserir email** | Formato inválido pode causar falha silenciosa. | Validar e informar formato correto. |
| **2.2 Inserir senha** | Senha incorreta é comum e pode gerar frustração. | Mostrar aviso direto: “Senha incorreta”. |
| **3. Confirmar login** | Botão pode ser clicado sem preenchimento obrigatório. | Habilitar **“Entrar”** apenas após ambos os campos preenchidos. |

---

## 🔹GOMS

### **GOAL 0:** Realizar login na plataforma XAI4MED

---

### GOAL 1: Acessar a tela de login

**METHOD 1.A:** Acessar via URL direta  
*(SEL.RULE: usuário já conhece o sistema e acessa diretamente pelo endereço web)*

- **OP.1.A.1:** digitar a URL da página de login no navegador  
- **OP.1.A.2:** aguardar carregamento da tela de login

**METHOD 1.B:** Acessar a partir da tela de cadastro  
*(SEL.RULE: usuário abriu a tela de cadastro, mas percebe que já possui conta)*

- **OP.1.B.1:** clicar no link “Já tenho conta” ou “Ir para Login”  
- **OP.1.B.2:** aguardar carregamento da tela de login

---

### GOAL 2: Preencher credenciais

- **OP.2.A.1:** clicar no campo “Email”  
- **OP.2.A.2:** digitar o email registrado  
- **OP.2.A.3:** clicar no campo “Senha”  
- **OP.2.A.4:** digitar a senha

---

### GOAL 3: Confirmar login e tratar resposta do sistema

**METHOD 3.A:** Login bem-sucedido  
*(SEL.RULE: credenciais corretas foram inseridas)*

- **OP.3.A.1:** revisar rapidamente email e senha  
- **OP.3.A.2:** clicar no botão “Entrar”  
- **OP.3.A.3:** aguardar resposta do servidor  
- **OP.3.A.4:** ao receber confirmação, avançar automaticamente para a página principal do sistema

**METHOD 3.B:** Corrigir erro de autenticação  
*(SEL.RULE: credenciais inválidas ou formato incorreto)*

- **OP.3.B.1:** clicar em “Entrar”  
- **OP.3.B.2:** ler mensagem “Email ou senha inválidos”  
- **OP.3.B.3:** identificar qual campo está incorreto  
- **OP.3.B.4:** clicar no campo com erro  
- **OP.3.B.5:** corrigir email ou senha  
- **OP.3.B.6:** reenviar clicando novamente em “Entrar”

---

## 🔹CTT

<img width="1234" height="441" alt="Untitled Diagram drawio (1)" src="https://github.com/user-attachments/assets/ad87a292-912a-46e2-86f0-300176779bb5" />
