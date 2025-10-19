## 📌 Características da Plataforma

| Característica | Descrição |
| :---- | :---- |
| **Descrição do Software** | O sistema **XAI4MED** adota uma arquitetura cliente-servidor, na qual o **frontend**, desenvolvido em **HTML, CSS e JavaScript**, é responsável pela interface interativa e responsiva, enquanto o **backend**, em **Python (Flask)**, realiza o processamento das imagens e a comunicação com o modelo de Inteligência Artificial. O modelo, baseado na rede **VGG16**, executa a classificação das radiografias e gera explicações visuais interpretáveis. A comunicação entre as camadas ocorre via **API REST**, garantindo desempenho, modularidade e fácil integração com outros sistemas. |
| **Descrição do Hardware** | O sistema **XAI4MED** é executado em **plataforma web**, podendo ser acessado por **computadores, tablets ou smartphones** com navegador e conexão à internet, sem necessidade de hardware dedicado. |
| **Lista de Capacidades da Plataforma** | • Permite o **upload de radiografias de tórax** em formatos comuns (JPG, PNG).<br>• Executa **análise automática por IA**, classificando como *Normal* ou *Pneumonia*.<br>• Gera **mapas de calor explicativos (XAI)**, destacando regiões relevantes da imagem.<br>• Exibe **duas imagens lado a lado** (radiografia original e mapa de calor).<br>• Apresenta **texto descritivo interpretativo** em linguagem simples.<br>• Possui **interface responsiva**, acessível via navegador em computadores, tablets e smartphones.<br>• Oferece **feedback visual imediato** durante o carregamento e processamento.<br>• Mantém **baixo tempo de resposta**, adequado ao uso clínico. |
| **Lista de Restrições da Plataforma** | • Requer **conexão à internet**, pois o processamento é feito em servidor remoto.<br>• Aceita apenas **imagens em formato JPG/PNG**, não suportando DICOM completo.<br>• O sistema **não armazena dados** nem resultados localmente, garantindo privacidade.<br>• Atua apenas como **ferramenta de apoio diagnóstico**, não substituindo o julgamento clínico.<br>• O desempenho depende da **velocidade de rede** e da **capacidade do servidor**. |


## ⭐ Princípios Gerais do Projeto
  
| Nome | Descrição | Link |
| :----------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Lei Geral de Proteção de Dados (LGPD) – Lei n.º 13.709/2018 | A LGPD é a legislação brasileira que regulamenta o tratamento de dados pessoais no Brasil. É importante para o projeto porque estabelece regras sobre como os dados dos usuários devem ser coletados, armazenados, processados e protegidos, garantindo sua privacidade e segurança. | [https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm) |
| Lei n.º 10.098/2000 – Lei da Acessibilidade | Esta lei brasileira estabelece normas gerais e critérios básicos para a promoção da acessibilidade das pessoas com deficiência ou com mobilidade reduzida. É importante para o projeto porque define diretrizes para tornar produtos e serviços, incluindo interfaces de usuário, acessíveis a todos os usuários, independentemente de suas habilidades físicas ou cognitivas. | [https://www.planalto.gov.br/ccivil_03/leis/l10098.htm](https://www.planalto.gov.br/ccivil_03/leis/l10098.htm) |
| ABNT NBR ISO 9241 Ergonomia da interação humano-sistema | Esta série de normas brasileiras, baseadas nas normas ISO 9241, fornece diretrizes e orientações para o design centrado no usuário de sistemas interativos, incluindo a concepção de interfaces de usuário. A parte 210 aborda o processo de design centrado no humano, enquanto a parte 11 fornece orientações específicas sobre usabilidade. Essas normas são importantes para o projeto porque estabelecem princípios e métodos para garantir que a interface do usuário atenda às necessidades e expectativas dos usuários. | [https://www.inf.ufsc.br/~edla.ramos/ine5624/_Walter/Normas/Parte%2011/iso9241-11F2.pdf](https://www.inf.ufsc.br/~edla.ramos/ine5624/_Walter/Normas/Parte%2011/iso9241-11F2.pdf) |
| Código de Ética Médica – Resolução CFM nº 2.217/2018 | Estabelece princípios éticos para o exercício da medicina, incluindo normas relativas à pesquisa, confidencialidade, sigilo médico e responsabilidade profissional. | [https://portal.cfm.org.br/images/PDF/cem2019.pdf](https://portal.cfm.org.br/images/PDF/cem2019.pdf) |
| **Explainable AI in Radiology – Italian Society of Medical and Interventional Radiology (SIRM, 2023)** | Documento técnico-ético da Sociedade Italiana de Radiologia que estabelece diretrizes para a adoção segura da XAI em práticas clínicas. Destaca princípios de **transparência, interpretabilidade, justificabilidade, contestabilidade e consentimento informado**, além de recomendações sobre anonimização e responsabilidade compartilhada entre médicos e desenvolvedores. | [DOI: 10.1007/s11547-023-01634-5](https://doi.org/10.1007/s11547-023-01634-5) |
| **Clinical XAI Guidelines – Medical Image Analysis (Jin et al., 2023)** | Conjunto de diretrizes desenvolvidas com base em estudos clínicos e técnicos para orientar o design e a avaliação de sistemas XAI voltados à medicina. Define cinco critérios fundamentais: **compreensibilidade (Understandability)**, **relevância clínica**, **veracidade (Truthfulness)**, **plausibilidade informativa (Informative Plausibility)** e **eficiência computacional (Computational Efficiency)**. | [/www.sciencedirect.com/science/article/abs/pii/S1361841522003127](https://www.sciencedirect.com/science/article/abs/pii/S1361841522003127?via%3Dihub) |


## 🎯 Metas de Usabilidade

> Qualitativas

| Meta | Justificativa |
|------------------|---------------|
| **Fornecer explicações visuais claras e compreensíveis** | O mapa de calor deve ser intuitivo, com cores facilmente interpretáveis para que o usuário entenda rapidamente o raciocínio da IA. |
| **Manter linguagem não técnica** |As mensagens e textos exibidos devem evitar o uso de termos técnicos, garantindo que o conteúdo textual não transmita informações adicionais ou mais conclusivas do que a própria imagem. O texto deve ter caráter apenas descritivo, funcionando como uma legenda complementar à explicação visual. |
| **Garantir fluxo linear e previsível de navegação** | O usuário deve compreender facilmente o próximo passo — do upload até o resultado — sem se perder em menus ou etapas paralelas. |
| **Evitar sobrecarga cognitiva** | O layout deve ser limpo, com poucos elementos por tela, ícones autoexplicativos e ausência de distrações visuais que desviem o foco da análise da imagem. |
| **Oferecer feedback imediato após cada ação** | O sistema deve sempre confirmar o progresso (ex.: “imagem carregada”, “analisando...”, “resultado pronto”), transmitindo segurança e controle ao usuário. |
| **Garantir legibilidade e contraste adequados** | As imagens e textos devem manter alta visibilidade, independentemente da resolução ou luminosidade da tela, evitando confusão visual durante a interpretação. |
| **Minimizar a dependência de suporte ou treinamento** | O sistema deve ser autoexplicativo, permitindo que médicos e gestores o utilizem sem instruções adicionais, apenas pela clareza da interface. |
| **Permitir interpretação rápida do resultado** | A disposição lado a lado das imagens e a presença da legenda textual devem permitir que o diagnóstico assistido seja compreendido em poucos segundos. |

---

> Quantitativas

| Meta | Percentual | Justificativa |
|----------------------|-----------------|----------------|
| **Baixa Taxa de Erros (Effectiveness)** | **30%** | O sistema deve permitir que o usuário realize corretamente o upload da imagem, acompanhe o processamento e compreenda o resultado com explicação visual e textual sem erros de interpretação. A alta eficácia garante que o profissional consiga atingir seu objetivo diagnóstico de forma clara e confiável. |
| **Eficiência (Efficiency)** | **20%** | O tempo de execução das tarefas (upload, análise e visualização do resultado) deve ser rápido e fluido. A eficiência é essencial para médicos que trabalham sob pressão e precisam de resultados ágeis sem comprometer a clareza da interface. |
| **Satisfação Positiva (Satisfaction)** | **20%** | O sistema deve gerar uma experiência agradável, intuitiva e confiável, com layout limpo e linguagem compreensível. A satisfação influencia diretamente a adoção do XAI4MED no ambiente clínico. |
| **Aprendizado (Learnability)** | **15%** | O sistema deve ser facilmente compreendido já no primeiro uso, sem necessidade de treinamento formal. A curva de aprendizado curta permite que novos usuários se adaptem rapidamente ao fluxo de análise e leitura dos resultados. |
| **Memorabilidade (Memorability)** | **15%** | Após um período sem uso, o usuário deve conseguir relembrar como operar o sistema sem precisar de reorientação. Isso garante consistência no uso esporádico e reduz a dependência de suporte ou tutoriais. |




