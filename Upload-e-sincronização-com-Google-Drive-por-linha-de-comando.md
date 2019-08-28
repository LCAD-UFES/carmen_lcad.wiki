Esse procedimento é voltado para casos em que se queira fazer upload ou sincronização de pastas muito grandes para o Google Drive do LCAD, especialmente a partir de máquinas sem interface gráfica, como foi feito por exemplo com os logs existentes na máquina LCAD10.

### Habilitação da API do Google Drive

Obs: Esse procedimento já foi efetuado para a conta logs@lcad.inf.ufes.br. Se você tem acesso a essa conta, pule para a seção seguinte.

Para ter acesso a taxas de transferência para o drive com limites elevados, foi necessário ativar a API do Google Drive associada diretamente à conta do LCAD. 

### Obtenção das credenciais

Caso tenha acesso à conta logs@lcad.inf.ufes.br, siga esses passos para obter as credenciais do projeto já criado.

Acesse [console.developers.google.com](https://console.developers.google.com) e faça login com a conta.  Clique em "Selecione um projeto" no canto superior esquerdo e escolha "Drive Uploader". Em seguida, no menu que estará à esquerda, clique em Credenciais. Clique no ícone mais à direita na tela seguinte, que diz "Fazer o download do JSON". Esse arquivo será necessário mais à frente.

### Instalação do Rclone

Caso ainda não esteja instalado, instalar na máquina o Rclone com o seguinte comando:
```
curl https://rclone.org/install.sh | sudo bash
```
Em seguida, para a configuração inicial:
```
rclone config
```
Preencha as opções seguintes como abaixo:
```
No remotes found - make a new one
n) New remote
s) Set configuration password
q) Quit config
n/s/q> n
name> *escolha o nome que quiser (exemplo "logs-drive")*
Storage> drive
client_id> *obtido do arquivo JSON*
client_secret> *obtido do arquivo JSON*
scope> 1
root_folder_id>
service_account_file>
Edit advanced config? (y/n)
y) Yes
n) No
y/n> n
Remote config
Use auto config?
 * Say Y if not sure
 * Say N if you are working on a remote or headless machine
y) Yes
n) No
y/n> n
Enter verification code> *acesse o link fornecido em algum browser, faça login na conta onde está ativada a API e insira aqui o código recebido*
Configure this as a team drive?
y) Yes
n) No
y/n> n
y) Yes this is OK
e) Edit this remote
d) Delete this remote
y/e/d> y
e) Edit existing remote
n) New remote
d) Delete remote
r) Rename remote
c) Copy remote
s) Set configuration password
q) Quit config
e/n/d/r/c/s/q> q
```

### Utilização

A função que se pretende dar a essa ferramenta se resume em boa parte a um só comando. 
```
rclone sync source:path dest:path [flags]
```
"dest" se refere ao nome dado ao remote na configuração inicial. Caso o caminho "dest:path" fornecido seja uma pasta que não existe no drive, será criada uma pasta com aquele nome. Se for uma pasta já existente, ela será sincronizada com a local (útil caso tenham ocorrido modificações ou se o upload inicial tiver sido interrompido).

Exemplo de uso:
```
rclone sync /dados/all_logs logs-drive:all_logs --progress
```

