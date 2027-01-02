# tracert — onde a conexão trava no caminho?

![Exemplo do tracert](print-tracert.png)

## O que é
O `tracert` mostra o caminho que a conexão faz até um site, passo a passo. Cada linha é uma parada do caminho.

## Quando uso
A internet está lenta ou um site demora muito para abrir. Testo em qual parada a conexão começa a demorar ou para.

## Passo a passo
1. Abra o Prompt de Comando (Windows).
2. Digite: `tracert google.com`
3. Aguarde terminar. Leia as linhas:
   - **Tempos baixos até o fim**: o caminho está ok.
   - **Tempo sobe muito numa linha**: a lentidão começa ali.
   - **Aparece `* * *` e para**: a conexão travou naquela parada.
4. Para comparar, teste outro site: `tracert youtube.com`

## Exemplo
```
tracert google.com

Rastreando a rota para google.com [142.250.78.46]
com no máximo 30 saltos:

  1     2 ms     2 ms     2 ms  192.168.0.1
  2    10 ms     9 ms    10 ms  10.0.0.1
  3    18 ms    17 ms    18 ms  provedor.exemplo
  4    25 ms    24 ms    25 ms  142.250.78.46

Rastreamento concluído.
```
Chegou no destino = caminho ok. Se travou no meio, anoto em qual linha parou.

## Quando escalar
Se para sempre na mesma parada, ou nem sai da primeira linha, registro o resultado e escalo para infraestrutura. Antes, confiro o básico com [ping](ping.md) e [ipconfig](ipconfig.md).
