

# S02E16

Validação de entrada de parâmetros

## APENAS 1
`validate(data) {`
    `console.log(data);`
    `return data.params.id === 1 ;`
  `}`
`};`

## APENAS Número
`validate(data) {`
    `console.log(data);`
    `return /^\d+$/.test(data.params.id)`
  `}`
`};`

