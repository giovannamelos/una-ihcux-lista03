# Missão 03 - Operação Deep Scan

Este projeto foi desenvolvido em C# com .NET Console para demonstrar a aplicação da 1ª Heurística de Nielsen: **Visibilidade do Status do Sistema**.

## Objetivo
Simular uma análise de sistema exibindo mensagens de progresso em tempo real para informar ao usuário o que está acontecendo durante o processamento.

## Heurística aplicada
A heurística de **Visibilidade do Status do Sistema** diz que o sistema deve manter o usuário sempre informado sobre o que está acontecendo, por meio de feedback apropriado e em tempo razoável.

## Como o projeto aplica essa heurística
O programa mostra etapas como:

- Verificando CPU
- Lendo Memória RAM
- Sincronizando SDK
- Validando Permissões
- Finalizando

Além disso, utiliza `Thread.Sleep()` para simular tempo de processamento e exibir o status de forma visível no terminal.

## Estrutura do repositório
- `ScannerExpert/` → projeto em C#
- `minha-evidencia.png` → print do terminal durante o processamento
- `README.md` → documentação do projeto

## Execução
Para executar o projeto, use:

```bash
dotnet run
