PROJETO SERVIDOR NGINX

***
DESCRIÇÃO

O projeto visa criar um ambiente Linux no Windows utilizando o Windows Subsistema for Linux (WSL) com o Ubuntu. O objetivo é configurar um servidor Nginx nesse ambiente e implementar um script para monitorar o status do serviço a cada 5 minutos. 
***


1º Habilitar o WSL

Abra o PowerShell como administrador. Você pode fazer isso clicando com o botão direito no menu e selecionando "Windows PowerShell (Admin)". Em seguida, execute o seguinte comando para habilitar o WSL: 

![Captura de tela 2024-10-31 172902](https://github.com/user-attachments/assets/46179162-b39a-41e6-8dab-3fdd4910937e)

Esse comando instalará todos os componentes necessários e a distribuição padrão do Linux (geralmente Ubuntu), após a instalação, reinicie seu computador para que as alterações tenham efeito.
***

2º Instale e Configure o Ubunto

Acesse a Microsoft Store e compre por “Ubuntu”. Selecione a versão desejada e clique em "Instalar". 

Após a instalação, inicie o Ubuntu no menu Iniciar. Na primeira execução, você será solicitado a criar um usuário e uma senha.

Execute o seguinte comando para garantir que o sistema esteja atualizado:

![Captura de tela 2024-10-31 174959](https://github.com/user-attachments/assets/52a93257-d024-4fdc-a31f-021c2456345b)

***


3º Instalação do servidor NGINX

Para instalar o servidor NGINX, siga o passo a passo abaixo:

![Captura de tela 2024-10-31 175744](https://github.com/user-attachments/assets/64a760a0-4b1e-499b-a105-b71a53d00980)

***
4º Criar script de monitoramento 

Primeiro vamos criar um diretório, no entanto use o comando:
 
![Captura de tela 2024-10-31 180806](https://github.com/user-attachments/assets/9ac808eb-dad8-4fc6-9742-04880f78eab7)

Navegue até o diretório que foi acabado de criar usando o comando:

![Captura de tela 2024-10-31 181100](https://github.com/user-attachments/assets/2f5d48b1-bac9-4f3b-957a-60157c39719e)

Agora vamos criar um arquivo.sh para poder rodar o script dentro dele, para criar esse arquivo usamos o comando:

![Captura de tela 2024-10-31 181441](https://github.com/user-attachments/assets/2c76d074-8c0b-4ed7-a121-e59c914c65cd)

Após criar o arquivo vamos edita-lo usando o nano ou vi com o seguinte comando:
  
![Captura de tela 2024-10-31 181806](https://github.com/user-attachments/assets/2b028bae-5116-4394-a7a6-dea9d00e69d0)

Dentro do editor de texto insira os seguintes comandos:

![Captura de tela 2024-10-31 182133](https://github.com/user-attachments/assets/76b04119-7279-4ace-bde2-b3a3e1427882)

Após digitar os comandos acima para sair e salvar aperte a tecla "esc" e em seguida digite esse comando ":wq" e aperte "enter" 