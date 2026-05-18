# soat-billing-service

Servico de Orcamento e Pagamento: orcamentos, aprovacao, Mercado Pago e webhooks.

## Responsabilidades

- Persistir somente seus proprios dados.
- Expor REST apenas para operacoes do proprio contexto.
- Publicar e consumir eventos RabbitMQ para a Saga.
- Manter cobertura minima de 80%.
- Fazer deploy independente em Kubernetes.

## Banco

mongodb. Nenhum outro servico deve acessar este banco diretamente.

## Executar local

`powershell
docker compose up -d
npm install
npm run start:dev
`

## Saga

Consulte MICROSERVICES-REFATORACAO.md no repositorio original para o fluxo completo e compensacoes.