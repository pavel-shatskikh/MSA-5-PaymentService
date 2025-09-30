# State machine

| Исходное состояние      | Переходное состояние    | Событие                                                                                                |
|-------------------------|-------------------------|--------------------------------------------------------------------------------------------------------|
| `NEW`                   | `AUTHORIZING`           | `EVENT_PAYMENT_CREATED`                                                                                |
| `AUTHORIZING`           | `AUTHORIZED`            | `EVENT_AUTH_OK`                                                                                        |
| `AUTHORIZING`           | `CANCELLED`             | `EVENT_AUTH_FAIL_RETRY_EXHAUSTED` не смогли захолдировать                                              |
| `AUTHORIZED`            | `FRAUD_CHECKING`        | `EVENT_START_FRAUD_CHECK`                                                                              |
| `FRAUD_CHECKING`        | `APPROVED`              | `EVENT_FRAUD_ALLOW`                                                                                    |
| `FRAUD_CHECKING`        | `CANCELLED`             | `EVENT_FRAUD_DENY` → RELEASE_AUTHORIZATION                                                             |
| `FRAUD_CHECKING`        | `WAITING_MANUAL_REVIEW` | `EVENT_FRAUD_REVIEW`                                                                                   |
| `WAITING_MANUAL_REVIEW` | `APPROVED`              | `EVENT_REVIEW_ALLOW`                                                                                   |
| `WAITING_MANUAL_REVIEW` | `CANCELLED`             | `EVENT_REVIEW_DENY` → последующее: `RELEASE_AUTHORIZATION`                                             |
| `WAITING_MANUAL_REVIEW` | `APPROVED`              | `EVENT_CUTOFF_EXPIRED` таймер истёк, авто-разрешение                                                   |
| `AUTHORIZED`            | `CANCELLED`             | `EVENT_USER_CANCEL_BEFORE_CAPTURE` -> RELEASE_AUTHORIZATION                                            |
| `APPROVED`              | `CAPTURING`             | `EVENT_START_CAPTURE`                                                                                  |
| `CAPTURING`             | `CAPTURED`              | `EVENT_CAPTURE_OK`                                                                                     |
| `CAPTURING`             | `CANCELLED`             | `EVENT_CAPTURE_FAIL_RETRY_EXHAUSTED` -> RELEASE_AUTHORIZATION                                          |
| `CAPTURED`              | `PAYOUT_PENDING`        | `EVENT_START_PAYOUT`                                                                                   |
| `PAYOUT_PENDING`        | `PAID_OUT`              | `EVENT_PAYOUT_OK`                                                                                      |
| `PAYOUT_PENDING`        | `COMPENSATING_REFUND`   | `EVENT_PAYOUT_FAIL_RETRY_EXHAUSTED`                                                                    |
| `COMPENSATING_REFUND`   | `REFUNDED`              | `EVENT_REFUND_OK`                                                                                      |
| `COMPENSATING_REFUND`   | `FAILED`                | `EVENT_REFUND_FAIL_RETRY_EXHAUSTED` требуется ручная обработка, SLA alert                              |
| `AUTHORIZED`            | `FAILED`                | `EVENT_SYSTEM_ERROR` необрабатываемая ошибка — будет компенсирована отдельным воркером release/timeout |
| `CAPTURED`              | `COMPENSATING_REFUND`   | `EVENT_POST_FACTO_FRAUD_DENY` поздний отказ антифрода — мгновенный возврат                             |
