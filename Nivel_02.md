# Relatório Empresa Momento
## Nível 02: Análise Financeira Básica
### Descrição: Relatórios sobre os custos da empresa.

1: Funcionários trabalham no Departamento de Vendas: 10

2: Custo total com salários do Departamento de Vendas: R$95.100

3: Média salarial da empresa, excluindo os cargos de CEO, CMO e CFO: R$9420.86

4: Nédia salarial do Departamento de Tecnologia: R$4133.33

5: O departamento que possui a maior média salarial?

O executivo é o depertamento com a maior média salarial com: R$71.000

6: Qual departamento possui o menor número de funcionários?

O executivo é o depertamento com o menor número de funcionários, com apenas 1


### Informações
1
```js
db.funcionarios.find({departamento: ObjectId("85992103f9b3e0b3b3c1fe71")}).count()
```

2
```js
db.funcionarios.aggregate([
  {
    $match: {
      departamento: ObjectId("85992103f9b3e0b3b3c1fe71")
    }
  },
  {
    $group: {
      _id: null,
      total: { $sum: "$salario" }
    }
  }
])

```

3
```js
db.funcionarios.aggregate([
  {
    $match: {
      cargo: { $nin: ["CEO", "CMO", "CFO"] }
    }
  },
  {
    $group: {
      _id: null,
      averageSalary: { $avg: "$salario" }
    }
  },
  {
    $project: {
      _id: 0,
      averageSalary: 1
    }
  }
])

```

4
```js
db.funcionarios.aggregate([
  { 
    $match: { departamento: ObjectId("85992103f9b3e0b3b3c1fe74") }
  },
  { 
    $group: { _id: null, media: { $avg: "$salario" } }
  }
])
```

5
```js
db.funcionarios.aggregate([
  { 
    $group: {
      _id: "$departamento",
      media_salarial: { $avg: "$salario" } 
    }
  },
  { $sort: { media_salarial: -1 } },
  { $limit: 1 }
])
```

6
```js
db.funcionarios.aggregate([
  {
    $group: {
      _id: "$departamento",     
      total_funcionarios: { $sum: 1 }
    }
  },
  { $sort: { total_funcionarios: 1 } },
  { $limit: 1 }
])
```