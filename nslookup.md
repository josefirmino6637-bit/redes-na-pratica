# nslookup — o DNS está ok?

![Exemplo do nslookup](print-nslookup.png)

## O que é
O `nslookup` pergunta ao servidor DNS qual é o endereço IP de um site. É o teste para saber se o nome do site está sendo traduzido.

## Quando uso
Usuário diz "o site não abre", mas a internet funciona. Testo se o problema é o DNS.

## Passo a passo
1. Abra o Prompt de Comando (Windows).
2. Digite: `nslookup google.com`
3. Leia o resultado:
   - **Respondeu com endereço IP**: o DNS está traduzindo o nome. O problema pode ser o site ou o navegador.
   - **Não encontrou / tempo esgotado**: problema de DNS ou de conexão.
4. Para comparar, teste outro site: `nslookup youtube.com`

## Exemplo
```
nslookup google.com
Servidor:  dns.google
Address:  8.8.8.8

Nome:    google.com
Address:  142.250.78.46
```
Respondeu com IP = DNS ok; se mesmo assim não abre, testo com o [ping](ping.md).

## Quando escalar
Se nenhum site resolve e o IP está normal no [ipconfig](ipconfig.md), registro o resultado e escalo para infraestrutura.
