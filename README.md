# Fichário TEME 2027

Fichário digital de anotações em folhas A4. Este repositório tem só o programa: as anotações ficam no banco de dados, e a chave de acesso não está escrita em lugar nenhum daqui.

## Como usar
- **Abrir:** use sempre o seu link completo, com a chave depois do `#`. Salve-o nos favoritos. Sem a chave aparece "Link incompleto ou inválido".
- **Começar:** toque em **Nova área** e depois em **Nova anotação**.
- **Renomear:** toque no ✎ ao lado do nome.
- **Excluir:** toque no ✕. O item vai para a **Lixeira** e só some de vez se você mandar.
- **Salvar:** é automático, cerca de 3 segundos depois que você para de digitar. O botão **Salvar** grava na hora. Só feche quando aparecer "Salvo às...".
- **Sem internet:** com o fichário já aberto, pode continuar escrevendo. O texto fica no aparelho e é enviado quando a internet voltar. Não dá para abrir o fichário do zero sem internet.
- **Dois aparelhos na mesma anotação:** se os dois mudarem o texto, as duas versões são guardadas e você é avisado.
- **Atalhos** (Ctrl no Windows, Cmd no iPad): B negrito, I itálico, U sublinhado, S salvar, Z desfazer, Shift+Z refazer. Tab cria recuo e Shift+Tab tira.
- **Letra** muda o tamanho do texto. **Folha** muda só o tamanho do papel na tela.

Não anote dados que identifiquem pacientes: quem tiver o link lê tudo.

## Cópia de segurança
Na barra lateral, toque em **Baixar cópia de segurança** e guarde o arquivo. Ele contém o fichário inteiro, com a lixeira, e pode ser lido por quem o tiver. Faça isso uma vez por semana.

## Restaurar uma cópia
1. Toque em **Restaurar cópia** e escolha o arquivo.
2. Confira o que ele contém.
3. O fichário baixa uma cópia do estado atual. Confira se ela apareceu nos downloads.
4. Confirme. A cópia toma o lugar de tudo o que estava no fichário.

## Trocar a chave, se o link vazar
Quem tem o link pode ler e apagar tudo, então faça logo:
1. Abra o fichário e baixe uma cópia de segurança.
2. Peça ao Claude Code uma **chave nova** e a **regra nova** do banco.
3. Entre em console.firebase.google.com, abra o projeto, depois Firestore, aba **Regras**. Apague tudo, cole a regra nova e clique em **Publicar**. O link antigo para de funcionar em cerca de um minuto.
4. Abra o fichário com a chave nova no fim do endereço. Ele aparece vazio.
5. Toque em **Restaurar cópia** e escolha o arquivo do passo 1.
6. Confira as anotações e troque os favoritos no PC e no iPad.
7. No Firebase, aba **Dados**, sobra a pasta com as anotações da chave antiga. Ninguém mais consegue abri-la pelo link; peça ajuda ao Claude Code para apagá-la sem tocar na nova.
