Na segunda aula prática do bootcamp da DIO, aprendi a realizar simulações de ataques ransomware e de keylogger.

No ataque ransomware, criamos um script que criptografava as informações de dois arquivos .txt e solicitava um resgate para receber a chave para a vítima conseguir descriptografar os arquivos atingidos. Aprendemos a atacar e a descriptografar com os scripts criados. 

No ataque keylogger, criamos um script que "roubava" e salvava em um arquivo .txt toda e qualquer tipo de interação que a vítima digitava em seu teclado, independente da página, seja um bloco de notas, um arquivo no vscode, whatsapp, e-mail, navegador, etc. Criamos um script que pudéssemos acompanhar se o ataque foi efetivo e outro em que, mudando a extensão, ficava "invisível" à vítima. Também realizamos o segundo passo, que, além de roubar e salvar as informações, criamos um script em que, a cada 60 segundos, era enviado ao e-mail da vítima, um e-mail com todas as informações em que o mesmo digitava, em tempo real. Para o cenário do e-mail, por motivos de segurança, foi criado uma nova conta de e-mail somente para realização dos testes.

Em ambas simulações, utilizamos o VSCode e o python como base para a prática.

Essa aula nos deixou a lição de que, se não tomarmos os devidos cuidados, podemos ter qualquer dado ou informações vazadas e ainda termos o prejuízo financeiro, se o atacante achar o conteúdo valioso e, ainda sim, mesmo recebendo o resgate, pode ocorrer de não ser devolvido o que lhe foi tomado.