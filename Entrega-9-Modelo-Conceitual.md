# Cenário Análise Problema ⚠️

| **Questões de Refinamento 🤔** | **Cenário Análise Problema após Refinamento 💎** |
|--------------------------------|--------------------------------------------------|
| 1. Qual é a principal utilidade de um diagnóstico fornecido por um sistema de inteligência artificial? *(objetivo)*<br><br>2. O sistema conseguiu atingir o resultado esperado? *(avaliação)*<br><br>3. Quais são os efeitos colaterais causados no médico pela utilização do sistema? *(ação)*<br><br>4. Em qual etapa do processo clínico o sistema de IA é inserido? *(planejamento)*<br><br>5. Há algum tipo de pressão que possa influenciar a análise realizada? *(ambiente)*<br><br>6. Como é o ambiente externo a esse cenário? *(ambiente)*<br><br>7. Quais são as principais dificuldades ou queixas relatadas pelo médico em relação ao uso do sistema? *(atores)*<br><br>8. Quem são os beneficiados diretos e indiretos com a utilização do sistema inteligente? *(atores)*<br><br>9. Em quais pontos do processo o resultado gerado pelo sistema poderia ser mais eficiente? *(avaliação)*<br><br>10. Quais as consequências caso o sistema apresente um erro de diagnóstico? *(avaliação)* | **Diagnóstico de Pneumonia com laudo automatizado duvidoso**<br><br>Durante um plantão rotineiro, Dr. Marcos Boteiro inicia mais uma tarde diante do seu monitor, entre laudos e radiografias de tórax. No corredor ao lado da sala, o ambiente é típico de um hospital em movimento: choro de crianças, macas indo e vindo, pacientes ansiosos aguardando atendimento. O zumbido contínuo do ar-condicionado preenche o fundo sonoro da sala [6].<br><br>Após horas de trabalho ininterrupto, já cansado e diante de um hospital cheio, com grande demanda de exames a analisar, ele recebe mais um exame [5]. Encaminhado pelo setor de Raios-X, trata-se de uma radiografia de João Ferreira, 56 anos, paciente com queixas leves e quadro aparentemente comum. Marcos examina a radiografia com a atenção de sempre — o mesmo olhar treinado que desenvolveu ao longo de mais de 15 anos de experiência. Nada de anormal salta aos olhos. Nenhum sinal clássico de pneumonia.<br><br>Como de praxe, o exame é automaticamente enviado ao sistema de inteligência artificial integrado recentemente ao setor de radiologia [4]. Após alguns segundos de processamento, o resultado aparece junto da imagem: **Diagnóstico: Positivo para pneumonia com confiança de 91,7%.** E nada mais além disso.<br><br>Diante da situação, Marcos se vê em um dilema: deve confiar em um sistema que não justifica seu diagnóstico [7]? E, em caso de erro, quem assumiria a responsabilidade [10]? Aquilo que deveria ser um suporte, um reforço à análise médica [1], transforma-se em incerteza. O número alto de confiança não tranquiliza. Pelo contrário, só aumenta o desconforto [3].<br><br>Após alguns minutos de reflexão, decide seguir a própria experiência. Desconsidera o resultado automático e registra seu parecer: **exame sem alterações significativas, paciente sem sinais evidentes de pneumonia** [2].<br><br>Em seguida, chama o paciente, João Ferreira, e lhe explica o resultado. Embora afirme que está tudo certo, sua voz carrega uma leve hesitação, deixando transparecer a confusão gerada pela divergência com a máquina [3][8]. |

# Cenário de Interação ⭐

**Diagnóstico de Pneumonia com auxílio do sistema XAI4MED**

Durante mais um plantão no hospital, Dr. Marcos Boteiro inicia a tarde em sua sala cercado de laudos, luz fria e o som constante do ar-condicionado [6]. No corredor, o ritmo continua intenso: pacientes chegando, técnicos se movimentando e notificações do sistema hospitalar piscando no monitor. Entre as radiografias do dia, uma nova imagem chama sua atenção — trata-se de João Ferreira, 56 anos, paciente com queixas leves e sem histórico grave [5].

Marcos abre o exame e, à primeira vista, não observa alterações significativas. Nenhum indício claro de pneumonia. Contudo, diferentemente de outras ocasiões, agora o hospital conta com o XAI4MED, um sistema inteligente que promete apoiar o diagnóstico por meio de explicações visuais e textuais compreensíveis [1].

Ele acessa a plataforma pelo navegador do computador e realiza o upload da radiografia. O sistema exibe imediatamente uma pré-visualização da imagem e solicita a confirmação do envio junto do aceite dos termos de uso e privacidade. Após clicar em “Confirmar”, a tela muda para um painel com a mensagem “Processando...”, acompanhada de um indicador circular que informa o andamento da análise [5].

Em poucos segundos, o resultado surge no monitor:

> “Diagnóstico: Pneumonia – 91,7% de probabilidade.”

Mas, ao contrário do antigo sistema que apenas apresentava o número, o XAI4MED agora fornece a explicação por trás da decisão. Marcos clica em “Ver análise detalhada” e observa duas imagens lado a lado — a radiografia original e um mapa de calor colorido, que deveria indicar as regiões pulmonares mais relevantes para o modelo [4].

Entretanto, algo chama sua atenção.
A mancha vermelha destacada pelo sistema não está sobre os pulmões, mas em uma borda escura da radiografia, fora da área anatômica do paciente. O modelo, por algum motivo, focou em uma região irrelevante, claramente um erro grosseiro de interpretação da IA.

Intrigado, Marcos aciona o botão “Gerar texto descritivo”, e o sistema exibe uma explicação simples:

> “O modelo identificou padrões compatíveis com pneumonia nas regiões destacadas em amarelo e vermelho.”

Marcos lê atentamente e compara com a radiografia. Percebe que o texto repete a informação do modelo, mas a visualização explicável (Grad-CAM) permite entender que o foco da IA não faz sentido clínico. A interface, antes vista como um simples apoio, revela agora a limitação do modelo, tornando visível aquilo que antes era oculto [3].

A clareza dos mapas e o feedback visual do sistema ajudam o médico a descartar o diagnóstico incorreto, reforçando sua confiança na própria análise. Ele compreende que, embora a probabilidade informada seja alta, o raciocínio do modelo está equivocado.

Agora, com o suporte do XAI4MED, o médico revisita a imagem com ainda mais segurança. Decide manter seu parecer: exame sem alterações significativas, paciente sem sinais de pneumonia [7]. Mas, diferentemente de antes, não há hesitação — ele entende o erro do modelo e pode justificá-lo de forma técnica e transparente.

Ao atender João Ferreira, Marcos explica que o sistema indicou uma suspeita, mas que, ao revisar o resultado, verificou que a IA se confundiu com uma área externa ao pulmão. O paciente ouve com atenção e se sente mais tranquilo ao perceber a clareza do processo.

Marcos encerra o atendimento com a certeza de que o XAI4MED não substitui o julgamento clínico, mas o enriquece, permitindo compreender os erros da máquina e agir com responsabilidade.