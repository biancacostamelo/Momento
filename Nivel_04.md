# Relatório Empresa Momento

## 4. Operações e Escritórios
**Descrição:** Relatório sobre operações, distribuição geográfica e inventário de suprimentos da empresa Momento.

### 4.1 Informações Gerais
- **Escritórios e países:**
  - Winterfell Offices – IRE  
  - Stark Industries – ENG  
  - Wayne Offices – USA  
  - Umbrella Corp – EQU  
- **Custo total de suprimentos por escritório (do mais caro ao mais barato):**
  1. Umbrella Corp – R$376.486.500,00  
  2. Stark Industries – R$189.792,50  
  3. Wayne Offices – R$149.628,75  
  4. Winterfell Offices – R$149.142,50  
- **Escritório com maior variedade de suprimentos:** ID 5f8b3f3f9b3e0b3b3c1e3e3e (5 tipos)  
- **Suprimento mais caro (preço unitário):** Livros Didáticos – R$5.000  
- **Valor total do inventário de suprimentos:** R$376.975.063,75

### 4.2 Metodologia
Foram utilizados métodos como `find`, `$group`, `$unwind` e `$sum` para levantar dados sobre suprimentos, custo total e variedade por escritório, garantindo precisão na apuração do inventário.

### 4.3 Scripts Utilizados

**1. Listagem de escritórios e países:**
```js
db.escritorios.aggregate([
  { $project: { nome: 1, pais: 1, _id: 0 } }
])
```

**2. Custo total de suprimentos por escritório:**
```js
db.escritorios.aggregate([
  { $unwind: "$suprimentos" },
  { $group: {
      _id: "$nome",
      custoTotal: { $sum: { $multiply: ["$suprimentos.quantidade", "$suprimentos.precoUnitario"] } }
  }},
  { $sort: { custoTotal: -1 } }
])
```

**3. Escritório com maior variedade de suprimentos:**
```js
db.escritorios.aggregate([
  { $unwind: "$suprimentos" },
  { $group: { _id: "$_id", uniqueSupplies: { $addToSet: "$suprimentos.produto" } } },
  { $project: { nome: 1, numUniqueSupplies: { $size: "$uniqueSupplies" } } },
  { $sort: { numUniqueSupplies: -1 } },
  { $limit: 1 }
])
```

**4. Suprimento mais caro:**
```js
db.escritorios.aggregate([
  { $unwind: "$suprimentos" },
  { $sort: { "suprimentos.precoUnitario": -1 } },
  { $limit: 1 },
  { $project: { produto: "$suprimentos.produto", precoUnitario: "$suprimentos.precoUnitario", _id: 0 } }
])
```

**5. Valor total do inventário de suprimentos:**
```js
db.escritorios.aggregate([
  { $unwind: "$suprimentos" },
  { $group: { _id: null, totalValorInventario: { $sum: { $multiply: ["$suprimentos.quantidade", "$suprimentos.precoUnitario"] } } } }
])
```

### 4.4 Conclusão
A empresa Momento apresenta distribuição geográfica diversificada com escritórios em quatro países. O custo de suprimentos varia significativamente, destacando Umbrella Corp como o mais caro e Winterfell Offices como o mais econômico. A diversidade de suprimentos é concentrada em um escritório com 5 tipos diferentes, e o item mais caro do inventário é “Livros Didáticos” (R$5.000). O valor total do inventário atinge R$376.975.063,75, evidenciando a importância de uma gestão eficiente e estratégica dos recursos e suprimentos da empresa.