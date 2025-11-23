# Design Centrado na Comunicação ✏️  

# **Nome do Cenário:** Criar Conta na Plataforma

| tópico > subtópico (diálogo) | falas e signos |
| :---- | :---- |
| Ir ao login| U: Já tenho conta. Como faço login? <br><br>D: É só clicar em **“Fazer login”** <br><br>U: Cliquei. <br><br>D: Pronto! Você foi direcionado para a **tela de login**. |
| Criar Conta | U: Quero criar uma nova conta para acessar o XAI4MED. <br><br>D: Certo! Você está na **tela de criação de conta**. Preencha os campos obrigatórios para continuar. |
| > Preencher informações pessoais | D: Comece informando seu **nome completo** no primeiro campo. <br><br>U: Ok, acabei de digitar meu nome. <br><br>D: Agora digite o seu **email**. <br><br>U: Certo, email digitado. <br><br>D: Agora crie uma **senha**. Você pode clicar no **ícone de olho** para visualizar a senha enquanto digita. <br><br>U: Ok, senha criada. <br><br>D: Por fim, informe seu **CPF** no último campo. <br><br>U: Preenchi tudo. |
| > Confirmar criação da conta | D: Muito bem! Agora clique no botão **“Criar Conta”** para finalizar seu cadastro. <br><br>U: Cliquei em “Criar Conta”. <br><br>D: Tudo certo! Sua conta foi criada com sucesso. Você será direcionado automaticamente para a **tela inicial do sistema**.<br><br> U: Ok, estou vendo a página inicial. |
---

# **Nome do Cenário:** Realizar Login na Plataforma

| tópico > subtópico (diálogo) | falas e signos |
| :---- | :---- |
| Ir ao cadastro | U: Não tenho conta ainda. Como faço? <br><br>D: É só clicar em **“Criar cadastro”**. <br><br>U: Cliquei. <br><br>D: Pronto! Você foi direcionado para a **tela de criação de conta**. |
| Realizar Login | U: Quero acessar o sistema. <br><br>D: Certo! Você está na **tela de login**. |
| > Preencher credenciais | D: Primeiro, clique no campo **“Digite seu email”** e insira o endereço cadastrado. <br><br>U: Email inserido. <br><br>D: Agora clique no campo **“Digite sua senha”**. Você pode usar o **ícone de olho** para visualizar sua senha. <br><br>U: Senha digitada. |
| > Acessar sistema | D: Ótimo! Clique no botão **“Acessar”** para entrar na plataforma. <br><br>U: Cliquei no botão. <br><br>D: Validando as informações... |
| > Erro ou sucesso no login | D: Login realizado com sucesso! Você será direcionado para a página inicial do sistema. <br><br>U: Tudo certo. <br><br><br>**OU (em caso de erro):** <br><br>D: O email ou a senha estão incorretos. <br><br>D: Por favor, revise suas informações ou clique em **“Esqueci minha senha”**, caso necessário. |


# Esquema Conceitual de Signos 👁️  

| **Tela Inicial – Acessar Sistema (A)** |  |  |  |  |  |  |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| **Signo** | **Origem** | **Observações** | **Tipo de conteúdo** | **Restrição sobre conteúdo** | **Valor default** | **Prevenção e Recuperação** |
| título | Aplicação | Representa a identidade visual do sistema, centralizado e em destaque. | texto | Não interativo. | Exibido ao iniciar o sistema. | - |
| botão “ACESSAR” | Convencionais | Botão clicável que inicia o uso do sistema, levando à tela de upload. | Botão (texto + área clicável) | Deve estar funcional e visível. | Ativo | - |
| ícone “Deslogar/Sair” | Convencionais | Ícone clicável que desloga o usuário atual do sistema do sistema, levando-o à tela de login novamente. | Ícone clicável | Deve estar funcional e visível. | Ativo | - |

| **Upload da Radiografia (U) - Processo de envio da imagem pelo usuário** |  |  |  |  |  |  |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| **Signo** | **Origem** | **Observações** | **Tipo de conteúdo** | **Restrição sobre conteúdo** | **Valor default** | **Prevenção e Recuperação** |
| título | Aplicação | Título da página: Faça o Upload da Radiografia | Texto | - | Ativo |-|
| área reservada | Convencionais | Zona destacada na tela com ícone e instrução "Arraste a imagem aqui". | Área interativa + ícone + texto | Aceita apenas imagens JPG/PNG. / Não pode ser nulo. | Vazia | PP + PA: orienta e limita formatos de arquivos, impossibilitando envio quando inválidos. |
| selecionar arquivo | Convencionais | Alternativa para abrir o explorador de arquivos do dispositivo. | Botão (texto) | Aceita apenas imagens JPG/PNG. / Não pode ser nulo. | Disponível | PP: fornece opção de clique através do botão. |
| pré-visualização da radiografia | Aplicação | Exibe a imagem após anexação. | Imagem | Visível somente após seleção do usuário. | Oculta | PA: confirma arquivo anexado corretamente. |
| política e termos de uso | Aplicação | Texto e normas explicativas sobre o uso do sitema e como os dados são tratados. | Texto | - | Início do texto | PA: Exige rolamento até ultima linha do texto para liberar checkbox de aceite. |
| aceite dos termos | Convencionais | Confirma a leitura e o aceite dos termos. | Checkbox | - | Desmarcado | PA: impede aceite sem leitura dos termos. |
| enviar | Aplicação | Faz o envio da imagem ao sistema. | Botão | Ativação de clique condicional (leitura dos termos + aceite). | Inativo | PA + AL: garante aceite dos termos e confirma intenção. |
| ícone "X" | Convencionais| Faz o descarte da imagem pré-enviada. | ícone/botão | - | - | AL: confirma intenção. |

| **Processar Imagem Enviada (P) – Etapa de processamento da radiografia enviada** |  |  |  |  |  |  |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| **Signo** | **Origem** | **Observações** | **Tipo de conteúdo** | **Restrição sobre conteúdo** | **Valor default** | **Prevenção e Recuperação** |
| Processando imagem | Aplicação | Indica que o sistema recebeu a imagem e iniciou o processamento. | Texto | - | - | - |
| Indicador de carregamento | Convencionais | Ícone animado que mostra andamento da análise. | Ícone animado / spin giratório | - | 0% | - |
| Status | Aplicação | Exibe o estágio de análise do modelo IA, mantendo usuário informado sobre a etapa atual. | Texto | - | - | - |

| **Resultados da Análise (R) – Etapa de exibição e interpretação dos resultados dados pelo sistema** |  |  |  |  |  |  |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| **Signo** | **Origem** | **Observações** | **Tipo de conteúdo** | **Restrição sobre conteúdo** | **Valor default** | **Prevenção e Recuperação** |
| classificação | Aplicação | Exibe o diagnóstico automatizado e a probabilidade calculada. | Texto | - | - | - |
| radiografia original | Aplicação | Exibe a imagem enviada pelo usuário, acompanhada pelo título "Original". | Imagem + texto | - | - | - |
| mapa de calor explicativo | Aplicação | Exibe a imagem gerada pelo sistema, acompanhada pelo título "Grad-CAM" | Imagem + texto  | - | | - | | - |
| descrição textual | Aplicação | Permite ao usuário visualizar a descrição explicativa das regiões destacadas (legenda). | Botão | - | - | - |
| ícone de home | Aplicação | Localizado no canto superior esquerdo da tela de resultados. Representa o retorno à tela inicial do sistema. | Ícone interativo | - | Ativo | - |

