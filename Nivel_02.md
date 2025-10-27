# Relatório Empresa Momento

## 2. Análise Financeira Básica
**Descrição:** Relatórios sobre os custos da empresa, média salarial por departamento e número de funcionários.

### 2.1 Informações Gerais
- **Funcionários no Departamento de Vendas:** 10  
- **Custo total com salários do Departamento de Vendas:** R$95.100  
- **Média salarial da empresa (excluindo CEO, CMO e CFO):** R$9.420,86  
- **Média salarial do Departamento de Tecnologia:** R$4.133,33  
- **Departamento com maior média salarial:** Executivo (R$71.000)  
- **Departamento com menor número de funcionários:** Executivo (1 funcionário)

### 2.2 Metodologia
Foram utilizados métodos como `find`, `$group` e `$sum` para realizar consultas no MongoDB, garantindo precisão nos cálculos de salários e contagem de funcionários.

### 2.3 Scripts Utilizados

**1. Contagem de funcionários no Departamento de Vendas:**
```js
db.funcionarios.find({departamento: ObjectId("85992103f9b3e0b3b3c1fe71")}).count()
```

**2. Custo total com salários no Departamento de Vendas:**
```js
db.funcionarios.aggregate([
  { $match: { departamento: ObjectId("85992103f9b3e0b3b3c1fe71") } },
  { $group: { _id: null, total: { $sum: "$salario" } } }
])
```

**3. Média salarial da empresa (excluindo cargos executivos):**
```js
db.funcionarios.aggregate([
  { $match: { cargo: { $nin: ["CEO", "CMO", "CFO"] } } },
  { $group: { _id: null, averageSalary: { $avg: "$salario" } } },
  { $project: { _id: 0, averageSalary: 1 } }
])
```

**4. Média salarial do Departamento de Tecnologia:**
```js
db.funcionarios.aggregate([
  { $match: { departamento: ObjectId("85992103f9b3e0b3b3c1fe74") } },
  { $group: { _id: null, media: { $avg: "$salario" } } }
])
```

**5. Departamento com maior média salarial:**
```js
db.funcionarios.aggregate([
  { $group: { _id: "$departamento", media_salarial: { $avg: "$salario" } } },
  { $sort: { media_salarial: -1 } },
  { $limit: 1 }
])
```

**6. Departamento com menor número de funcionários:**
```js
db.funcionarios.aggregate([
  { $group: { _id: "$departamento", total_funcionarios: { $sum: 1 } } },
  { $sort: { total_funcionarios: 1 } },
  { $limit: 1 }
])
```

### 2.4 Conclusão
A análise dos dados da empresa evidencia discrepâncias claras entre departamentos, tanto em número de funcionários quanto em remuneração. O Departamento de Vendas, com 10 colaboradores, representa um custo significativo em salários (R$95.100), mostrando sua relevância operacional.  

A média salarial geral (R$9.420,86), desconsiderando cargos executivos, indica remuneração equilibrada, enquanto o Departamento de Tecnologia apresenta valor inferior (R$4.133,33), sugerindo necessidade de revisão salarial ou estratégias de retenção.  

O Departamento Executivo, com apenas um funcionário, concentra a maior média salarial (R$71.000), refletindo valorização de cargos de liderança.  

Em resumo, o relatório destaca a estrutura hierárquica e a disparidade salarial entre níveis operacionais e executivos, indicando oportunidades para ajustes estratégicos na política de remuneração.