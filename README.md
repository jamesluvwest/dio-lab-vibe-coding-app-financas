# dio-lab-vibe-coding-app-financas
# 💸 FinChat AI — App de Organização de Finanças Pessoais com Vibe Coding

Projeto desenvolvido para o desafio **App de Organização de Finanças Pessoais com Vibe Coding** da **DIO**, aplicando o conceito de *Vibe Coding* para estruturar um protótipo de controle financeiro guiado por linguagem natural no **Lovable**.

---

## 🎯 Resumo do Conceito do App

O **FinChat AI** ("Finanças no Papo") é um aplicativo de controle financeiro pessoal pensado para substituir planilhas e formulários manuais por uma conversa simples em português com o **Fin (Agente Financeiro)**.

### Funcionalidades Projetadas
- **Chat em Linguagem Natural:** Registro rápido de receitas e despesas via conversa (ex: *"Gastei R$ 45 no mercado"*).
- **Classificação Automática:** Categorização inteligente das transações (Alimentação, Transporte, Salário, etc.).
- **Visão Geral (Dashboard):** Exibição clara de Receitas, Despesas e Saldo Atual.
- **Metas Financeiras:** Criação e acompanhamento visual de objetivos financeiros.
- **Relatórios e Dicas:** Visualização de gastos por categoria e recomendações práticas de economia.

---

## 📝 Prompt Final Utilizado (PRD)

```markdown
Crie um aplicativo web completo e funcional de Organização de Finanças Pessoais baseado em conversas naturais, em português (Brasil), com visual moderno, limpo e responsivo.

## Visão Geral e Problema
O aplicativo substitui planilhas e formulários manuais por um chat inteligente. O usuário controla tudo conversando naturalmente com um Agente Financeiro, ideal para iniciantes que desistem de apps financeiros tradicionais por serem burocráticos.

## Identidade e Visual
- Nome do App: **FinChat AI**
- Interface clara, intuitiva e acessível (alto contraste, botões visíveis e linguagem simples).
- Layout dividido em abas ou painéis integrados: Chat com o Agente, Visão Geral (Dashboard), Metas Financeiras e Relatórios.

## Funcionalidades Obrigatórias
1. **Chat Interativo com Agente Financeiro:**
   - Campo de mensagem funcional onde o usuário digita frases como *"Recebi R\$ 3.000 de salário"*, *"Gastei R\$ 45 no mercado"* ou *"Criar meta de R\$ 1.000 para viagem"*.
   - O agente responde com tom educativo, amigável e motivador, confirmando o registro e atualizando os dados da tela em tempo real.
   - Inclua sugestões rápidas de mensagens (botões clicáveis) para facilitar o teste.
2. **Classificação Automática e Extrato:**
   - Identifica automaticamente se é receita ou despesa e categoriza (ex: Alimentação, Transporte, Lazer, Moradia, Salário).
   - Lista as transações recentes com opção de filtrar ou excluir.
3. **Dashboard Resumido:**
   - Cards mostrando **Receitas**, **Despesas** e **Saldo Atual**, atualizados dinamicamente conforme o uso do chat.
4. **Metas Financeiras:**
   - Área visual com barras de progresso para acompanhar objetivos (ex: Reserva de Emergência).
   - Permite criar novas metas tanto pelo chat quanto por um botão dedicado.
5. **Relatórios e Dicas de Economia:**
   - Gráfico simples (pizza ou barras) mostrando os gastos por categoria.
   - Um bloco de "Dicas do Agente" com sugestões práticas de economia baseadas nos gastos registrados.

Popule o app com alguns dados iniciais fictícios de exemplo para que os gráficos e o saldo já apareçam preenchidos ao abrir.
```

---

## 🖼️ Protótipo e Interações com a IA

<img width="1361" height="511" alt="picture 1" src="https://github.com/user-attachments/assets/f7a792df-45c3-4c18-a7c7-9b471e14344d" />
<img width="1359" height="509" alt="picture 2" src="https://github.com/user-attachments/assets/b7b70ac9-a270-433a-a55b-d77cb6304ec0" />


---

## 🧠 Reflexão sobre o Processo

- **O que funcionou bem?**
  Estruturar um PRD completo e detalhado logo na primeira mensagem permitiu que o Lovable gerasse toda a interface, o agente conversacional, as abas de navegação e os dados iniciais de exemplo de uma só vez.
- **O que não funcionou como o esperado?**
  Os créditos gratuitos da plataforma acabaram rapidamente durante os testes e ajustes de build, além de a IA do app depender de créditos ativos para responder às mensagens dentro do chat simulado.
- **O que aprendi sobre conversar com IAs?**
  Aprendi que, no *Vibe Coding*, investir tempo preparando um briefing claro, bem estruturado e com contexto definido antes de interagir com a ferramenta evita retrabalho e aproveita muito melhor os limites gratuitos da plataforma.
