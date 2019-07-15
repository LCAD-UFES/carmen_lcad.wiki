**(seções abaixo apenas para serem feitas na IARA)**

Para funcionar o raid:
```
sudo apt-get install dmraid
```

Para que o GPS e o XSENS sejam configurados automaticamente ao serem conectados às portas USB, copie o seguinte arquivo do diretório data do Carmen para sua máquina:
```
 cd $CARMEN_HOME/data
 sudo cp 99-usb-serial.rules /etc/udev/rules.d/
```
### Ajustes na rede para o GPS Trimble 

Para conectar o novo GPS Trimble é necessário uma conexão com a Internet dentro da IARA. Optamos por usar um iPhone com conexão 3G.

Para o iPhone funcionar no Ubuntu 12.04 é necessário um tanto de coisas... Perdemos o histórico mas dá para achar na Internet (Google iPhone 4S ubuntu 12.04 mount). Precisa instalar uns pacotes (apt-get install ...). Se você tiver sucesso, vai ser possível usar o iPhone como Personal Hotspot, ou seja, usar a Internet de dentro da IARA.

Feito isso, é necessário criar um Gateway da máquina que tem acesso a Internet (car01) para uma subrede da IARA (192.168.0.0 - a subrede de Carro Network). Para isso (ver página de referência em https://help.ubuntu.com/community/Internet/ConnectionSharing (Gateway set up)), considerando o iPhone em eth2 e a subrede da IARA em eth1:
```
  sudo iptables -A FORWARD -o eth2 -i eth1 -s 192.168.0.0/24 -m conntrack --ctstate NEW -j ACCEPT
  sudo iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
  sudo iptables -t nat -F POSTROUTING
  sudo iptables -t nat -A POSTROUTING -o eth2 -j MASQUERADE
  sudo iptables-save | sudo tee /etc/iptables.sav
```

Os comandos acima criam um NAT do iPhone para a subrede da IARA. Em seguida, é necessário editar o /etc/rc.local e adicionar a linha abaixo antes de "exit 0":
```
  iptables-restore < /etc/iptables.sav
```

É necessário ainda:
```
  sudo sh -c "echo 1 > /proc/sys/net/ipv4/ip_forward"
```
Para tornar isso permanente, inclua as linhas abaixo em /etc/sysctl.conf:
```
  net.ipv4.ip_forward=1
  net.ipv4.conf.default.forwarding=1
  net.ipv4.conf.all.forwarding=1
```
No Network Manager, tem que setar "Use this connection only for resources on its network" (Network Manager->IPv4 Settings->Routes) em todas as redes cabeadas exceto a do iPhone.

### Ajustes acesso Raspberry

Para permitir rodar comandos remotamente no Raspberry Pi siga os passos descritos:
(substitua o IP sugerido pelo IP dos Raspberrys (fazer esse processo para cada um))
- Se você ainda não tem uma chave pública no computador que vai acessar o Pi, execute os comando abaixo 
  para gera-la em ~/.ssh/id_rsa.pub (verifique se você já tem o arquivo para não gera-lo de novo)
```
  cd
  ssh-keygen -t rsa
```
- Copie a chave pública do computador que vai acessar o Pi para o Pi com os comando abaixo
```
 cd
 ssh pi@192.168.0.14 mkdir -p .ssh
 cat .ssh/id_rsa.pub | ssh pi@192.168.0.14 'cat >> .ssh/authorized_keys'
```
- Teste se funcionou com o comando abaixo
```
 ssh pi@192.168.0.14 'ls'
```
Pronto!

### Ajustes para o Raspberry do volante (apenas se estiver reinstalando o RaspBerry do volante. Nao eh necessario ao reinstalar o HD da IARA)

**Prevenir que entre em modo de espera, proteção de tela ou desabilite o monitor**
 
Fonte: https://raspberrypi.stackexchange.com/questions/752/how-do-i-prevent-the-screen-from-going-blank

Testado no Raspbian jessey

Only if the files don't exist install (It was not necessary):
 ```
   apt-get install x11-xserver-utils
```
Edit the files:
```
 /etc/xdg/lxsession/LXDE/autostart
 /etc/xdg/lxsession/LXDE-pi/autostart
 ~/.config/lxprofile/LXDE-pi/autostart
```
Append these lines:
```
  @xset s noblank
  @xset s off
  @xset -dpms
```
Possibly also comment out the line that says @xscreensaver -no-splash, so the complete file should look something like this:
```
  @lxpanel --profile LXDE
  @pcmanfm --desktop --profile LXDE
  # @xscreensaver -no-splash

  @xset s noblank
  @xset s off
  @xset -dpms
```
Maybe also exist the line @point-rpi, DONT DELETE and DONT ADD in the others files!

Also edit /etc/kbd/config and make sure these values are set as follows (however I believe this is only for when the lightweight desktop (LXDE) is not running (i.e. the pi is still in text / terminal mode):
```
  BLANK_TIME=0
  BLANK_DPMS=off
  POWERDOWN_TIME=0
```
I believe that the /etc/xdg/lxsession/LXDE/autostart may be the sort of system-wide version of ~/.xinitrc but someone else probably knows the nuances better.
