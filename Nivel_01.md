# Relatório Empresa Momento
## Nível 01: Conhecendo a Empresa
### Descrição: Relatório geral sobre a empresa momento para conhecer mais sobre a compania

1: Funcionários que temos ao total na empresa: 24

2: Funcionários que trabalham no Departamento de Tecnologia: 6

3: Liste todos os departamentos que existem na empresa. Quantos são?: 

    'Tecnologia',
    'Recursos Humanos',
    'Dados',
    'Executivo',
    'Vendas',
    'Marketing',
    'Financeiro'
total: 7

4: Quantos escritórios a Momento possui? Em quais países?

    'IRE',
    'ENG',
    'USA',
    'EQU'
total: 4

### Metodologia: 
Foram utiliazados métodos como: find, $group e $sum para fazer as consultas no mongoBD.

### Informações:
Scripts usados:

1
```js
db.funcionarios.countDocuments()
```
2
```js
db.funcionarios.find({departamento: ObjectId("85992103f9b3e0b3b3c1fe74")}).count()
```
3
```js
db.departamentos.aggregate([
  { $project: { _id: 0, nome: 1 } },
  { 
    $group: {
      _id: null,
      nomes: { $push: "$nome" },
      total: { $sum: 1 }
    }
  }
])

```
4
```js
db.escritorios.aggregate([
  { $project: { _id: 0, pais: 1 } },
  { 
    $group: {
      _id: null,
      nomes: { $push: "$pais" },
      total: { $sum: 1 }
    }
  }
])
```

### Conclusão: 
A empresa é de pequeno porte, pois tem 24 funcionários e apenas 7 departamentos. Porém, existem vários escritórios no mundo, então podemos concluir que a compania consegue crescer, apesar de poucos funcionários.