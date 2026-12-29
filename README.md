# sonda

Vigia de fora o `sistema.cloudmarket.com.br` a cada 5 minutos (ALARME-1 do Cloud Market OS):
`/api/v1/health` com o banco ok, `/login` com 200 e certificado com 14 dias ou mais.
Cada checagem tenta 3 vezes antes de falhar. Quando falha, o GitHub manda e-mail para a conta dona do repositório.

Público de propósito: repositório público não gasta a cota de minutos de Actions. Não há segredo aqui.
