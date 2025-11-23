# Planejamento DECIDE aplicado ao XAI4MED

| Letra | Significado | DECIDE aplicado ao XAI4MED |
| :---- | :---- | :---- |
| **D – Determinar os objetivos da avaliação** | O que queremos descobrir com esta avaliação? | Avaliar a qualidade de uso e a comunicabilidade do XAI4MED nas telas e fluxos críticos: **Login**, **Cadastro**, **Upload da radiografia**, **Processamento** e **Visualização de resultados (mapa de calor + texto explicativo)**. Objetivos específicos: (1) verificar se os médicos conseguem executar as tarefas essenciais sem dúvida; (2) medir se as explicações visuais/textuais são compreendidas e úteis para a tomada de decisão clínica; (3) avaliar impacto no fluxo de trabalho (tempo por exame, retrabalho); (4) checar conformidade de privacidade/consentimento e aceitabilidade ética. |
| **E – Explorar as perguntas de investigação** | Quais perguntas guiarão o estudo? | • Os usuários (radiologistas/técnicos) identificam claramente onde enviar a radiografia e como obter a explicação visual? <br>• As mensagens de erro e feedback são compreensíveis (ex.: imagem inválida, formato errado, processamento falhou)? <br>• O mapa de calor e o texto explicativo ajudam a avaliar a confiabilidade do diagnóstico automatizado? <br>• Em que condições o usuário desconfia da IA e como registra discordância? <br>• Quanto tempo o fluxo completo (upload → resultado interpretable) toma, comparado ao processo sem XAI4MED? <br>• O uso do sistema respeita LGPD e políticas locais de privacidade (consentimento explícito; processamento temporário)? |
| **C – Escolher os métodos de avaliação** | Quais métodos atenderão às perguntas e objetivos? | *MÉTODOS PROPOSTOS:* <br>• **Testes com usuários (radiologistas)**: tarefas guiadas (criar conta se necessário, upload, confirmar envio, visualizar mapa de calor, gerar texto, registrar discordância). Medidas: sucesso na tarefa, tempo, número de hesitações/erros, verbalizações. <br>• **Avaliação heurística** (especialistas de IHC): inspecionar telas de Cadastro/Login, Upload, Resultados com base em heurísticas de Nielsen e princípios de comunicabilidade.
| **I – Identificar o passo a passo prático** | Como organizar e executar a avaliação (roteiro detalhado)? | **Planejamento e preparação:** <br>1. Definir escopo e tarefas (Login/Cadastro → Upload → Enviar → Acompanhar processamento → Ver resultado → Gerar texto → Registrar decisão). <br>2. Preparar protótipos/versão teste do XAI4MED de alta fidelidade). <br>3. Elaborar roteiros de tarefas e cenários clínicos (ex.: caso suspeito de pneumonia. <br>4. Produzir materiais: termo de consentimento, questionário, checklists de observação, formulários de registro de erros. <br>5. Recrutar participantes: 6–12 radiologistas/técnicos + 2–3 especialistas IHC para avaliação heurística. <br>**Execução:** <br>- Sessão individual: ambientação → pré-teste → executar tarefas enquanto pensa-alto → observador registra eventos, tempo e comentários → pós-teste (percepção de confiança, utilidade, sugestões). <br>**Coleta:** gravação de telas, anotações, tempos, taxa de sucesso, perguntas abertas. |
| **D – Decidir sobre questões éticas** | Quais cuidados éticos e legais adotar? | • **Privacidade e proteção de dados (LGPD):** assegurar que imagens médicas usadas em testes sejam devidamente anonimizadas; preferir radiografias sintéticas ou desidentificadas; registrar e limitar o armazenamento; processamentos temporários. <br>• **Consentimento informado:** TCLE informado e assinado (explicitar que senhas reais não serão solicitadas nem gravadas). <br>• **Risco e desconforto:** evitar expor participantes a situações que possam gerar constrangimento (não avaliar competência clínica). <br>• **Uso de dados clínicos reais:** obter autorizações institucionais; usar apenas para fins de avaliação com controles rigorosos. <br>• **Transparência com participantes:** explicar objetivo da avaliação, anonimato e uso dos resultados. |
| **E – Avaliar, interpretar e produzir resultados** | Como analisar e relatar os achados? | Os dados provenientes da avaliação heurística e dos testes com usuários serão organizados e interpretados em conjunto. A análise buscará identificar os principais problemas de usabilidade, navegabilidade e comunicação presentes nas telas de Login, Cadastro e envio da radiografia, além de verificar se os usuários conseguem se apropriar adequadamente do sistema e integrá-lo ao seu fluxo de trabalho. A partir disso, serão consolidadas evidências sobre dificuldades, rupturas, eficiência do uso e clareza dos feedbacks apresentados pelo XAI4MED, orientando recomendações gerais de melhoria da interface e do processo de interação. |

# Lista de Instrumentos

## TERMO DE CONSENTIMENTO LIVRE E ESCLARECIDO  
**Pesquisa:** “Avaliação de Usabilidade do Sistema XAI4MED”

Prezado(a) participante,

Você está sendo convidado(a) a participar de uma pesquisa que investiga a usabilidade e a qualidade da interação no sistema **XAI4MED**, uma plataforma web voltada ao apoio ao diagnóstico de radiografias por meio de explicações visuais e textuais geradas por inteligência artificial. O objetivo da pesquisa é identificar problemas de usabilidade, avaliar a clareza da interface e compreender a experiência dos usuários durante o uso das funcionalidades principais, como cadastro, login, envio de radiografias e interpretação dos resultados fornecidos pelo sistema.

Sua participação é voluntária e você pode desistir a qualquer momento, sem qualquer prejuízo.

---

## 1) Procedimentos

Durante esta pesquisa, você utilizará o sistema XAI4MED em um ambiente controlado de avaliação. A atividade poderá incluir:

1. Execução de tarefas no sistema (ex.: criar conta, realizar login, enviar uma radiografia para análise e visualizar os resultados).
2. Participação em entrevista e/ou resposta a questionário sobre sua experiência.
3. Permissão para que seus dados de interação (comentários, dificuldades, tempo nas tarefas, cliques, erros e percepções gerais) sejam analisados exclusivamente para fins acadêmicos.

Nenhuma informação pessoal sensível será utilizada na análise dos resultados. Todos os dados coletados serão anonimizados antes da consolidação e divulgação científica.

---

## 2) Tratamento de possíveis riscos e desconfortos

Serão tomadas todas as medidas necessárias para garantir sua privacidade e anonimato.  
Este estudo não envolve riscos físicos ou psicológicos significativos.  
O único possível desconforto é relacionado ao uso do sistema durante o teste (ex.: dificuldade com a interface, dúvidas sobre tarefas ou limitações técnicas), mas você poderá interromper a atividade a qualquer momento.

Os dados coletados serão utilizados **exclusivamente para fins de pesquisa em Interação Humano-Computador** e não terão qualquer vínculo com avaliação de desempenho profissional.

---

## 3) Benefícios e Custos

A pesquisa poderá oferecer os seguintes benefícios:

- Contribuição para melhorias na interface e na experiência de uso do XAI4MED.  
- Aprendizado sobre princípios de usabilidade e sobre o funcionamento de sistemas de apoio ao diagnóstico baseados em IA.  
- Contribuição acadêmica para estudos nas áreas de IHC e saúde digital.

Você **não terá custos** nem receberá qualquer pagamento pela participação.

---

## 4) Confidencialidade da Pesquisa

Todas as informações coletadas serão tratadas de forma confidencial.  
Seu nome, instituição ou qualquer dado que permita identificação **não serão divulgados** em relatórios, publicações ou apresentações, salvo autorização explícita.

Os dados serão utilizados apenas para fins desta pesquisa.

---

## 5) Participação

Sua participação é muito importante, mas totalmente voluntária.  
Você tem o direito de:

- Não participar;  
- Interromper sua participação a qualquer momento;  
- Solicitar esclarecimentos sempre que desejar;  
- Solicitar a exclusão dos seus dados.

Para qualquer dúvida, você poderá entrar em contato com os responsáveis pela pesquisa:

**Pesquisador:**  
Nome: *Enzo Pacheco Porfirio*  
Email: *eporfirio@fei.edu.br*

---

## 6) Declaração de Consentimento

Declaro que li (ou que alguém leu para mim) todas as informações descritas neste Termo de Consentimento Livre e Esclarecido.  
Fui informado(a) sobre os objetivos, procedimentos, riscos e benefícios da pesquisa, e todas as minhas dúvidas foram esclarecidas.

Confirmo que recebi uma cópia deste termo e que participo da pesquisa por livre e espontânea vontade, podendo desistir a qualquer momento sem qualquer penalidade.

---

**Local e Data:** _______________________________________________

**Participante**  
Nome: _______________________________________  
Assinatura: ___________________________________

**Pesquisador(a)**  
Nome: _______________________________________  
Assinatura: ___________________________________

---

## Questionário

📎 **Instrumento de coleta:** [Questionário Google Forms – XAI4MED](https://forms.gle/rkE6w2w43yUeR2f8A)

## Tabela de Observação

| Tarefa | Módulo | Objetivo | Start (Início) | Stop (Fim) | Observações e Erros de Uso |
| :---- | :---- | :---- | :---- | :---- | :---- |
| **T1** | Cadastro | Criar uma conta para acessar o sistema XAI4MED | Abrir a página**“Criar Conta”** | Conta criada e usuário direcionado para a tela inicial |  |
| **T2** | Login | Acessar a plataforma com email e senha cadastrados | Abrir a página de login | Entrada liberada e acesso à tela inicial do sistema |  |
| **T3** | Upload da Radiografia | Enviar uma radiografia para análise | Acessar a tela inicial e clicar em **“Enviar Radiografia”** | Imagem anexada e confirmação do envio |  |
| **T4** | Processamento | Aguardar processamento e observar status | Usuário confirma envio e sistema inicia processamento | Sistema processa imagem e exibe resultados |  |
| **T5** | Visualização de Resultados | Ver a radiografia original, o mapa de calor e o texto explicativo | Processamento finalizado e tela de resultados carregada | Usuário compreende a classificação e, se quiser, acessa o texto explicativo |  |
| **T6** | Sair do Sistema | Encerrar sessão | Usuário clica no ícone de sair na tela inicial | Retorno à tela de login |  |

## Formulário de Heurística

📎 **Instrumento de avaliação heurística:** [Relatório de Heurística](../blob/main/RelatorioHeuristica.doc)
