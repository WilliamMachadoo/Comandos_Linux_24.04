# Comandos Linux
 
  - Criação de uma nova pasta na máquina física (Host)
    - Caminho C:\PastaCompartilhada_Vbox
  - Configuração da VM (Guest)
    - Acesso à guia denominada Pasta Compartilhada
    - Criação de uma referência com o caminho C:\PastaCompartilhada_Vbox para acessar esta pasta pela VM
  - Após ligar a VM:
    - Adicionando um novo usuário no grupo vboxsf: sudo adduser $USER vboxsf
    - VM Reiniciada: sudo reboot
    - Acesso ao diretório na VM que referencia a pasta criada na máquina física: C:\PastaCompartilhada_Vbox
    - Foi utilizado um comando para imprimir/gravar uma mensagem em um novo arquivo: cat ArquivoTesteHost.txt / echo "Este é um teste para verificar se o guest consegue gravar um arquivo em host" >arquivo_teste_guest
 
   - Testamos na máquina física se o novo arquivo criado estava lá
   - Criamos na máquina física um segundo arquivo
 
  - Novamente na VM:
      - Utilizando um comando de Leitura: cat
      - Utilizamos um aplicativo de editor de texto instalado por padrão no Ubuntu para abrir o arquivo e editá-lo: nano
      - Baixamos um segundo aplicativo de editor/código: sudo apt install vim
