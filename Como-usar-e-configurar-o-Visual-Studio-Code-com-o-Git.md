* Baixar e instalar o git, se não já tiver feito: https://git-scm.com/download/win
* Baixar e instalar o git-lfs, se não já tiver feito: https://git-lfs.github.com/
* Baixar e instalar o Visual Studio Code: https://code.visualstudio.com/
* Abrir o Visual Studio Code e clicar no botão "Extensions" (ou Ctrl+Shift+X)
* Instalar as seguintes extensões:
    * Unity Tools
    * C#
    * Git Lens
    * Git History
    * (Opcional) Debugger for Unity
    * (Opcional) eppz!
    * (Opcional) C# FixFormat
* Fechar o Code.
* Ir no menu "Edit>Preferences...>External Tools" do Unity, e mudar o External Script Editor para o executável do Visual Studio Code (.exe) que está na pasta que você o instalou.
* Abrir um script qualquer pelo Unity, o Visual Studio Code vai criar uma solução.
* Tudo pronto. Provavelmente o Code vai pedir suas credenciais do GitHub alguma hora.

### Dicas
* Para configurar o editor a gosto, ir em Edit>Preferences>Settings, clicar em "edit" na opção que quiser mudar e salvar.
* O C# tem um bug no VS Code travando o intellisense/auto-complete, para corrigir ir em Edit>Preferences>Settings, procurar omnisharp.projectLoadTimeout, mudar de 60 para 1200 e reiniciar o VS Code.
* Aperte Ctrl+P para abrir um arquivo do projeto.

## Trabalhando com o Git
O VS Code é totalmente integrado com o Unity e o Git. Aqui tem um overview: https://code.visualstudio.com/docs/editor/versioncontrol#_git-support

Se você tá começando a tralhar com controle de versão agora:
* Abra o Visual Studio Code.
* Aperte Ctrl+Shift+P, digite "clone" e aperte enter. Se der algum erro, espere um pouco e tente novamente.
* O Code vai pedir que entre com a url do repo ( https://github.com/EngSoft-Grupo2/gatopreto.git )
* Aperte enter para confirmar e escolher uma pasta para baixar o projeto.
* O projeto vai ser clonado nessa pasta.
* Clique em "Open Repository"
* Abra qualquer arquivo que aparecer e espere até que apareça um botão azul "master" e outros controles no canto inferior esquerdo da janela.
* Tudo pronto.

### Dicas
* Para fazer commits é só ir no menu "Source Control", digitar a mensagem e clicar no "V".
* Para sincronizar a branch local com o repositório remoto (fazer pull e push) é só clicar na "rodinha" ao lado do nome da branch
* Para fazer checkout (mudar de branch), é só clicar onde está o "master" e selecionar a branch que quiser. Nós estamos usando a master somente após terminar sprints, portanto prefira usar a branch "develop" para trabalhar.
* Qualquer conflito de merge é só me avisar (Bruno) que a gente tenta corrigir. Para evitar conflitos, evite mudar a estrutura das pastas e metadados e procure trabalhar sempre em Scenes diferentes (duplique a Scene que quiser, se necessário), para que as mudanças sejam integradas manualmente eventualmente.