# Realizar Análise da Radiografia

Após clicar no botão **Acessar**, o usuário é direcionado para a tela de upload, onde pode selecionar e enviar a imagem radiográfica. O sistema processa automaticamente o arquivo e retorna o resultado de forma clara e interpretável: duas imagens são exibidas lado a lado, sendo a radiografia original e o respectivo mapa de calor gerado pela IA. Abaixo das imagens, é apresentada uma legenda textual em linguagem simples, que explica as cores do mapa de calor e descreve a probabilidade associada à classificação (Normal ou Pneumonia).
## 🔹Análise Hierárquica de Tarefas (HTA)

<img width="1066" height="370" alt="HTA drawio (1)" src="https://github.com/user-attachments/assets/9557fbfa-06a4-462c-9fab-30cf7ce6e2fb" />

| Objetivos / Operações | Problemas | Recomendações/Ações |
|------------------------|-----------|---------------|
| **0. Realizar análise da radiografia** 1>2>3 | **Input:** clique no botão **Acessar** da landing page. <br> **Feedback:** resultado exibido com imagens lado a lado, classificação e legenda textual. <br> **Plano:** coletar radiografia → processar imagem → exibir resultados. | Garantir fluxo simples e direto para o usuário. |
| **1. Coletar radiografia do usuário** 1>2>3 | Problema: usuário pode enviar formato incorreto ou inválido. | Validar extensão (JPEG/PNG), tamanho e avisar claramente. |
| **1.1 Upload da imagem** | Problema: botão de upload pode não ser percebido. | Usar ícone + texto **“Enviar Radiografia”** em destaque. |
| **1.2 Confirmar imagem para envio** | Problema: usuário pode selecionar arquivo errado. | Mostrar nome/miniatura do arquivo antes do envio. |
| **1.3 Confirmar leitura e aceite dos termos de uso** | Problema: usuário pode aceitar sem ler. | Destacar os pontos críticos dos termos antes da confirmação. |
| **2. Processar imagem enviada pelo usuário** | Problema: demora pode dar impressão de erro. | Mostrar barra de progresso ou mensagem **“Analisando imagem…”**. |
| **3. Exibir resultados da análise** (1+2)/3 | Problema: sem legenda textual, mapa de calor pode ser mal interpretado. | Exibir explicação em linguagem simples. |
| **3.1 Exibir comparação das imagens (original + mapa de calor lado a lado)** | Problema: comparação pode confundir sem títulos. | Inserir rótulos: **“Imagem Original”** e **“Mapa de Calor (Explicação)”**. |
| **3.2 Mostrar resultados da classificação (Normal/Pneumonia + %)** | Problema: percentual pode ser interpretado como certeza absoluta. | Inserir aviso: **“valor estimado pelo sistema, apenas apoio ao diagnóstico”**. |
| **3.3 Exibir texto descritivo da análise (legenda)** | Problema: texto pode dar informações imprecisas. | Elaborar texto descritivo de como interpretar a imagem, evitando termos médicos e induções ao erro. |

## 🔹GOMS

### **GOAL 0:** Realizar análise de radiografia

---

### GOAL 1: Coletar radiografia do usuário  

**METHOD 1.A:** Upload da manual                        
*(SEL.RULE: o usuário prefere selecionar uma imagem do dispositivo manualmente)*  

- **OP.1.A.1:** clicar no botão/campo de upload  
- **OP.1.A.2:** selecionar o arquivo da radiografia no explorador do dispositivo  
- **OP.1.A.3:** confirmar o envio da imagem  
- **OP.1.A.4:** marcar aceite dos termos de uso  
- **OP.1.A.5:** verificar se a imagem foi anexada corretamente 

**METHOD 1.B:** Upload arrastar e soltar                  
*(SEL.RULE: o usuário prefere usar drag & drop)*  

- **OP.1.A.1:** abrir o explorador de arquivos do dispositivo  
- **OP.1.A.2:** arrastar o arquivo da radiografia para o campo de upload
- **OP.1.A.3:** confirmar o envio da imagem  
- **OP.1.A.4:** marcar aceite dos termos de uso  
- **OP.1.A.5:** verificar se a imagem foi anexada corretamente  

---

### GOAL 2: Processar imagem enviada pelo usuário  

- **OP.2.A.1:** sistema recebe a imagem  
- **OP.2.A.2:** IA aplica classificação (Normal / Pneumonia)  
- **OP.2.A.3:** IA gera mapa de calor explicativo (XAI)  
- **OP.2.A.4:** sistema prepara saída para exibição  

---

### GOAL 3: Exibir resultados da análise  

**METHOD 3.A:** Apresentação visual                    
*(SEL.RULE: usuário quer ver a comparação das imagens e o resultado sem texto explicativo)*  

- **OP.3.A.1:** exibir radiografia original e mapa de calor lado a lado  
- **OP.3.A.2:** mostrar resultado da classificação (Normal/Pneumonia + %) 

**METHOD 3.B:** Apresentação visual + textual  
*(SEL.RULE: usuário quer ver a comparação das imagens e o resultado com texto explicativo)*  

- **OP.3.A.1:** exibir radiografia original e mapa de calor lado a lado  
- **OP.3.A.2:** mostrar resultado da classificação (Normal/Pneumonia + %)  
- **OP.3.A.3:** exibir legenda textual explicando cores e probabilidade em linguagem simples  

---

## 🔹CTT

<img width="1234" height="441" alt="Untitled Diagram drawio (1)" src="https://github.com/user-attachments/assets/ad87a292-912a-46e2-86f0-300176779bb5" />
