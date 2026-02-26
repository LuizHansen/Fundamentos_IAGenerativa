# Relatório – Classificador Production Ready

## 1. Objetivo

O objetivo deste projeto foi transformar um classificador simples baseado em LLM em uma versão mais robusta e preparada para um ambiente de produção.

A proposta incluiu implementar validações, tratamento de erros e testes controlados para garantir maior confiabilidade no sistema.

---

## 2. Melhorias Implementadas

Foram implementadas as seguintes melhorias:

### 2.1 Parser JSON

Foi criada uma função para realizar o parsing seguro da resposta retornada pelo modelo, garantindo que o formato esteja correto antes de qualquer processamento.

Função implementada:
- `parse_json()`

---

### 2.2 Tratamento de JSON inválido

Foi adicionado tratamento de exceção para capturar erros de `JSONDecodeError`, evitando que a aplicação quebre caso o modelo retorne um JSON malformado.

Foi criada uma exceção personalizada:
- `ValidationError`

---

### 2.3 Validação de Campo Obrigatório

O sistema verifica se o campo `"categoria"` está presente na resposta do modelo.

Função implementada:
- `validate_required_field()`

---

### 2.4 Validação Contra Lista Permitida

Foi implementada uma validação para garantir que o modelo não retorne categorias inventadas.

Categorias permitidas:
- Suporte
- Vendas
- Financeiro
- Geral

Função implementada:
- `validate_allowed_category()`

---

### 2.5 Fallback Seguro

Foi criado um mecanismo de fallback para garantir que o sistema continue funcionando mesmo em caso de erro.

Quando ocorre qualquer falha de validação, o sistema retorna:

```json
{
  "categoria": "Geral",
  "erro": true
}
```
## 3. Testes Comparativos

Foram realizados testes com:

- 10 repetições por temperatura
- 3 temperaturas diferentes: 0.0, 0.5 e 1.0
- Mensagem utilizada: "Quero cancelar minha assinatura"

### 3.1 Resultados Observados

#### Temperatura 0.0
- Resultado consistente nas 10 execuções
- Nenhuma variação de categoria
- Nenhum fallback acionado
- Modelo altamente determinístico

#### Temperatura 0.5
- Pequena variação em algumas execuções
- Eventuais diferenças de formatação
- Validação garantiu estabilidade do sistema
- Fallback acionado apenas quando necessário

#### Temperatura 1.0
- Maior variabilidade nas respostas
- Algumas respostas vieram com pequenas inconsistências
- Em casos de JSON malformado, o fallback foi acionado corretamente
- Sistema não quebrou em nenhuma execução

---

## 4. Análise Técnica

Observou-se que:

- Temperaturas baixas produzem respostas mais determinísticas
- Temperaturas altas aumentam criatividade e risco de erro estrutural
- O parser + validação impedem falhas críticas
- O fallback garante resiliência

O sistema está protegido contra:

- JSON inválido
- Categoria inexistente
- Campo ausente
- Erros inesperados

---

## 5. Conclusão

O classificador agora pode ser considerado "Production Ready", pois:

- Não quebra diante de erro do modelo
- Valida todas as respostas antes de utilizá-las
- Possui fallback seguro
- Foi testado sob diferentes níveis de aleatoriedade
- Demonstra comportamento estável em múltiplas execuções

A arquitetura implementada garante robustez e previsibilidade,
mesmo utilizando modelos probabilísticos como LLMs.
