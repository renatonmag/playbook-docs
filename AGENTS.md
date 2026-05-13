# AGENTS

## Propósito do projeto

Este projeto é dedicado à documentação de padrões de trading de ações com base na metodologia de Al Brooks.

## Regras de documentação

- Toda a documentação deve ser escrita em português.
- Cada padrão deve ser documentado em um arquivo próprio.
- Os arquivos de padrões devem seguir a convenção de nome `[pattern-name].md`.
- O conteúdo deve manter consistência terminológica entre contexto, expectativas, invalidação e evoluções do padrão.
- A documentação deve responder a 3 perguntas: O que é o padrão (Definição e caracteriticas)?, de onde vem (O que costuma anteceder ele)?, para onde vai (Suas evoluções)
- Coloque os arquivos de padrões dentro da pasta Padrões/

## Template para novos padrões

Use o modelo abaixo ao criar um novo arquivo de padrão:

```md
### Identificação

Nome: Canal estreito

Categoria: Tendência

Requisitos minimos:

altista: Topos e fundos ascendentes. Pullbacks curtos. Poucas barras de baixa fortes. A média móvel costuma servir de suporte.

baixista: Topos e fundos descendentes. Pullbacks curtos. Poucas barras de alta fortes. A média móvel atua como resistência.

outros critérios: Pelo menos 5 a 10 barras na mesma direção. Pullbacks de 1 a 3 barras. Correções menores que 50% da perna anterior. Linha de tendência respeitada. Breakouts contra a tendência falham rapidamente.

### Expectativas

Cenário principal: Mais movimento na direção do canal. 70%–80% de chance de pelo menos um teste além do extremo atual.

Cenários alternativos: 20%–30% de chance de correção mais profunda.

Movimento esperado

→ Pequeno pullback
→ Nova máxima/mínima
→ Pequeno pullback
→ Continuação

Probabilidades: 70%–80% de chance de pelo menos um teste além do extremo atual. 20%–30% de chance de correção mais profunda.

### Relações/Evoluções

Evolui para canal amplo

20%-30% de chance de evoluir para um pullback mais profundo e voltar a fazer um canal estreito

Em uma lateralidade pode sugerir o fim dela, devido a uma pressão compradora ou vendedora

Canais de alta costumam romper para baixo e canais de baixa costumam romper para cima
```
