# Relatório Empresa Momento

## 6. Operações de Atualização
**Descrição:** A empresa está em crescimento e implementou mudanças estratégicas em departamentos, funcionários e suprimentos.

### 6.1 Informações Gerais
- **Novo departamento criado:** Inovações, alocado no escritório Wayne Offices.  
- **Funcionários transferidos para Inovações:** Valli Stark e Diana Lorentz.  
- **Reajuste salarial:** Todos os funcionários do departamento de Tecnologia receberam aumento de 10%.  
- **Promoção:** Bruce Ernst promovido a Senior Web Developer com salário de $5.000.  
- **Novo suprimento em Wayne Offices:** 15 Headsets a $150 cada.  
- **Aposentadoria:** Todos os funcionários contratados antes de 1990 foram removidos.

### 6.2 Metodologia
Foram utilizados métodos como `insertOne`, `updateOne`, `updateMany`, `deleteMany` e `$push` no MongoDB para gerenciar departamentos, funcionários e suprimentos, garantindo precisão e consistência nas atualizações.

### 6.3 Scripts Utilizados

**1. Criar departamento Inovações:**
```js
db.departamentos.insertOne({
  nome: "Inovações",
  escritorio: ObjectId('5f8b3f3f9b3e0b3b3c1e3e3e')
})
```

**2. Transferir funcionários para Inovações:**
*Executado manualmente:* Valli Stark e Diana Lorentz.

**3. Reajuste salarial no departamento de Tecnologia:**
```js
db.funcionarios.updateMany(
  { departamento: ObjectId("85992103f9b3e0b3b3c1fe74") },
  [ { $set: { salario: { $multiply: ["$salario", 1.10] } } } ]
)
```

**4. Promoção de Bruce Ernst:**
```js
db.funcionarios.updateOne(
  { nome: "Bruce Ernst" },
  { $set: { cargo: "Senior Web Developer", salario: 5000 } }
)
```

**5. Adicionar suprimento em Wayne Offices:**
```js
db.escritorios.updateOne(
  { nome: "Wayne Offices" },
  { $push: { suprimentos: { item: "Headsets", quantidade: 15, precoUnitario: 150 } } }
)
```

**6. Aposentar funcionários contratados antes de 1990:**
```js
db.funcionarios.deleteMany({ dataAdmissao: { $lt: ISODate("1990-01-01") } })
```

### 6.4 Conclusão
As ações recentes refletem uma reorganização estratégica da empresa, com foco em inovação, valorização de talentos e eficiência operacional. A criação do departamento Inovações e a realocação de funcionários demonstram o incentivo a projetos estratégicos. O reajuste salarial e a promoção de colaboradores reforçam a valorização do capital humano. A atualização de suprimentos e a aposentadoria de funcionários antigos contribuem para otimizar recursos e alinhar a equipe às novas políticas da empresa.