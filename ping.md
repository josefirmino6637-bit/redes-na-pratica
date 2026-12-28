# ping — o computador está conectado?

## O que é
O `ping` manda um sinal para outro endereço e espera a resposta. Se responde, há conexão até lá.

## Quando uso
Usuário diz "estou sem internet". Antes de mexer em cabo ou reiniciar tudo, testo onde a conexão para.

## Passo a passo
1. Abra o Prompt de Comando (Windows) ou Terminal (Linux).
2. Digite: `ping 8.8.8.8`
3. Leia o resultado:
   - **Respondeu** (tempo em ms): internet até fora está ok; problema pode ser site/DNS.
   - **Esgotado / inacessível**: problema na rede local, cabo, Wi-Fi ou roteador.
4. Teste o roteador: `ping 192.168.0.1` (o endereço pode variar).

## Exemplo
```
ping 8.8.8.8
Resposta de 8.8.8.8: bytes=32 tempo=12ms TTL=117
```
Tempo baixo e sem perda = conexão boa.

## Quando escalar
Se nem o roteador responde e cabo/Wi-Fi estão ok, registro o teste e escalo para infraestrutura.
