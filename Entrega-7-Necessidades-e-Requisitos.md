## 🧠 1) Identificação de Necessidades dos Usuários e Requisitos de IHC

### 🔹 Que dados coletar?

Para o desenvolvimento do sistema XAI4MED, é essencial coletar dados que permitam compreender o perfil e as necessidades dos usuários, garantindo uma interação adequada com a ferramenta. Informações como **idade** e **grau de instrução acadêmico** ajudam a estimar o nível de familiaridade com tecnologias digitais e o tipo de raciocínio esperado durante o uso do sistema. Também devem ser obtidos **feedbacks sobre experiências anteriores com sistemas semelhantes**, identificando pontos positivos, dificuldades e expectativas. Além disso, é importante mapear **restrições técnicas**, como **hardware**, **resolução de tela** e **velocidade de internet**, assim como o **nível de entendimento sobre Inteligência Artificial Explicável (XAI)**, verificando se o usuário compreende as explicações fornecidas pela máquina sem confundi-las com o diagnóstico clínico.  

Esses dados permitem adaptar a interface e o fluxo do sistema ao contexto real de uso, tornando-o mais acessível, intuitivo e confiável. Também é necessário avaliar as **tarefas e objetivos principais do usuário** dentro da aplicação, além da **gravidade dos erros** que podem ocorrer se o sistema for utilizado de forma inadequada, prevendo medidas de prevenção e instruções claras. Por fim, a coleta dessas informações pode indicar a necessidade de **treinamentos práticos** ou até **simulações com protótipos em papel**, a fim de garantir que os usuários compreendam corretamente o propósito e o funcionamento da ferramenta.


---

### 🔹 De quem coletar?
A coleta de dados para o desenvolvimento do sistema **XAI4MED** deve envolver tanto os **usuários finais** quanto os **stakeholders** diretamente interessados na adoção e validação da ferramenta. Entre os usuários finais, destacam-se **médicos radiologistas**, como **Marcos Boteiro**, profissionais com ampla experiência na interpretação de radiografias e que utilizarão o sistema como apoio ao diagnóstico. A coleta com esse público é essencial para compreender suas necessidades práticas, preferências de visualização, limitações no uso de tecnologias médicas e o nível de confiança em sistemas baseados em inteligência artificial. Esses usuários fornecem percepções valiosas sobre como o sistema deve apresentar as explicações visuais, quais formatos geram maior clareza e quais elementos podem interferir no fluxo de trabalho clínico.  

Além dos usuários finais, é importante coletar dados de **gestores e tomadores de decisão**, como **Augusto Carrara**, que representam o público responsável por avaliar a viabilidade técnica, ética e operacional da ferramenta em ambiente hospitalar. Esses **stakeholders** fornecem informações sobre critérios de adoção tecnológica, custos, integração com sistemas existentes e aceitação institucional.


---

## ⚖️ 2) Aspectos Éticos

Sim, o projeto **deve considerar aspectos éticos**, pois envolve o uso de **imagens médicas** e **interação com profissionais da saúde**.

De acordo com os princípios da **Resolução nº 196/96 do Conselho Nacional de Saúde**, os principais pontos éticos aplicáveis são:

- **Princípio da autonomia:** participação voluntária, com consentimento livre e esclarecido de todos os profissionais consultados.  
- **Princípio da beneficência:** garantir que o sistema gere benefícios ao fornecer explicações visuais claras, sem riscos clínicos.  
- **Princípio da não maleficência:** assegurar que os resultados não sejam utilizados para fins diagnósticos reais sem supervisão médica, evitando interpretações incorretas.  
- **Princípio da justiça e equidade:** assegurar que os dados utilizados sejam públicos (como os do *Kaggle Chest X-Ray Dataset*) e anonimizados, sem expor pacientes.  

Além disso, o projeto respeita a **privacidade e confidencialidade** dos dados, não coleta informações pessoais dos usuários e mantém o propósito estritamente acadêmico, voltado à pesquisa e ensino.

---

