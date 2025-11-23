## Violações das heurísticas de Nielsen (1994)

| Nº | Heurística e Descrição | Grau de Severidade | Observação | Tela |
| :--: | :---- | :----: | :---- | :---- |
| **1** | **Visibilidade do status do sistema:** O sistema deve sempre manter os usuários informados sobre o que está acontecendo através de feedback apropriado, em um tempo razoável. | 2 | Ao clicar no botão Criar Conta, não há confirmação instantânea, animação de carregamento ou mensagem clara. A navegação só avança, mas sem informar o que ocorreu. | <img width="100%" src="https://github.com/user-attachments/assets/3e21531a-f661-40dc-a710-0ff857f2bcff" /> |
| **2** | **Compatibilidade entre sistema e mundo real:** O sistema deve utilizar a linguagem do usuário, com palavras, frases e conceitos familiares para ele, ao invés de termos específicos de sistemas. Seguir convenções do mundo real, fazendo com que a informação apareça em uma ordem lógica e natural. |  |  |
| **3** | **Controle e liberdade para o usuário:** Estão relacionados à situação em que os usuários frequentemente escolhem as funções do sistema por engano e então necessitam de "uma saída de emergência" claramente definida para sair do estado não desejado sem ter que percorrer um longo diálogo. É necessário suporte a undo e redo. | 4 | Sem a opção de recuperação de senha, o usuário fica preso caso cometa um erro comum: esquecer a senha. Ele não possui uma “saída de emergência” para corrigir esse estado indesejado, sendo impedido de continuar usando o sistema sem criar uma nova conta. | <img width="100%" src="https://github.com/user-attachments/assets/71aee107-957a-4a73-a4fc-1c8933e4b87d" /> |
| **4** | **Consistência e padrões:** Referem-se ao fato de que os usuários não deveriam ter acesso a diferentes situações, palavras ou ações representando a mesma coisa. A interface deve ter convenções não-ambíguas. | 1 | O botão “Enviar” não é crítico, mas sua função fica pouco clara porque o rótulo remete aos termos enquanto a ação efetiva é enviar a radiografia.Seria bom renomear para algo como “Confirmar envio da imagem” e detalhar a ação. | <img width="100%" src="https://github.com/user-attachments/assets/2a980220-cf1b-4307-b443-3d4f6082ebfe" />  |
| **5** | **Prevenção de erros:** Os erros são as principais fontes de frustração, ineficiência e ineficácia durante a utilização do sistema. | 3 | A ausência de confirmação de senha no cadastro reduz a segurança e aumenta o risco de erro de digitação, tornando possível que o usuário crie uma senha diferente da pretendida sem perceber. | <img width="100%" src="https://github.com/user-attachments/assets/3e21531a-f661-40dc-a710-0ff857f2bcff" /> |
| **6** | **Reconhecimento em lugar de lembrança:** Tornar objetos, ações e opções visíveis e coerentes. O usuário não deve ter que lembrar informações de uma parte do diálogo para outra. Instruções para o uso do sistema devem estar visíveis ou facilmente acessíveis. |  |  |
| **7** | **Flexibilidade e eficiência de uso:** A ineficiência nas tarefas pode reduzir a eficácia do usuário e causar frustração. O sistema deve ser adequado tanto para usuários inexperientes quanto para usuários experientes. |  |  |
| **8** | **Projeto minimalista e estético:** Os diálogos não devem conter informações irrelevantes ou raramente necessárias. Cada unidade extra de informação compete com informações relevantes e diminui sua visibilidade relativa. |  |  |
| **9** | **Ajudar usuários a reconhecer, diagnosticar e recuperar erros:** Mensagens de erro devem ser expressas em linguagem natural (sem códigos), indicando precisamente o erro e sugerindo uma solução. |  |  |
| **10** | **Ajuda e documentação:** Mesmo que seja melhor que o sistema possa ser usado sem documentação, pode ser necessário fornecer ajuda e documentação. Devem ser fáceis de encontrar, centradas na tarefa, listar passos concretos e não serem extensas. A ajuda deve estar acessível e online. | 2 | Não existe um guia rápido ou documentação do sistema, o que pode causar dúvidas durante o uso. | - |

| Grau de severidade | Tipo          | Descrição                                             |
|--------------------|---------------|--------------------------------------------------------|
| 0                  | Sem importância | Não afeta a operação da interface                      |
| 1                  | Cosmético       | Não há necessidade imediata de solução                 |
| 2                  | Simples         | Problema de baixa prioridade (pode ser reparado)       |
| 3                  | Grave           | Problema de alta prioridade (deve ser reparado)        |
| 4                  | Catastrófico    | Muito grave, deve ser reparado de qualquer forma.      |

## Adequação às Boas Práticas de Nielsen

### **Prevenção de erros**

O fluxo de upload seguido pela tela “Confirmar envio” funciona como um mecanismo de dupla verificação, reduzindo drasticamente a chance de enviar exames incorretos. O botão de remover a imagem, com ícone de X bem posicionado, destaca claramente o caminho para cancelar ou trocar o arquivo antes de continuar, evitando retrabalho e falhas que poderiam comprometer a análise posterior.

<img width="100%" src="https://github.com/user-attachments/assets/13c2295d-25dd-471d-87a3-aa9a9bbd4730" />
