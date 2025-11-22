## 1. Descrição do Fluxo de Interação

Após a ativação da funcionalidade de **Acessar**, o usuário é direcionado para a interface de submissão, onde pode carregar a imagem radiográfica. O sistema inicia o processamento do arquivo e apresenta o resultado de forma clara e acessível: duas visualizações são dispostas lado a lado, sendo a radiografia original e o mapa de calor gerado pela IA (eXplainable AI - XAI). Complementarmente, uma descrição textual concisa é fornecida abaixo das imagens, detalhando a interpretação das cores do mapa de calor e a probabilidade associada à classificação final (Padrão Normal ou Pneumonia).

---

## 2. Análise Hierárquica de Tarefas (HTA)

<img width="1598" height="550" alt="image" src="https://github.com/user-attachments/assets/f308f8ec-3666-4f8b-85f8-301b1e2a8d35" />

| Objetivo / Operação | Cenário de Risco | Estratégia de Mitigação |
| :--- | :--- | :--- |
| **0. Executar a avaliação da radiografia** (Plano: 1 → 2 → 3) | **Entrada:** Acionamento do botão de acesso na página inicial. <br> **Saída:** Exibição do resultado com imagens comparativas, diagnóstico e texto explicativo. | Assegurar uma jornada do usuário fluida e intuitiva. |
| **1. Obter a imagem radiográfica do usuário** (Plano: 1.1 → 1.2 → 1.3) | Risco: Submissão de arquivo em formato ou dimensão inadequada. | Implementar validação rigorosa de extensão (ex: JPEG/PNG) e tamanho, com mensagens de erro explícitas. |
| **1.1 Carregamento do arquivo** | Risco: O elemento de carregamento pode não ser facilmente identificável. | Utilizar um ícone visualmente proeminente e o rótulo **"Carregar Radiografia"** em destaque. |
| **1.2 Confirmação da imagem selecionada** | Risco: O usuário pode selecionar o arquivo incorreto. | Apresentar o nome do arquivo ou uma miniatura de pré-visualização antes da confirmação final. |
| **1.3 Aceite dos termos de serviço** | Risco: O usuário pode concordar sem plena ciência das condições. | Realçar os pontos cruciais dos termos de uso antes de solicitar a confirmação. |
| **2. Processamento da imagem submetida** | Risco: Longa espera pode gerar percepção de falha no sistema. | Exibir um indicador de progresso ou a mensagem **"Processando Imagem..."** durante a análise. |
| **3. Apresentação dos resultados da avaliação** (Plano: (3.1 + 3.2) → 3.3) | Risco: O mapa de calor pode ser mal interpretado sem contexto. | Incluir uma explicação textual em linguagem acessível. |
| **3.1 Exibição comparativa (Original vs. Mapa de Calor)** | Risco: Confusão na identificação das imagens. | Adicionar legendas claras: **"Imagem de Entrada"** e **"Visualização Explicativa (XAI)"**. |
| **3.2 Divulgação do diagnóstico (Normal/Pneumonia + Probabilidade)** | Risco: O percentual ser entendido como certeza absoluta. | Incluir uma nota de advertência: **"Este é um valor preditivo do sistema, destinado apenas a suporte diagnóstico."** |
| **3.3 Inclusão da descrição textual (Legenda)** | Risco: O texto pode conter informações ambíguas ou imprecisas. | Elaborar um texto que oriente a interpretação visual, evitando jargões médicos e induções a conclusões errôneas. |

---

## 3. GOMS

### META 0: Realizar a avaliação completa da radiografia

### META 1: Capturar a imagem radiográfica do usuário

**MÉTODO 1.A: Carregamento por Seleção Manual**
*(REGRA DE ESCOLHA: O usuário opta por selecionar o arquivo diretamente do explorador de arquivos do dispositivo.)*

- **OP.1.A.1:** Acionar o elemento de carregamento.
- **OP.1.A.2:** Localizar e selecionar o arquivo de imagem no sistema operacional.
- **OP.1.A.3:** Confirmar a submissão da imagem.
- **OP.1.A.4:** Assinalar a caixa de aceitação dos termos.
- **OP.1.A.5:** Verificar a correta anexação do arquivo.

**MÉTODO 1.B: Carregamento por Arrastar e Soltar (Drag & Drop)**
*(REGRA DE ESCOLHA: O usuário prefere a interface de arrastar e soltar para maior agilidade.)*

- **OP.1.B.1:** Abrir a janela do explorador de arquivos.
- **OP.1.B.2:** Arrastar o arquivo de imagem para a área designada.
- **OP.1.B.3:** Confirmar a submissão da imagem.
- **OP.1.B.4:** Assinalar a caixa de aceitação dos termos.
- **OP.1.B.5:** Verificar a correta anexação do arquivo.

### META 2: Executar o processamento da imagem submetida

- **OP.2.A.1:** O sistema recebe e valida o arquivo de imagem.
- **OP.2.A.2:** O modelo de IA aplica a classificação (Normal / Pneumonia).
- **OP.2.A.3:** O algoritmo de XAI gera o mapa de calor explicativo.
- **OP.2.A.4:** O sistema compila os dados para a interface de saída.

### META 3: Apresentar os resultados da avaliação

**MÉTODO 3.A: Visualização Padrão**
*(REGRA DE ESCOLHA: O usuário deseja apenas a visualização direta da comparação e do resultado primário.)*

- **OP.3.A.1:** Exibir a imagem original e o mapa de calor lado a lado.
- **OP.3.A.2:** Mostrar o resultado da classificação e o índice de probabilidade.

**MÉTODO 3.B: Visualização Completa (Visual e Textual)**
*(REGRA DE ESCOLHA: O usuário busca a visualização completa, incluindo o contexto explicativo.)*

- **OP.3.B.1:** Exibir a imagem original e o mapa de calor lado a lado.
- **OP.3.B.2:** Mostrar o resultado da classificação e o índice de probabilidade.
- **OP.3.B.3:** Apresentar a descrição textual que interpreta o mapa de calor e a probabilidade.

---

## 4. CTT (Concurrent Task Tree)
<img width="1841" height="721" alt="image" src="https://github.com/user-attachments/assets/8b457c53-4cbb-4649-bbe5-a56049daaf2a" />

