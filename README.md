# Integração nativa com o Asaas

Integração com o gateway de pagamento Asaas, em produção em uma plataforma de automações. O cliente só precisa informar o token da conta dele: a plataforma se integra ao Asaas automaticamente.

## O que a integração faz

- Ativa a conexão quando o cliente informa o token na plataforma;
- Cria a cobrança no Asaas;
- Cria a assinatura no Asaas;
- Vincula essa assinatura à assinatura na plataforma;
- Recebe de volta o status dos pagamentos por webhooks.

```mermaid
sequenceDiagram
    actor C as Cliente
    participant P as Plataforma
    participant A as Asaas
    C->>P: Informa o token do Asaas
    P->>A: Integra a conta
    P->>A: Cria a cobrança
    P->>A: Cria a assinatura
    P->>P: Vincula à assinatura da plataforma
    A-->>P: Envia o status do pagamento (webhook)
```

## Minha participação

- Mapeei os sistemas de pagamento;
- Criei e validei o protótipo da integração;
- Passei a solução validada para o desenvolvedor, que a levou para a versão nativa.

## Do protótipo à integração nativa

A ideia foi validada primeiro em um protótipo no n8n, que recebia eventos do Asaas por webhook, consultava o cliente e enviava as informações à plataforma. Depois, a integração passou a ser nativa.

![Protótipo do fluxo de webhooks no n8n](assets/fluxo-asaas.png)

O protótipo cobria os eventos de pagamento, pendência de pagamento e checkout pago, além de ter entradas para carrinho abandonado e novo cliente.

## Tecnologias

APIs REST · Webhooks · Asaas · n8n (protótipo)

*Código-fonte, endereços, credenciais, dados de clientes e detalhes proprietários foram omitidos.*
