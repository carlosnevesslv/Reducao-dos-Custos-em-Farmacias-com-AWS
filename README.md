# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 24 de fevereiro de 2026
Empresa: Farmácia do Povo
Responsável: Carlos Henrique

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa Farmácia do Povo, realizado por Carlos Henrique. O objetivo do projeto foi elencar 3 serviços AWS com a finalidade de realizar a diminuição de custos imediatos e otimização da operação em nuvem.

## Descrição do Projeto
O projeto de implementação de ferramentas foi dividido em 3 etapas, focadas em migrar de modelos de custos fixos para modelos sob demanda e otimizados.

Etapa 1:
- Amazon S3 (Simple Storage Service) com Intelligent-Tiering
- Foco da ferramenta: Armazenamento de objetos de baixo custo.
- Descrição de caso de uso: Migração de backups de notas fiscais, registros de inventário e imagens de produtos para o S3. A função Intelligent-Tiering moverá automaticamente arquivos pouco acessados para camadas de armazenamento mais baratas, reduzindo o custo mensal sem intervenção manual.

Etapa 2:
- AWS Lambda
- Foco da ferramenta: Computação Serverless (Sem servidor).
- Descrição de caso de uso: Substituição de servidores ligados 24/7 que executam apenas tarefas simples (como integração de pedidos entre o site e o estoque). Com o Lambda, a farmácia paga apenas pelos milissegundos em que o código está rodando, eliminando o custo de instâncias ociosas.

Etapa 3:
- Amazon Amazon Lightsail
- Foco da ferramenta: Servidores Privados Virtuais (VPS) simplificados com custo fixo.
- Descrição de caso de uso: Hospedagem do sistema de gestão interna e do site da farmácia em um ambiente com preço previsível e pacotes que incluem transferência de dados, evitando surpresas na fatura no final do mês com taxas de saída de dados variáveis.

## Conclusão
A implementação de ferramentas na empresa Farmácia do Povo tem como esperado a redução de desperdícios com recursos subutilizados e uma economia estimada de 30% a 50% nos custos de infraestrutura, o que aumentará a eficiência e a produtividade da empresa. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias que possam melhorar ainda mais os processos da empresa.

## Assinatura do Responsável pelo Projeto:
Carlos Henrique N. S.
