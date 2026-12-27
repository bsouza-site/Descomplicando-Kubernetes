# Entendendo o que são containers e o Kubernetes.
## O que é um container?
**Container** é, em português claro, é o agrupamento de uma aplicação junto com suas dependências, que compartilham o **kernel** do sistema operacional do host, ou seja, da máquina (virtual ou física) onde está rodando. Deu para entender?  

**Containers** são bem similares às máquinas virtuais, porém mais leves e mais integrados ao sistema operacional da máquina **host**, uma vez que, como já dissemos, compartilha o seu **kernel**, o que proporciona melhor desempenho por conta do gerenciamento único dos recursos.  

Na maioria dos casos, a imagem de um **container** é bastante enxuta, havendo somente o necessário para o funcionamento da aplicação, que, quando em execução, possui um pequeno **overhead** se comparada à mesma aplicação rodando nativamente no sistema operacional, grande parte disso por conta do compartilhamento dos recursos com a máquina **host**.  

Quando estamos utilizando máquinas virtuais, nós emulamos um novo sistema operacional e virtualizamos todo o seu hardware utilizando mais recursos da máquina **host**, o que não ocorre quando utilizamos **containers**, pois os recursos são compartilhados. O ganho óbvio disso é a capacidade de rodar mais containers em um único host, se comparado com a quantidade que se conseguiria com máquinas virtuais.  

A seguir, na figura, podemos notar as diferenças de quando temos aplicações sendo executadas nativamente, máquinas virtuais e por fim em containers. Repare que não é necessário emular um novo sistema operacional quando estamos utilizando containers, diferentemente das máquinas virtuais.  
