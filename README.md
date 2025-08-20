# Projeto JS Unit Tests

Este projeto consiste em implementar funções JavaScript e seus respectivos testes unitários utilizando Jest. O objetivo é praticar Test Driven Development (TDD) e garantir que todas as funções estejam corretamente testadas.

## Estrutura do Projeto

```
.
├── src/                # Funções implementadas
│   ├── average.js
│   ├── circle.js
│   ├── createStudent.js
│   ├── getCharacter.js
│   ├── myCounter.js
│   ├── numbers.js
│   ├── objPlayground.js
│   ├── productDetails.js
│   ├── restaurant.js
│   └── vqv.js
├── tests/              # Testes unitários com Jest
│   ├── circle.spec.js
│   ├── getCharacter.spec.js
│   ├── numbers.spec.js
│   ├── productDetails.spec.js
│   └── restaurant.spec.js
├── package.json
├── .eslintrc.json
├── .eslintignore
└── README.md
```

## Como rodar os testes

1. Instale as dependências:
   ```sh
   npm install
   ```
2. Execute os testes:
   ```sh
   npm test
   ```

## Funcionalidades

- **average.js**: Calcula a média de um array de números.
- **circle.js**: Retorna informações de um círculo (raio, área, circunferência).
- **createStudent.js**: Cria um objeto estudante com feedback.
- **getCharacter.js**: Retorna informações de personagens.
- **myCounter.js**: Retorna um array com contagem específica.
- **numbers.js**: Verifica se todos os elementos de um array são números.
- **objPlayground.js**: Calculadora de operações e conversão de objetos para arrays.
- **productDetails.js**: Retorna detalhes de dois produtos.
- **restaurant.js**: Simula pedidos e pagamentos em um restaurante.
- **vqv.js**: Retorna uma mensagem personalizada.

## Observações

- Os arquivos da pasta `src/` foram desenvolvidos por mim.
- Os arquivos da pasta `tests/` foram desenvolvidos por mim, seguindo as orientações da Trybe.
- Arquivos de configuração e estrutura inicial foram fornecidos pela Trybe.
