# Segurança de Rede: ACLs, Port Security e SSH
Hardening da rede corporativa do Projeto 1, com controle de acesso entre
departamentos, proteção das portas do switch e acesso remoto seguro.

## Objetivo
A diretoria pediu que os visitantes acessem apenas a internet, que a rede
de gerência dos equipamentos seja acessada somente pela TI e que as portas
dos switches sejam protegidas contra dispositivos não autorizados.
## Base do projeto
Este projeto parte da topologia do [Projeto 1](https://github.com/luizwalger/rede-corporativa-vlans-dhcp-nat).

## Conceitos praticados
- **ACL estendida nomeada:** filtra por origem, destino, protocolo e porta.
- **Ordem das regras:** a primeira regra que combina decide, e existe um deny implícito no final.
- **Port security (sticky):** limita o endereço MAC aceito em cada porta.
- **SSH versão 2:** acesso remoto criptografado, sem Telnet.
- **Portas sem uso:** desligadas e isoladas em uma VLAN sem gateway.

## Topologia
![Topologia da rede](topologia.png)

## Política de segurança
| Origem | Destino | Regra |
|---|---|---|
| Visitantes | TI, Financeiro, Gerência | bloqueado |
| Visitantes | Internet | permitido |
| TI | Gerência (somente SSH) | permitido |
| Financeiro | Gerência | bloqueado |

## Estrutura do repositório
```
README.md
topologia.png
seguranca-rede.pkt
configs/ configurações exportadas (R1, SW1v2, senhas para teste)
evidencias/ prints dos testes e dos contadores das ACLs
```
## Configuração realizada
- **R1:** ACL VISITANTES-IN (entrada da subinterface .30) e ACL GERENCIA-OUT (saída da subinterface .99).
- **SW1:** SSH versão 2, port security com sticky nas portas de acesso, portas sem uso desligadas na VLAN 999.

Trecho principal:
```
ip access-list extended VISITANTES-IN
permit udp any eq bootpc any eq bootps
deny ip 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255
...
permit ip any any
```
## Como validar
| Teste | Origem | Esperado | Evidência |
|---|---|---|---|
| ping para a TI/Financeiro | Visitantes | **bloqueado** | [print](evidencias/01-validacao-ping-visitantes-bloqueados.png) |
| ping para 203.0.113.10 | Visitantes | **permitido** | [print](evidencias/02-validacao-ping-dns-nslookup.png) |
| renovar IP por DHCP | Visitantes | **permitido** | [print](evidencias/03-validacao-iprenew.png) |
| SSH para 192.168.99.2 | TI | **permitido** | [print](evidencias/04-problema-resolvido-ssh-enable.png) |
| SSH para 192.168.99.2 | Financeiro | **bloqueado** | [print](evidencias/05-validacao-erro-ssh-financeiro.png) |
| show access-lists | R1 | contadores nas linhas deny | [print](evidencias/06-validacao-acl-contadores.png) |
| trocar o PC de Fa0/1 | SW1 | porta em err-disabled | [print](evidencias/07.8-problema-resolvido-port-security-ping-porta-trocada.png) |

## Problemas encontrados e soluções

**1. SSH autenticava, mas o modo privilegiado não abria**
- Sintoma: ao digitar `enable` pela sessão SSH, aparecia `% No password set`.
![Erro no enable](evidencias/04-problema-ssh-enable.png)
- Investigação: o login com usuário e senha funcionava, então o erro era só no `enable`.
- Causa: o switch não tinha senha de modo privilegiado, e sessões remotas exigem uma.
- Solução: Defini `enable secret`. A alternativa seria criar o usuário com `username admin privilege 15 secret ...`, e o login SSH passaria a abrir direto em `SW1#`. 
![SSH funcionando](evidencias/04-problema-resolvido-ssh-enable.png)

**2. Port security: a violação não aparecia depois da troca de PCs**
- Sintoma: depois de trocar o PC da Fa0/1, o `show port-security interface fa0/1` mostrava `Secure-up` e `Security Violation Count: 0`. Ele não entendeu que a porta havia sido trocada.
- Investigação: comparei o MAC gravado (`Last Source Address`) com o do PC novo no `ipconfig /all` e conferi o estado da porta com `show port-security interface fa0/1` e `show interfaces fa0/1`. 
- Causa: o port security só reage quando chega um quadro com outro MAC, e o teste foi feito fora de ordem, o switch aprendeu o MAC dele no lugar do antigo, então ele não entendeu que houve violação.
- Solução: limpei os MACs aprendidos com `clear port-security sticky`, reativei a porta com `shutdown` e `no shutdown` e refiz o teste na ordem certa: ping do PC autorizado para o switch aprender o MAC, troca de PC e ping no PC novo. Guardei os prints de antes (contador 0) e depois (`Secure-shutdown`, contador 1) em `evidencias/`.

Port-security sem violação
![Port-security sem violação](evidencias/07.1-problema-port-security-pos-troca-secure-up.png)

ipconfig para comparar o MAC address
![ipconfig para comparar o MAC address](evidencias/07.2-problema-port-security-ipconfig.png)

clear port-security sticky e reativação das portas
![clear port-security sticky e reativação das portas](evidencias/07.3-problema-resolvido-port-security-sticky.png)

validação port-security no MAC address correto
![validação port-security no MAC address correto](evidencias/07.4-problema-port-security-depois.png)

violação de port-securit (err-disabled
![violação de port-securit (err-disabled)](evidencias/07.5-problema-port-security-violacao.png)

validação err-disabled
![validação err-disabled](evidencias/07.6-problema-err-disabled.png)

validação de porta off
![validação de porta off](evidencias/07.7-problema-port-security-mac-address.png)

validação de erro no ping do pc desabilitado
![validação de erro no ping do pc desabilitado](evidencias/07.8-problema-resolvido-port-security-ping-porta-trocada.png)

topologia do teste
![topologia do teste](evidencias/07-test-port-security.png)

## Como reproduzir
1. Abra seguranca-rede.pkt no Packet Tracer.
2. Execute os testes da tabela e compare com o esperado.

## Aprendizados
Neste projeto aprendi que configurar a segurança é só metade do trabalho: o
resto é testar e diagnosticar. Os erros que encontrei me ensinaram mais do
que os comandos que funcionaram de primeira:

- **Modo privilegiado pelo SSH:** o login funcionava, mas o `enable` retornava
  `% No password set`. Descobri que sessões remotas exigem uma senha de modo
  privilegiado. Resolvi criando a senha com `enable secret`.
- **Modos de configuração do IOS:** errei comandos por estar no modo errado,
  como digitar `interface fa0/1` no modo privilegiado. Entendi a diferença
  entre os modos.
- **Port security:** o comando `clear port-security sticky` não aceita o nome
  da interface no Packet Tracer e vale para o switch inteiro. Aprendi a
  conferir a sintaxe com `?`.
- **Ordem do teste:** o switch só aprende o MAC sticky depois de receber
  tráfego, então o PC autorizado precisa gerar um ping antes da troca. Sem
  isso, o contador de violações ficou em 0 e o teste não provava nada.
- **Porta em err-disabled:** depois da troca de PCs, a porta ficou desligada
  e nenhum PC comunicava, nem o autorizado. Aprendi a reconhecer o estado
  com `show port-security interface` e a reativar com `shutdown` e
  `no shutdown`, limpando antes o MAC gravado.

Também reforcei o método de diagnóstico do mais perto ao mais longe (IP do PC,
gateway, VLAN da porta, estado da interface) e a importância de guardar prints
de antes e depois para provar que a proteção funciona.


## Próximos passos
- DHCP snooping e inspeção dinâmica de ARP.
- Autenticação centralizada (AAA).