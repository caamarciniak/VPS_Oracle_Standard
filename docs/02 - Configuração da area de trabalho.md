## Acesso

`chmod 400 chave.key`  
`ssh -i chave.key ubuntu@ip`

## Instalação e configuração da área de trabalho
```
# instalação
sudo apt update
sudo apt install xfce4 xfce4-goodies xrdp -y
```
```
# inicialização
echo xfce4-session > ~/.xsession
sudo systemctl restart xrdp
```

## Configuração do acesso remoto
```
# definir a senha: sudo passwd ubuntu
``` 
```
# liberar a porta no ubuntu
sudo iptables -I INPUT -p tcp --dport 3389 -j ACCEPT
sudo netfilter-persistent save
```
- Liberar a porta no painel da oracle: instancia -> subnet -> security -> default list -> security rules -> add ingress rules:
Source CIDR: 0.0.0.0/0; IP Protocol: TCP; Source Port Range: (Deixe em branco); Destination Port Range: 3389

## Acessar
- Acessar o remmina, clicar em +
- inserir IP, usar RDP
