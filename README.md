# Estudo-Dirigido-05

## Controle C-HIL de um Inversor Monofásico

Este projeto implementa o controlador de corrente de um inversor monofásico em uma plataforma **C-HIL** utilizando o **TMS320F28379D** e o **Typhoon HIL 606**, conforme a abordagem em **Code Composer Studio (CCS)** proposta no Estudo Dirigido 05.

O controle foi desenvolvido a partir das equações discretizadas obtidas nos **Trabalhos 1 e 2**, utilizando um controlador **Proporcional-Ressonante (PR)** com ação **feed-forward** da tensão da rede.

## Funcionamento

A cada interrupção do ADC, o programa:

- lê corrente e tensão medidas pelo Typhoon HIL;
- converte os valores para unidades físicas;
- calcula a referência de corrente;
- executa o controlador PR;
- calcula o índice de modulação;
- atualiza os módulos ePWM.

## Habilitando o Controle

O controle inicia desabilitado.

Para iniciar a operação, abra a janela **Expressions/Watch** no CCS e altere a variável

```c
refpu
```

de

```text
0
```

para

```text
1
```

## Teste de Degrau

Para realizar o ensaio de degrau na referência de corrente, altere a variável

```text
refpu
```

de

```text
1
```

para

```text
0.5
```

durante a execução.

## Teste de Afundamento de Tensão

O afundamento de tensão foi realizado através de um **Button** no painel do **Typhoon HIL**, aplicando uma queda de tensão com duração de **100 ms**.

## Observações

- Implementação desenvolvida em **CCS**, baseada nos Trabalhos 1 e 2.
- O desafio opcional de sincronização entre o degrau de referência e o afundamento de tensão (**2 pontos extras**) **não foi implementado**.
- Os ensaios de degrau e de afundamento de tensão foram realizados separadamente.