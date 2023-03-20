
## Como Instalar:

Siga os comandos abaixo:

 1. No terminal, adicione a chave do repositório para baixá-lo:` wget -O - https://repo.jellyfin.org/ubuntu/jellyfin_team.gpg.key | sudo apt-key add -`
 2. Adicionar ao repositório: `echo "deb [arch=$( dpkg --print-architecture )] https://repo.jellyfin.org/ubuntu $( lsb_release -c -s ) main" | sudo tee /etc/apt/sources.list.d/jellyfin.list`
 3. Atualizar o Sistema: sudo apt update
 4. Baixar: `sudo apt install jellyfin`
 5. Inicializar o serviço: `sudo systemctl start jellyfin`
 6. Para verificar se está tudo ok: `sudo systemctl status jellyfin`

## Para acessar com a interface gráfica: 

Acesse: http://localhost:8096 ou substitua a palavra localhost pelo iP: http://192.168.3.101:8096/ <br>

O serviço roda na porta: **8096**

## Para baixar vídeos no Servidor:

Instalar o **yt-dlp** com o comando: `sudo pip3 install yt-dlp` <br>
Para baixar basta informar o comando com a url ao lado. Exemplo: <br>
`yt-dlp https://www.youtube.com/watch?v=Zwleny5Fh2k`

## Como Usar:

É preciso acessar o servidor via putty <https://www.putty.org/> para criar os diretórios que serão as playlists. Por exemplo:

 - Impressoras
 - Sistemas
 - Treinamentos
Para isso, basta criar os diretórios com o comando: **mkdir nome_da_pasta**
Após isso, basta baixar todos os vídeos com o **yt-dlp**

Por fim, acesse o Jellyfin via IP, no navegador web, e no Menu procure por Administração e em seguida Painel. Aqui, você encontra o Menu Bibliotecas, onde você poderá criar os diretórios na interface gráfica e informar o local das pastas que contém os arquivos que deseja liberar para acesso.
