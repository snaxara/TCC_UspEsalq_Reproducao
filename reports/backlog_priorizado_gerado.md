# Backlog Priorizado - Aplicativo Bancário

**Data de Geração:** 23/04/2026 13:06  
**Total de Avaliações Analisadas:** 828  
**Modelo LLM Utilizado:** gpt-4o

---

## Resumo Executivo

Este relatório apresenta a priorização de funcionalidades do aplicativo bancário baseada em **828 avaliações negativas** de usuários reais.

### Distribuição de Categorias

| Categoria | Quantidade | Porcentagem | Severidade Média | Prioridade |
|:----------|:-----------|:------------|:-----------------|:-----------|
| Performance | 489 | 59.1% | 1.46/5 | ALTA |
| Login/Autenticação | 224 | 27.1% | 1.42/5 | ALTA |
| Segurança | 22 | 2.7% | 1.32/5 | ALTA |
| PIX | 68 | 8.2% | 1.75/5 | ALTA |
| Pagamentos/Boletos | 57 | 6.9% | 1.53/5 | MÉDIA |
| Questões geográficas | 12 | 1.4% | 1.00/5 | MÉDIA |
| Interface/Usabilidade | 151 | 18.2% | 1.72/5 | MÉDIA |
| Empréstimos/Crédito | 56 | 6.8% | 1.48/5 | MÉDIA |
| Placas/Veículos | 1 | 0.1% | 1.00/5 | MÉDIA |
| Atendimento | 85 | 10.3% | 1.22/5 | MÉDIA |
| Saldo/Extrato | 39 | 4.7% | 1.38/5 | MÉDIA |
| Cadastro/Conta | 25 | 3.0% | 1.32/5 | MÉDIA |
| Investimentos | 17 | 2.1% | 1.65/5 | MÉDIA |
| Outros | 79 | 9.5% | 1.38/5 | MÉDIA |
| Notificações | 19 | 2.3% | 2.11/5 | BAIXA |

---

## Detalhamento por Categoria

### 489. Performance (Prioridade: ALTA)

**Métricas:**
- Frequência: 489 avaliações (59.1% do total)
- Severidade Média: 1.46/5
- Score de Prioridade: 0.72

**Amostras de Avaliações:**

- "Não estou gostando desse aplicativo do banco tá travando demora pra abrir tava bom agora tá muito ruim vou cancelar minha conta só passou raiva não abre" (Score: 1/5)
- "Por muitas vezes trava. Como nesse momento. Tenho que fazer pagamento e.nào.consigo." (Score: 4/5)
- "O aplicativo não está funcionando só fica dizendo que a senha expirou e o aplicativo nem abre." (Score: 1/5)

**Ação Recomendada:**
- Executar profiling do app. Otimizar tempo de inicialização e identificar memory leaks.

---

### 224. Login/Autenticação (Prioridade: ALTA)

**Métricas:**
- Frequência: 224 avaliações (27.1% do total)
- Severidade Média: 1.42/5
- Score de Prioridade: 0.62

**Amostras de Avaliações:**

- "O aplicativo não está funcionando só fica dizendo que a senha expirou e o aplicativo nem abre." (Score: 1/5)
- "Não consigo entrar na minha conta" (Score: 1/5)
- "Não estou conseguindo acessar a minha conta está horrível" (Score: 3/5)

**Ação Recomendada:**
- Analisar taxa de falha no login. Revisar fluxo de recuperação de senha e biometria.

---

### 22. Segurança (Prioridade: ALTA)

**Métricas:**
- Frequência: 22 avaliações (2.7% do total)
- Severidade Média: 1.32/5
- Score de Prioridade: 0.53

**Amostras de Avaliações:**

- "Este aplicativo está impedindo de eu abrir uma conta no Santander primeira que é sobrepor aos outros aplicativos depois quer vasculhar o celular da gente todo e tenho que autorizar outros empresas par..." (Score: 1/5)
- "um lixo... bloqueio de poupança sem autorização e etc.." (Score: 1/5)
- "Pessimo app sempre trava e pede confirmação de senha de cartão deixando assim com duvidas se é o banco ou golpe !" (Score: 1/5)

**Ação Recomendada:**
- Revisar políticas de bloqueio. Implementar notificações proativas de segurança.

---

### 68. PIX (Prioridade: ALTA)

**Métricas:**
- Frequência: 68 avaliações (8.2% do total)
- Severidade Média: 1.75/5
- Score de Prioridade: 0.53

**Amostras de Avaliações:**

- "Bota a opção de persona as cores o tema do app. Ou deixa todo vermelho. Está feito. Como vou compartilhar meu Pix não tem a opção. Deixa o app melhor pelo amor de Deus" (Score: 2/5)
- "App simplesmente parou de funcionar não consigo receber e nem mandar pix não consigo sacar dinheiro na poupança e nem nda por favor arrume isso logo muita gente precisa dessas opções" (Score: 5/5)
- "Não recebo nenhuma notificação de pix" (Score: 1/5)

**Ação Recomendada:**
- Investigar logs de erro nas transações PIX. Revisar integração com BACEN e timeout de confirmação.

---

### 57. Pagamentos/Boletos (Prioridade: MÉDIA)

**Métricas:**
- Frequência: 57 avaliações (6.9% do total)
- Severidade Média: 1.53/5
- Score de Prioridade: 0.48

**Amostras de Avaliações:**

- "Por muitas vezes trava. Como nesse momento. Tenho que fazer pagamento e.nào.consigo." (Score: 4/5)
- "Péssimo! Os boletos DDA não são excluídos após o pagamento mensal. Por conta disso fiz um pagamento em duplicidade." (Score: 2/5)
- "Muita dificuldade para conseguir falar com atendente presencial Não tem suporte Péssimo atendimento online A gente liga nunca consegue resultado Não consigo emitir boleto de renegociação tentando fala..." (Score: 1/5)

**Ação Recomendada:**
- Revisar lógica de exclusão de boletos pagos no DDA. Implementar confirmação antes de pagamentos.

---

### 12. Questões geográficas (Prioridade: MÉDIA)

**Métricas:**
- Frequência: 12 avaliações (1.4% do total)
- Severidade Média: 1.00/5
- Score de Prioridade: 0.46

**Amostras de Avaliações:**

- "Quero mais opções. Falar para depositar na conta cambio não concretizado.Estou indignada pelo serviço de câmbio e opções do APP" (Score: 1/5)
- "Não estou satisfeito. Atualize-se!!! Este ID Santander é ultrapassado e está causando transtornos as pessoas. Estou em Portugal troquei meu número e o telefone quebrou não tenho como ir no Brasil só p..." (Score: 1/5)
- "Estou fora do brasil, mandei dinheiro pra minha conta quando fui fazer o pix estavam pedindo pra redefinir a senha por questão de segurança, ok. Quando fui tentar redefinir deu erro, diz que tenho que..." (Score: 1/5)

**Ação Recomendada:**
- Implementar modo de acesso para usuários no exterior. Revisar políticas de bloqueio geográfico.

---

### 151. Interface/Usabilidade (Prioridade: MÉDIA)

**Métricas:**
- Frequência: 151 avaliações (18.2% do total)
- Severidade Média: 1.72/5
- Score de Prioridade: 0.45

**Amostras de Avaliações:**

- "Bota a opção de persona as cores o tema do app. Ou deixa todo vermelho. Está feito. Como vou compartilhar meu Pix não tem a opção. Deixa o app melhor pelo amor de Deus" (Score: 2/5)
- "Se você esquecer agência ou conta tá lascado pq não tem como solicitar pra lembrar." (Score: 1/5)
- "Quando vamos cancelar um.servico o aplicativo nao funciona ." (Score: 1/5)

**Ação Recomendada:**
- Realizar testes de usabilidade com usuários reais. Revisar arquitetura de informação.

---

### 56. Empréstimos/Crédito (Prioridade: MÉDIA)

**Métricas:**
- Frequência: 56 avaliações (6.8% do total)
- Severidade Média: 1.48/5
- Score de Prioridade: 0.45

**Amostras de Avaliações:**

- "Ruim 👎até hoje não recebi meu cartão." (Score: 1/5)
- "libera nunca o cartão de crédito" (Score: 4/5)
- "Um lixo o nubank foi o único que libera cartão de crédito com limite na hora e não tem essas frescura." (Score: 2/5)

**Ação Recomendada:**
- Melhorar comunicação sobre limites e condições. Revisar fluxo de solicitação.

---

### 1. Placas/Veículos (Prioridade: MÉDIA)

**Métricas:**
- Frequência: 1 avaliações (0.1% do total)
- Severidade Média: 1.00/5
- Score de Prioridade: 0.42

**Amostras de Avaliações:**

- "Pessimo aplicativo, estou o dia todo tentando acessar meu financiamento de veículo e não consigo." (Score: 1/5)

**Ação Recomendada:**
- Revisar integração com DETRAN. Melhorar validação de dados de veículos e RENAVAM.

---

### 85. Atendimento (Prioridade: MÉDIA)

**Métricas:**
- Frequência: 85 avaliações (10.3% do total)
- Severidade Média: 1.22/5
- Score de Prioridade: 0.42

**Amostras de Avaliações:**

- "Péssimo Atendimento." (Score: 1/5)
- "Péssimo os telefones não funcionam e os atendentes educados" (Score: 1/5)
- "Já faz duas semanas que não consigo entrar no aplicativo diz q tenho q buscar uma agência" (Score: 1/5)

**Ação Recomendada:**
- Treinar equipe de suporte. Melhorar tempo de resposta no chat.

---

### 39. Saldo/Extrato (Prioridade: MÉDIA)

**Métricas:**
- Frequência: 39 avaliações (4.7% do total)
- Severidade Média: 1.38/5
- Score de Prioridade: 0.42

**Amostras de Avaliações:**

- "Simplesmente coloco dinheiro na conta e some do nada coloquei um dinheiro ontem pra pagar o cartão de crédito e o dinheiro sumiu e o pior tô só me individando" (Score: 1/5)
- "o dinhero esta sumido da conta" (Score: 3/5)
- "os extratos não atualizam" (Score: 4/5)

**Ação Recomendada:**
- Otimizar carregamento de histórico. Implementar cache local.

---

### 25. Cadastro/Conta (Prioridade: MÉDIA)

**Métricas:**
- Frequência: 25 avaliações (3.0% do total)
- Severidade Média: 1.32/5
- Score de Prioridade: 0.38

**Amostras de Avaliações:**

- "Faz tempo q espero ser cliente de vcs é vcs não me aprovam" (Score: 1/5)
- "Acabei de baixar o aplicativo e não consigo abrir uma conta salário" (Score: 1/5)
- "Esse aplicativo é muito ruim não tem nenhuma opção de encerramento de conta e o banco parece q fica obrigando o usuário a ficar com a conta e o usuário fica preso no aplicativo sem saber o q que fazer..." (Score: 1/5)

**Ação Recomendada:**
- Revisar fluxo de abertura de conta. Melhorar validação de documentos.

---

### 17. Investimentos (Prioridade: MÉDIA)

**Métricas:**
- Frequência: 17 avaliações (2.1% do total)
- Severidade Média: 1.65/5
- Score de Prioridade: 0.33

**Amostras de Avaliações:**

- "App simplesmente parou de funcionar não consigo receber e nem mandar pix não consigo sacar dinheiro na poupança e nem nda por favor arrume isso logo muita gente precisa dessas opções" (Score: 5/5)
- "Não consigo resgatar e reaplicar meus investimentos desde sexta-feira Aplicativo instável" (Score: 3/5)
- "um lixo... bloqueio de poupança sem autorização e etc.." (Score: 1/5)

**Ação Recomendada:**
- Melhorar interface de investimentos. Revisar comunicação de rendimentos.

---

### 79. Outros (Prioridade: MÉDIA)

**Métricas:**
- Frequência: 79 avaliações (9.5% do total)
- Severidade Média: 1.38/5
- Score de Prioridade: 0.32

**Amostras de Avaliações:**

- "péssimo" (Score: 1/5)
- "banco horrível tenho é ódio" (Score: 1/5)
- "Ruim demais" (Score: 1/5)

**Ação Recomendada:**
- Analisar casos específicos para identificar padrões.

---

### 19. Notificações (Prioridade: BAIXA)

**Métricas:**
- Frequência: 19 avaliações (2.3% do total)
- Severidade Média: 2.11/5
- Score de Prioridade: 0.27

**Amostras de Avaliações:**

- "Não recebo nenhuma notificação de pix" (Score: 1/5)
- "É bom gostei só as notificações de Pix não tem jeito já fiz de tudo e não resolve" (Score: 4/5)
- "Muito fraco não dá alerta de pix" (Score: 1/5)

**Ação Recomendada:**
- Revisar sistema de notificações push. Melhorar configurações de alertas.

---

## Próximos Passos

1. **Revisão Técnica:** Equipes técnicas devem analisar os problemas prioritários
2. **Planejamento de Sprint:** Incluir itens críticos no próximo ciclo de desenvolvimento
3. **Monitoramento Contínuo:** Acompanhar evolução das métricas após correções
4. **Comunicação com Usuários:** Responder avaliações negativas informando sobre correções

---

**Gerado automaticamente pelo sistema de Correlação Funcional de Sentimentos**  
**TCC: Simone Rossetti - Análise de Sentimentos em Apps Bancários**
