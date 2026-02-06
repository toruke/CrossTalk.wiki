- Création d'une VM dans proxmox 2 (celui qui contient le datacenter).
- Installation de debian (par manque de temps sinon windows server est une bonne option afin de se connecter en RDP)
- installation de OpenSSH sur le debian, ouverture des ports et configuration d'une sécurité minimal
- redémarrer le service ssh : "systemctl restart ssh"

se connecter au vpn > aller dans le terminal de son pc et taper "ssh -L 8006:10.3.99.5:8006 test@10.3.99.253" et depuis la aller dans son navigateur et entrer "http://localhost:8006" pour accèder a l'interface graphique de proxmox

<img width="1908" height="676" alt="image" src="https://github.com/user-attachments/assets/ced652cb-97a7-4498-880d-1fa263fbd5ce" />


***

sinon, ce connecter en ssh au jump puis de la se connecter en ssh a l'hyperviseur mais cette solution est limité en option.

<img width="1099" height="612" alt="image" src="https://github.com/user-attachments/assets/a24cd523-ab9f-4c30-a8e2-756d2d746a06" />



**règles firewall N°2**: 
**interface** : LAN
**source** : 10.3.99.253 (jump)
**destination** : 10.3.99.5 (proxmox)
**port** : TCP 8006
**Action** : ALLOW


**interface** : LAN
**source** : 10.3.99.253 (jump)
**destination** : 10.3.99.5 (proxmox)
**port** : TCP 22
**Action** : ALLOW