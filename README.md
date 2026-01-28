# 📊 Guia Completo - Painel Filament Bravelle

## Bem-vindo ao Painel de Gestão de Tráfego Pago e Marketing Automotivo!

Este documento explica como usar o painel Filament da **Bravelle** para gerenciar leads, clientes, projetos e campanhas de marketing automotivo com tráfego pago.

---

## 🎯 O que é este Painel?

O **Painel Filament** é uma plataforma centralizada para gerenciar:

- **Leads** - Primeiros contatos de potenciais clientes
- **Clientes** - Leads convertidos que fecharam negócio
- **Projetos** - Atividades pós-venda e gestão de serviços
- **Reuniões** - Agendamento de encontros comerciais
- **Vendas** - Acompanhamento de receita e transações
- **Relatórios** - Gráficos e métricas de desempenho

---

## 🏠 Dashboard Principal

Ao fazer login em `/admin`, você verá:

### **Widgets de Visão Geral**
- 📈 **Estatísticas de Leads**: Total, conversão, taxas
- 💰 **Receita**: MRR, Ticket médio, 6 meses histórico
- 🛑 **Itens Atrasados**: Tasks pendentes
- 📊 **Gráficos Interativos**: Estágios do funil, clientes por mês, segmentos

---

## 📧 Navegação Principal

### **Menu Esquerdo - Grupos de Navegação**

#### 🔴 **CRM**
- **Leads** - Gerenciar prospects no funil comercial
- **Clientes CRM** - Apenas leads que já fecharam venda
- **Reuniões** - Agendar e acompanhar encontros

#### 🟠 **Projetos & Serviços**
- **Projetos** - Gestão pós-venda e execução
- **Quadro Kanban** - Visualizar status em colunas
- **Vendas** - Registro de transações

#### 👥 **Administração**
- **Usuários Admin** - Gerenciar acesso
- **Moderadores** - Gerenciar time de moderadores

---

## 🎚️ O Funil de Vendas (Leads)

### **Etapas do Funil (Stages)**

Todo lead passa por estas etapas:

```
1. Novo Lead
   ↓
2. Qualificado
   ↓
3. Diagnóstico
   ↓
4. Reunião
   ↓
5. Proposta
   ↓
6. Negociação
   ↓
7. Fechado ✅ (Vira Cliente Automaticamente)
   
OU

7. Perdido ❌ (Encerrado sem sucesso)
```

### **Criando um Novo Lead**

1. Acesse **CRM → Leads**
2. Clique no botão **"+ Criar"**
3. Preencha os dados principais:
   - **Nome do Lead**: Empresa/Pessoa
   - **Etapa do Funil**: Começa em "Novo Lead"
   - **Segmento**: Escolha o tipo de negócio automotivo
   - **Origem**: Ex: Google Ads, Facebook, Indicação
   - **Responsável**: Quem gerencia este lead
   - **Valor Estimado**: Quanto pode fechar

4. Preencha informações de contato:
   - Telefone
   - Instagram (importante para automotive)
   - Cidade/Região

5. Clique em **"Salvar"**

### **Promovendo um Lead através do Funil**

1. Abra o lead em **CRM → Leads**
2. Edite a **"Etapa do Funil"**
3. Rascunhe a proposta, reúna informações, negocie
4. Quando fechar a venda, mude para **"Fechado"**

**⤴️ Importante:** Quando um lead é marcado como **"Fechado"**, o sistema automaticamente:
- ✅ Cria um **Cliente** (em Clientes CRM)
- ✅ Cria um **Projeto** associado (em Projetos)
- ✅ Registra data de conversão

---

## 💼 Clientes CRM

### **O que são Clientes CRM?**

**Clientes CRM** são apenas os leads que já **fecharam negócio**. Não aparecem outros leads aqui.

### **Como Visualizar Clientes**

1. Acesse **CRM → Clientes CRM**
2. Você verá uma tabela com:
   - ID do cliente
   - Nome da empresa
   - Segmento automotivo
   - Status (Ativo, Em Risco, Cancelado)
   - MRR (Monthly Recurring Revenue)
   - Responsável

### **Editando um Cliente**

1. Clique em um cliente na tabela
2. Você pode atualizar:
   - **Status da Conta**: Ativo/Em Risco/Cancelado
   - **Gerente de Contas**: Responsável pós-venda
   - **MRR/Ticket Médio**: Revise o valor contratado
   - **Notas Comerciais**: Histórico, observações
   - **Contato**: Telefone, Instagram, cidade

3. Clique em **"Salvar"**

### **❌ Por que não consigo criar clientes diretamente?**

**Resposta:** Clientes são criados **automaticamente** quando você marca um lead como "Fechado". 

Isso garante que:
- ✅ Todo cliente tem um lead associado
- ✅ Histórico completo de conversão
- ✅ Dados consistentes e rastreáveis

---

## 📊 Projetos & Gestão Pós-Venda

### **O que é um Projeto?**

Quando um lead fecha (**Fechado**), cria-se automaticamente um **Projeto**. Isto rastreia a execução do serviço.

### **Acessando Projetos**

1. Acesse **Projetos & Serviços → Projetos**
2. Você verá:
   - Empresa/cliente
   - Segmento
   - Responsável
   - Status da proposta
   - Valor proposto

### **Status da Proposta**

Cada projeto tem um estado:
- 🟡 **Pendente** - Aguardando assinatura
- 📤 **Enviada** - Enviada ao cliente
- 🎤 **Apresentada** - Apresentado verbalmente
- ✅ **Aprovada** - Cliente aprovou
- ❌ **Rejeitada** - Cliente recusou

### **Usando o Quadro Kanban**

Para visualização mais intuitiva:

1. Vá para **Projetos & Serviços → Quadro Kanban**
2. Você verá colunas:
   - 🧠 **Brainstorm** - Ideação
   - 📋 **A Fazer** - Tasks pendentes
   - ⚙️ **Em Andamento** - Trabalho em progresso
   - 📞 **Reunião Agendada** - Awaiting meeting
   - 🎤 **Proposta Comercial** - Com proposta
   - ✅ **Concluído** - Finalizado

3. Arraste projetos entre colunas conforme progresso

---

## 📈 Segmentos Automotivos

Seu sistema trabalha com 11 segmentos:

1. **Concessionárias** - Vendas de veículos
2. **Estética Automotiva** - Limpeza, polimento, proteção
3. **Lava Jato** - Lavagem de veículos
4. **Autopeça** - Vendas de peças e acessórios
5. **Mecânica** - Serviços mecânicos
6. **Lanternagem** - Reparo de carroceria
7. **Capotaria** - Estofamento, pintura interior
8. **Borracharia** - Pneus e rodas
9. **Guincho** - Serviço de reboque
10. **Loja de Som Automotivo** - Áudio personalizado
11. **Revendedor** - Revendedor de serviços

---

## 📞 Reuniões & Agendamentos

### **Criar uma Reunião**

1. Acesse **CRM → Reuniões**
2. Clique em **"+ Criar"**
3. Preencha:
   - Cliente/Lead associado
   - Data e hora
   - Tipo (Apresentação, Negociação, Follow-up)
   - Notas
   - Participantes

4. Salve

### **Acompanhamento**

As reuniões aparecem no dashboard e você recebe lembretes.

---

## 📊 Dashboard & Gráficos

### **Widgets Principais**

#### 🎚️ Funil (Stages)
Mostra quantos leads estão em cada etapa:
- Novo → Qualificado → ... → Fechado
- Identifica gargalos

#### 👥 Clientes por Mês
Gráfico de conversão temporal - quantos clientes por mês?

#### 💰 Receita (6 meses)
Histórico de MRR - tendência de crescimento

#### 🏢 Por Segmento
Qual segmento gera mais receita?

#### 🎤 Status de Propostas
Quantas propostas em cada status?

#### 📅 Novos Clientes/Mês
Métrica de crescimento

---

## 🔑 Fluxo Completo de Um Negócio

### **Exemplo: Estética Automotiva em São Paulo**

```
Padrão de Tráfego:
1️⃣ Lead entra via Facebook Ads
   → Cria em CRM → Leads
   → "Novo Lead" em SP

2️⃣ Equipe qualifica
   → Muda para "Qualificado"
   → Pesquisa interesse, orçamento

3️⃣ Diagnóstico
   → Muda para "Diagnóstico"
   → Define escopo do serviço

4️⃣ Reunião de Apresentação
   → Muda para "Reunião"
   → Apresenta proposta

5️⃣ Envia Proposta Comercial
   → Muda para "Proposta"
   → Aguarda resposta

6️⃣ Negocia Valores
   → Muda para "Negociação"
   → Ajusta preço se necessário

7️⃣ Fecha Venda! 🎉
   → Muda para "Fechado"
   → Sistema AUTOMATICAMENTE cria:
      - Cliente em "Clientes CRM"
      - Projeto em "Projetos"

8️⃣ Gerencia Implementação
   → Move projeto no Kanban
   → De "A Fazer" → "Em Andamento" → "Concluído"

9️⃣ Registra Venda
   → Cria registro em "Vendas"
   → Confirma valor pago
```

---

## 💡 Dicas & Boas Práticas

### **Para Máxima Eficiência:**

1. ✅ **Atualize Status Regularmente**
   - Mantenha leads atualizados
   - Não deixe "Novo Lead" parado

2. ✅ **Use Notas Comerciais**
   - Registre histórico de contatos
   - Facilita handoff entre times

3. ✅ **Segmente por Origem**
   - Rastreie which channels convertem mais
   - "Google Ads", "Facebook", "Indicação", etc

4. ✅ **Revise MRR Regularmente**
   - Atualizar valores conforme contrato
   - Acompanhar churn e growth

5. ✅ **Use Kanban para Execução**
   - Melhor que planilha para gestão visual
   - Todos veem o que precisa fazer

---

## 👥 Roles & Permissões

### **Admin**
- Acesso total: Leads, Clientes, Projetos, Usuários
- Pode criar/editar/deletar
- Vê todos os painéis

### **Moderador**
- Acesso limitado: Leads, Clientes (vizualizacao)
- Pode gerenciar Projetos
- Vê painel separado em `/moderador`

---

## 🆘 Troubleshooting

### **"Não consigo criar cliente"**
✅ Isso é intencional! Clientes são criados quando lead fecha. Vá para Leads, mude status para "Fechado".

### **"Lead não aparece em Clientes"**
✅ Check: O status do lead é "Fechado"? Se sim, aguarde página recarregar. Se não, mude-o.

### **"Preciso restaurar um cliente"**
✅ Edite o lead original, mude de "Fechado" para outro status. O cliente será preservado para referência.

### **"Não vejo todos os leads"**
✅ Verifique filtros ativos na tabela. Clique em "Filtros" e limpe seleções.

---

## 📞 Suporte

Para dúvidas técnicas ou ajustes no painel:

- **Email**: support@bravelle.online
- **Docs**: Leia comentários no código da resource
- **Panel**: Explore os botões - a maioria tem tooltips helpful

---

## 🚀 Próximos Passos

1. ✅ Importe seus leads atuais
2. ✅ Configure segmentos de clientes
3. ✅ Treie a equipe no fluxo do funil
4. ✅ Comece a rastrear resultados
5. ✅ Otimize based em dados

---
