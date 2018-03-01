# Resumo
Concentração de Queries úteis e função utilizadas no dia-a-dia.

# Queries úteis

## Replica
### Descobrir todas tabelas e campos
```sql
select
	*
from
	information_schema.columns
where
	table_schema = 'public';
```

### Descobrir diferentes valores de enum
```sql
select unnest(enum_range(null :: ops."enum_TableName_type"));
```
### Current anticipated percentage
```sql
SELECT
sum((status = 'paid' and (original_payment_date)::DATE > current_date AND original_payment_date is not null) :: int
     * amount) :: decimal / nullif(sum(((coalesce(original_payment_date, payment_date))::DATE > current_date and
                           payment_method = 'credit_card') :: int * amount), 0)                      AS cur_anticipated_percentage
FROM "Payables"
WHERE company_id IN ('552288f18424ce061800018c');
```


## FINOPS
### Retornar trx que sofreram alerta de uma determinada company
### Alerta de ataque de cartão
```sql
select t.id,co.model,co.model_id,ct.started_at from live."Transactions" t
left join ops."ChronosObjects" co on co.model_id = t.id::varchar
left join ops."ChronosTasks" ct on ct.id=co.task_id
where 
t.company_id = '588b647a725263a81c3a6709' and
ct.task_name= 'AlertaAtaqueCartao';
```
### Alerta de ataque de chargeback
```sql
select * from ops."RepresentmentControl" where transaction_id=19931879;
```
**Obs.:Para generalizá-la, basta mudar o task_name e o company_id.**
