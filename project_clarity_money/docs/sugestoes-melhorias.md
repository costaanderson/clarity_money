# Sugestões de Melhorias — Bússola CRM

> Levantadas em outubro/2026. Organizadas por categoria e impacto estimado.

---

## UX — Ações destrutivas sem confirmação

- **Problema:** Deletar tarefa, evento, categoria, token de API e documento do cliente acontece imediatamente ao clicar no ícone de lixeira, sem dialog de confirmação. Um clique acidental perde o dado permanentemente.
- **Arquivos afetados:** `tarefas.lazy.tsx`, `agenda.lazy.tsx`, `categorias.lazy.tsx`, `configuracoes.lazy.tsx`, `client-detail.tsx`
- **Solução sugerida:** Adicionar `AlertDialog` do shadcn/ui antes de confirmar a mutação de delete.

---

## Donna / Briefing

- **Histórico de briefings:** O briefing gerado pela IA não é persistido de forma pesquisável. Se o usuário quiser reler o que a Donna disse sobre um cliente específico há 2 semanas, não tem como. Salvar o histórico de briefings e permitir navegação/busca por data ou cliente.
- **Documentos como contexto da Donna:** A tabela `documents` já armazena `extracted_text` dos arquivos enviados ao cliente, mas a Donna ainda não usa esse conteúdo como contexto ao gerar o briefing — só lê Drive e Google Calendar. Passar `extracted_text` dos documentos do cliente como contexto adicional para a IA.

---

## Clientes

- **Busca e filtros:** Sem campo de busca por nome ou filtro por categoria/estágio na lista de clientes. Com 50+ clientes fica difícil navegar.
- **Exportação:** Sem exportação CSV ou PDF da carteira completa ou de um cliente específico, útil para relatórios e reuniões com o cliente.

---

## Tarefas

- **Prioridade:** Sem campo de prioridade (alta/média/baixa). Todas as tarefas aparecem no mesmo nível visual.
- **Tarefas recorrentes:** Tarefas que se repetem mensalmente (ex.: "ligar para o cliente X") precisam ser criadas manualmente toda vez. Suporte a recorrência pouparia trabalho operacional.

---

## Pipeline

- **Histórico de movimentação:** Sem registro de quando o cliente passou de um estágio para outro. Não é possível saber quanto tempo um lead ficou em "proposta" antes de fechar.
- **Valor financeiro por card:** Sem AUM, ticket ou receita prevista por cliente no kanban — informação central para um CRM financeiro. Permitiria ordenar e filtrar o pipeline por valor.

---

## Performance / Técnico

- **Paginação em `listClients`:** A função retorna todos os clientes de uma vez sem paginação. Com volume crescente, a query e o render vão ficar lentos.
- **Cache de dados estáticos:** Categorias e a lista de clientes usada em selects são recarregadas frequentemente. Definir `staleTime` mais longo no React Query para esses dados que mudam pouco.

---

## Implementadas

| Data | Melhoria |
|------|----------|
| Out/2026 | Donna lê subpastas do Drive (`Clientes_ativos → {Cliente} → transcrição`) |
| Out/2026 | Briefing com horários corretos no fuso America/Sao_Paulo |
| Out/2026 | Pipeline atualiza ao criar novo cliente (invalidação de cache) |
| Out/2026 | Retry automático com backoff em erros 503 da IA |
| Out/2026 | Erro da Donna exibido inline no card em vez de toast com JSON cru |
| Out/2026 | Sessão expirada redireciona para `/auth` com toast amigável |
| Out/2026 | Mensagens de erro técnicas traduzidas para português amigável em toda a aplicação |
