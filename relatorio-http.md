# Relatório de Análise HTTP

**Autor:** Estudante A (Analista de Protocolo HTTP)
**API testada:** https://jsonplaceholder.typicode.com

## 1. Pedidos realizados

| # | Método | URL | Código de estado | Observação |
|---|--------|-----|------------------|------------|
| 1 | GET | /users | 200 OK | Devolveu a lista completa de utilizadores em JSON |
| 2 | GET | /users/1 | 200 OK | Devolveu um único utilizador em JSON |
| 3 | HEAD | /users/1 | 200 OK | Devolveu apenas cabeçalhos, sem corpo |
| 4 | GET | /users/9999 | 404 Not Found | Recurso inexistente, corpo vazio ({}) |

## 2. Cabeçalhos observados

- **Content-Type:** application/json; charset=utf-8 (confirma que o corpo da resposta está em formato JSON).
- **Cache-Control:** COLA_AQUI_O_VALOR_OBSERVADO (indica se e durante quanto tempo a resposta pode ser guardada em cache, reduzindo pedidos repetidos ao servidor).

## 3. Funções dos cabeçalhos

- **Content-Type** informa o destinatário sobre o formato do corpo da mensagem, para que saiba como o interpretar.
- **Cache-Control** define as regras de armazenamento em cache da resposta, o que reduz a latência e a carga no servidor.

## 4. Diferença entre GET e HEAD

O HEAD devolve o mesmo código e os mesmos cabeçalhos do GET, mas sem corpo. É útil para verificar se um recurso existe ou qual o seu tamanho.

## 5. Questões de reflexão

**1. Porque motivo, apesar de os pedidos POST, PUT e DELETE terem sucesso, um GET posterior não mostra os dados alterados?**

O JSONPlaceholder é uma API de teste que apenas **simula** as operações de escrita. Responde com os códigos e corpos esperados, mas não altera a base de dados real, que é partilhada e pública. Por isso, um GET posterior devolve sempre os dados originais.

**2. Que restrição da arquitetura REST garante que o servidor não precisa de memorizar o pedido anterior?**

A restrição **sem estado (stateless)**. Cada pedido contém toda a informação necessária para ser processado, e o servidor não guarda o contexto da sessão entre pedidos. Isto facilita a escalabilidade e a recuperação de falhas.
