## Violações das heurísticas de Nielsen (1994)

| Nº | Heurística e Descrição | Grau de Severidade | Observação | Tela |
| :--: | :---- | :----: | :---- | :---- |
| **1** | **Visibilidade do status do sistema:** O sistema deve sempre manter os usuários informados sobre o que está acontecendo através de feedback apropriado, em um tempo razoável. | 2 | Ao clicar no botão Acessar, não há confirmação instantânea, animação de carregamento ou mensagem clara. A navegação só avança, mas sem informar o que ocorreu. | <img width="100%" src="https://github.com/user-attachments/assets/71aee107-957a-4a73-a4fc-1c8933e4b87d" /> |
| **2** | **Compatibilidade entre sistema e mundo real:** O sistema deve utilizar a linguagem do usuário, com palavras, frases e conceitos familiares para ele, ao invés de termos específicos de sistemas. Seguir convenções do mundo real, fazendo com que a informação apareça em uma ordem lógica e natural. |  |  |
| **3** | **Controle e liberdade para o usuário:** Estão relacionados à situação em que os usuários frequentemente escolhem as funções do sistema por engano e então necessitam de "uma saída de emergência" claramente definida para sair do estado não desejado sem ter que percorrer um longo diálogo. É necessário suporte a undo e redo. | 4 | A ausência de um mecanismo para recuperar a senha deixa o usuário sem alternativas caso ele simplesmente a esqueça. Nesse cenário, não existe um caminho direto para reverter o problema, o que o coloca em um beco sem saída e o impede de acessar sua conta. Como consequência, ele acaba forçado a criar um novo cadastro para continuar utilizando o sistema. | <img width="100%" src="https://github.com/user-attachments/assets/71aee107-957a-4a73-a4fc-1c8933e4b87d" /> |
| **4** | **Consistência e padrões:** Referem-se ao fato de que os usuários não deveriam ter acesso a diferentes situações, palavras ou ações representando a mesma coisa. A interface deve ter convenções não-ambíguas. | 2 | O botão que aciona a geração do texto descritivo não se destaca visualmente como um botão interativo, o que pode gerar dúvida sobre sua função e reduzir seu uso ou passar desapercebido. | <img width="100%" alt="9" src="https://github.com/user-attachments/assets/53cfb6c8-11f3-458b-9360-276046069c9d" /> |
| **5** | **Prevenção de erros:** Os erros são as principais fontes de frustração, ineficiência e ineficácia durante a utilização do sistema. |  |  |
| **6** | **Reconhecimento em lugar de lembrança:** Tornar objetos, ações e opções visíveis e coerentes. O usuário não deve ter que lembrar informações de uma parte do diálogo para outra. Instruções para o uso do sistema devem estar visíveis ou facilmente acessíveis. |  |  |
| **7** | **Flexibilidade e eficiência de uso:** A ineficiência nas tarefas pode reduzir a eficácia do usuário e causar frustração. O sistema deve ser adequado tanto para usuários inexperientes quanto para usuários experientes. |  |  |
| **8** | **Projeto minimalista e estético:** Os diálogos não devem conter informações irrelevantes ou raramente necessárias. Cada unidade extra de informação compete com informações relevantes e diminui sua visibilidade relativa. |  |  |
| **9** | **Ajudar usuários a reconhecer, diagnosticar e recuperar erros:** Mensagens de erro devem ser expressas em linguagem natural (sem códigos), indicando precisamente o erro e sugerindo uma solução. |  |  |
| **10** | **Ajuda e documentação:** Mesmo que seja melhor que o sistema possa ser usado sem documentação, pode ser necessário fornecer ajuda e documentação. Devem ser fáceis de encontrar, centradas na tarefa, listar passos concretos e não serem extensas. A ajuda deve estar acessível e online. |  |  |

| Grau de severidade | Tipo          | Descrição                                             |
|--------------------|---------------|--------------------------------------------------------|
| 0                  | Sem importância | Não afeta a operação da interface                      |
| 1                  | Cosmético       | Não há necessidade imediata de solução                 |
| 2                  | Simples         | Problema de baixa prioridade (pode ser reparado)       |
| 3                  | Grave           | Problema de alta prioridade (deve ser reparado)        |
| 4                  | Catastrófico    | Muito grave, deve ser reparado de qualquer forma.      |


## Adequação às Boas Práticas de Nielsen

### **Visibilidade do status do sistema**

A tela de processamento do XAI4MED aplica de forma adequada a heurística de Visibilidade do Status do Sistema ao informar claramente ao usuário que a imagem está sendo tratada, combinando um indicador visual de carregamento com a mensagem textual “Finalizando redimensionamento da imagem...”. Esse tipo de feedback, amplamente consolidado em interfaces modernas, reduz incertezas e evita que o usuário interprete o período de espera como falha ou travamento, fornecendo contexto imediato sobre o estágio atual da operação.

<img width="100%" src="https://github.com/user-attachments/assets/9b56a77c-4789-4eff-a6fe-e5017e46e069" />





