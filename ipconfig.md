# ipconfig — qual é meu IP?

![Exemplo do ipconfig](print-ipconfig.png)

## O que é
O `ipconfig` mostra o endereço IP do computador, a máscara de rede e o gateway (roteador). É o primeiro comando para saber se a máquina pegou endereço na rede.

## Quando uso
Usuário diz "estou sem internet". Antes de qualquer teste, confiro se o computador tem IP válido.

## Passo a passo
1. Abra o Prompt de Comando (Windows).
2. Digite: `ipconfig`
3. Leia o resultado:
   - **IPv4 192.168.x.x** (ou 10.x.x.x): endereço normal da rede local.
   - **IPv4 169.254.x.x**: o computador não pegou endereço do roteador (DHCP). Problema de cabo, Wi-Fi ou roteador.
   - **Gateway padrão vazio**: sem saída para a internet.
4. Para renovar o endereço: `ipconfig /release` e depois `ipconfig /renew`.

## Exemplo
```
ipconfig
Endereço IPv4. . . . . . . . : 192.168.0.15
Máscara de Sub-rede . . . . . : 255.255.255.0
Gateway Padrão. . . . . . . . : 192.168.0.1
```
IP na faixa do gateway = rede local ok; o próximo teste é o [ping](ping.md).

## Quando escalar
Se o IP continua 169.254 depois de renovar e conferir cabo/Wi-Fi, registro o resultado e escalo para infraestrutura.
