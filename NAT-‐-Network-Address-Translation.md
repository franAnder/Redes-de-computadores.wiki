**O NAT(Network Adress Translation), é uma técnica usada em redes de computadores para permitir que múltiplos dispositivos compartilhem um único endereço de IP PÚBLICO. Ele é muito comum em redes corporativas e domésticas que usam o IPv4**.


# O Que é NAT
NAT significa Network Address Translation (Tradução de Endereço de Rede). É uma tecnologia usada em redes de computadores para permitir que vários dispositivos em uma rede privada compartilhem um único endereço IP público. Isso é fundamental para lidar com a escassez de endereços IPv4 e para melhorar a segurança ao ocultar os endereços IP internos dos dispositivos conectados à internet. Em resumo, o NAT ajuda a gerenciar e aprimorar a comunicação entre dispositivos dentro de uma rede local e a internet externa.

# Funcionamento do NAT
Imagine que uma pessoa tem vários dispositivos como (celulares, noteboks e smart tvs) conectados a um roteador doméstico. Cada um desses dispositivos tem um endereço de IP privado (ex: 192.168.0.10, 192.168.0.11, etc..). Quando um desses dispositivos acessa a internet, o roteador ele ira:

1. Substituir o IP privado pelo IP publico do roteador.
2. Registrar qual dispositivo fez a solicitação.
3. Quando a resposta chega da internet, o roteador direciona os dados para o dispositivo correto.
   
# Tipos de NAT

* **Static NAT**: Um IP privado é mapeado para um IP público fixo. 
* **Dynamic NAT**: Um IP privado é mapeado para um IP público disponível de um grupo.
* **PAT(Port Adress Translation)**: O mais comum. Ele usa portas diferentes para distinguir conexões de vários dispositivos com o mesmo IP público.

# O que o NAT faz

Ele funciona como um "tadutor" de endereço IP. Ele fica no roteador e faz a troca entre endereços IP PRIVADOS( da rede interna, como PC e celular) e um endereço publico (que aparece na internet)
