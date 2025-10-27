# Relatório Empresa Momento

## 3. Recursos Humanos
**Descrição:** Relatório sobre a análise demográfica da empresa Momento, incluindo dados sobre dependentes, tempo de casa e evolução salarial.

### 3.1 Informações Gerais
- **Funcionários com cônjuges:** 7  
- **Funcionários com filhos registrados:** 7  
- **Funcionário com mais tempo de casa:** Irene Adler (admissão em 1980)  
- **Funcionário com menos tempo de casa:** Bianca Costa de Melo  
- **5 funcionários com mais tempo de casa:**
  1. Irene Adler – 1980-09-28  
  2. Jennifer Whalen – 1987-09-17  
  3. Den Raphaely – 1994-12-07  
  4. Payam Kaufling – 1995-05-01  
  5. Normam Osborn – 1995-05-18  
- **Funcionários contratados na década de 1990 (1990-1999):** 11  
- **Evolução da média salarial por ano:**
  - 1980: R$9.700  
  - 1987: R$23.000  
  - 1994: R$12.500  
  - 1995: R$13.840  
  - 1996: R$30.966,67  
  - 1997: R$15.275  
  - 1999: R$8.900  
  - 2000: R$4.100  
  - 2005: R$3.400  
  - 2008: R$3.500  
  - 2009: R$2.900  
  - 2026: R$2.000

### 3.2 Metodologia
Foram utilizados métodos como `find`, `$group` e `$sum` no MongoDB para levantar dados sobre dependentes, datas de admissão e médias salariais, garantindo precisão e consistência nas informações.

### 3.3 Scripts Utilizados

**1. Funcionários com cônjuges:**
```js
db.funcionarios.aggregate([
  { $match: { "dependentes.conjuge.nome": { $exists: true, $ne: null } } },
  { $count: "funcionarios" }
])
```

**2. Funcionários com filhos registrados:**
```js
db.funcionarios.aggregate([
  { $match: { "dependentes.filhos.nome": { $exists: true, $ne: null } } },
  { $count: "filhos" }
])
```

**3. Funcionário com mais tempo de casa:**
```js
db.funcionarios.aggregate([
  { $match: { dataAdmissao: { $exists: true, $ne: null } } },
  { $sort: { dataAdmissao: 1 } },
  { $limit: 1 }
])
```

**4. Funcionário com menos tempo de casa:**
```js
db.funcionarios.aggregate([
  { $match: { dataAdmissao: { $exists: true, $ne: null } } },
  { $sort: { dataAdmissao: -1 } },
  { $limit: 1 }
])
```

**5. 5 funcionários com mais tempo de casa:**
```js
db.funcionarios.aggregate([
  { $match: { dataAdmissao: { $exists: true, $ne: null } } },
  { $sort: { dataAdmissao: 1 } },
  { $limit: 5 }
])
```

**6. Listagem detalhada dos 5 funcionários mais antigos:**
```js
db.funcionarios.aggregate([
  { $match: { dataAdmissao: { $exists: true, $ne: null } } },
  { $sort: { dataAdmissao: 1 } },
  { $project: { nome: 1, dataAdmissao: 1, _id: 0 } },
  { $limit: 5 }
])
```

**7. Funcionários contratados na década de 1990:**
```js
db.funcionarios.find({
  dataAdmissao: { $gte: ISODate("1990-01-01"), $lte: ISODate("2000-01-01") }
}).count();
```

**8. Evolução da média salarial por ano:**
```js
db.funcionarios.aggregate([
  { $match: { dataAdmissao: { $type: "date" } } },
  { $group: { _id: { $year: "$dataAdmissao" }, media_salarial: { $avg: "$salario" }, total_funcionarios: { $sum: 1 } } },
  { $sort: { "_id": 1 } },
  { $project: { _id: 0, ano: "$_id", media_salarial: 1, total_funcionarios: 1 } }
])
```

### 3.4 Conclusão
A análise da empresa Momento mostra que há equilíbrio entre funcionários com cônjuges e filhos registrados (7 em cada grupo). Irene Adler possui o maior tempo de casa (admissão em 1980), enquanto Bianca Costa de Melo é a mais recente. A década de 1990 foi um período de maior expansão, com 11 contratações.  

A média salarial evoluiu de forma desigual ao longo dos anos, alcançando pico em 1996 (R$30.966,67) e diminuindo gradualmente nas décadas seguintes, indicando mudanças nas políticas de remuneração e estratégias de contratação da empresa.