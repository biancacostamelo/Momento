# Relatório Empresa Momento

## 5. Produtos e Vendas
**Descrição:** Relatório sobre produtos comercializados, desempenho de vendas e análise de faturamento da empresa Momento.

### 5.1 Informações Gerais
- **Produtos vendidos pela Momento:**
  - Nulificador Total  
  - Fake Batarang  
  - Uniforme de Moléculas Instáveis  
  - Capacete do Homem-Formiga  
  - Lança-Teias  
  - Sabre de Luz (Mace Windu)  
  - Sentinelas do Bolivar Trask  
  - Uniforme do Superman  
  - Laço da Verdade
- **Produto mais vendido (quantidade):** Laço da Verdade – 12 unidades  
- **Produto que gerou mais receita:** Sabre de Luz (Mace Windu) – R$7.922,32  
- **Produto mais caro (preço unitário):** Sabre de Luz (Mace Windu) – R$990,29  
- **Faturamento total da empresa:** R$27.076,15  
- **Vendas em junho/2023:** 9  
- **Vendedor com mais transações:** 3 vendas  
- **Vendedor que gerou mais receita:** R$13.256,17

### 5.2 Metodologia
Foram utilizados métodos como `find`, `$group` e `$sum` no MongoDB para identificar produtos vendidos, quantidades, faturamento total, preços unitários e desempenho individual de vendedores.

### 5.3 Scripts Utilizados

**1. Produtos vendidos:**
```js
db.vendas.aggregate([
  { $group: { _id: "$produto" } },
  { $project: { _id: 0, produto: "$_id" } }
])
```

**2. Produto mais vendido:**
```js
db.vendas.aggregate([
  { $group: { _id: "$produto", totalQuantidade: { $sum: "$quantidade" } } },
  { $sort: { totalQuantidade: -1 } },
  { $limit: 1 }
])
```

**3. Produto que gerou mais receita:**
```js
db.vendas.aggregate([
  { $group: { _id: "$produto", totalReceita: { $sum: { $multiply: ["$quantidade", "$precoUnitario"] } } } },
  { $sort: { totalReceita: -1 } },
  { $limit: 1 }
])
```

**4. Produto mais caro (preço unitário):**
```js
db.vendas.aggregate([
  { $sort: { precoUnitario: -1 } },
  { $limit: 1 },
  { $project: { _id: 0, produto: 1, precoUnitario: 1 } }
])
```

**5. Faturamento total da empresa:**
```js
db.vendas.aggregate([
  { $group: { _id: null, faturamentoTotal: { $sum: { $multiply: ["$precoUnitario", "$quantidade"] } } } }
])
```

**6. Vendas realizadas em junho/2023:**
```js
db.vendas.aggregate([
  { $match: { dataVenda: { $regex: '^2023-06' } } },
  { $count: "totalVendas" }
])
```

**7. Vendedor com mais transações:**
```js
db.vendas.aggregate([
  { $group: { _id: "$vendedor", transacoes: { $sum: 1 } } },
  { $sort: { transacoes: -1 } },
  { $limit: 1 }
])
```

**8. Vendedor que gerou mais receita:**
```js
db.vendas.aggregate([
  { $group: { _id: "$vendedor", totalReceita: { $sum: { $multiply: ["$precoUnitario", "$quantidade"] } } } },
  { $sort: { totalReceita: -1 } },
  { $limit: 1 }
])
```

### 5.4 Conclusão
O portfólio de produtos da Momento é diversificado, destacando-se tanto em quantidade quanto em receita. “Laço da Verdade” foi o item mais vendido, enquanto “Sabre de Luz (Mace Windu)” se destacou pelo maior valor unitário e receita total. O faturamento global alcançou R$27.076,15, com destaque para 9 vendas em junho de 2023. O vendedor de maior destaque contribuiu significativamente com 3 transações e R$13.256,17 em receita, mostrando seu papel essencial no desempenho comercial da empresa.