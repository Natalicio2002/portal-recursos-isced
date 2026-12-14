# Evidências de Testes CRUD

**Autor:** Estudante B (Engenheiro de Testes CRUD)
**API testada:** https://jsonplaceholder.typicode.com

## 1. POST: criar recurso

**Pedido:** `POST /posts` com `Content-Type: application/json`

```json
{
  "title": "Aviso Académico - Programação VI",
  "body": "Entrega da Ficha Prática 2 até sexta-feira.",
  "userId": 1
}
```

**Resposta:** `201 Created`, com o recurso devolvido e um novo `id` (101).

## 2. PUT: substituição completa

**Pedido:** `PUT /posts/1`

```json
{
  "id": 1,
  "title": "Título Substituído",
  "body": "Corpo substituído por completo.",
  "userId": 1
}
```

**Resposta:** `200 OK`, com o recurso completo substituído.

## 3. PATCH: atualização parcial

**Pedido:** `PATCH /posts/1`

```json
{ "title": "Título Actualizado" }
```

**Resposta:** `200 OK`, com o recurso e apenas o título alterado.

## 4. DELETE: eliminação

**Pedido:** `DELETE /posts/1`

**Resposta:** `200 OK` com corpo vazio `{}`. Nota: a teoria refere 204 No Content como resposta típica; este serviço devolveu 200.

## 5. Erro de sintaxe JSON

**Pedido:** `POST /posts` com corpo mal formado (aspas simples).

**Resposta observada:** COLA_AQUI_O_CODIGO_OBSERVADO

Um JSON com aspas simples é inválido porque a especificação exige aspas duplas. Um servidor real rejeita o pedido com `400 Bad Request`.

## 6. Idempotência: POST vs PUT

- **POST não é idempotente.** Cada pedido cria um novo recurso, por isso repetir o mesmo POST num servidor real criaria registos duplicados.
- **PUT é idempotente.** Substitui o recurso por completo com os mesmos dados, por isso repetir o pedido deixa o servidor no mesmo estado final.
- **DELETE é idempotente.** Depois de apagado, apagar de novo mantém o recurso inexistente.
- **PATCH pode ou não ser idempotente**, dependendo da implementação.
