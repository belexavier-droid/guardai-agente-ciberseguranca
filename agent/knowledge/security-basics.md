# Fundamentos de Segurança da Informação

## Conceitos Centrais
* **Vulnerabilidade:** Fraqueza ou falha em um sistema, código ou configuração que pode ser explorada (ex.: ausência de validação de entrada gerando SQL Injection).
* **Ameaça:** Qualquer agente, evento ou ação potencial capaz de explorar uma vulnerabilidade e causar dano.
* **Risco:** Probabilidade de uma ameaça explorar uma vulnerabilidade combinada ao impacto que isso causaria ao negócio.

## Tríade CIA (CID)
* **Confidencialidade:** Garantir que a informação seja acessada apenas por pessoas ou sistemas autorizados.
* **Integridade:** Assegurar que os dados não sejam alterados ou destruídos de forma não autorizada.
* **Disponibilidade:** Garantir que sistemas e dados estejam acessíveis sempre que necessários pelos usuários legítimos.

## Boas Práticas Defensivas
* **Validação e Sanitização:** Nunca confiar em entradas do usuário; utilizar consultas parametrizadas (*Prepared Statements*).
* **Princípio do Menor Privilégio:** Conceder apenas as permissões estritamente necessárias para cada usuário ou serviço.
* **Defesa em Profundidade:** Aplicar múltiplas camadas de proteção (firewall, WAF, monitoramento e atualizações constantes).
