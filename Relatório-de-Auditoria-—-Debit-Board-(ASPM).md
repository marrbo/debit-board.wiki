# 📊 Relatório de Auditoria — Debit Board (ASPM)
**Perspectiva:** Arquiteto de Soluções + Segurança  
**Foco:** Telas de Observations, renderização Markdown, integrações (SonarQube/Trivy/ZAP), estratégia MongoDB ↔ PostgreSQL

---

## 1. Visão Geral da Arquitetura

| Camada | Tecnologia | Observação |
|--------|-----------|------------|
| Frontend | Next.js 16 (App Router), React 19, MUI, Tailwind | `output: standalone`, Turbopack |
| Backend | Next.js API Routes (Node.js) | Endpoints REST + GraphQL-like via DBQL |
| Banco | MongoDB 8.0 (Replica Set) via Mongoose 9 | Sem PostgreSQL para dados da app |
| Autenticação | Keycloak 26 + NextAuth (JWT) | Realm `debit-board`, grupos/roles |
| Integrações | Azure DevOps Search Code (SAST), OWASP ZAP (DAST), Ollama (IA/RAG) | SonarQube/Trivy apenas no schema, sem implementação |
| Worker | Container dedicado (Dast Worker) | Apenas DAST/ZAP; sem worker para SAST externo |
| Observabilidade | Sentry, Codecov | DSN exposto no `.env` |

---

## 2. Telas de Observations — Falhas de Funcionalidade e Renderização Markdown

### 2.1. Detalhe da Observation (`app/observations/[id]/page.tsx`)

Este é o ponto mais crítico do pedido. Problemas identificados:

#### (a) Renderização Markdown sem sanitização → Risco de XSS
Linhas 427 e 439 usam `<Markdown remarkPlugins={[remarkGfm]}>` diretamente com conteúdo vindo de `pattern.description` e `pattern.recommendation`. O `react-markdown` **não sanitiza HTML por padrão**. Se um pattern (importado do SonarQube/Trivy/ZAP ou criado por admin) contiver HTML/JavaScript nos campos `description` ou `recommendation`, ele será executado no navegador do usuário.

```tsx
// Linha 427-430 — SEM sanitização
<Markdown remarkPlugins={[remarkGfm]}>
  {pattern?.description || "Não há descrição..."}
</Markdown>
```

**Impacto:** XSS armazenado (Stored XSS) — qualquer atacante que consiga inserir conteúdo malicioso num `VulnerabilityPattern` consegue executar JS no contexto de qualquer usuário que abra o detalhe da observation.

#### (b) Tema hardcoded para blocos de código no MarkdownRenderer
`components/MarkdownRenderer.tsx` (usado no `ObservationDrawer`, aba "security"):
- Linha 6: `import { vscDarkPlus } from 'react-syntax-highlighter/dist/esm/styles/prism'`
- Linha 30: `style={vscDarkPlus}` — **fixo**, não reage ao tema claro/escuro
- Linha 37: `backgroundColor: '#0d1117'` — fundo escuro fixo

Se o usuário estiver no tema claro, blocos de código dentro do Markdown aparecem com fundo escuro e texto ilegível.

#### (c) Inconsistência entre páginas
- `[id]/page.tsx` usa `<Markdown>` direto (sem syntax highlighting, sem `components` customizados para `code`)
- `components/MarkdownRenderer.tsx` tem syntax highlighting mas com tema hardcoded
- Não há reutilização: dois caminhos de renderização de Markdown com comportamentos diferentes

#### (d) Falta de tratamento de conteúdo vazio/undefined
Se `pattern?.description` for `undefined`, o fallback funciona. Mas se for uma string vazia `""`, o `react-markdown` renderiza um elemento vazio. Não há fallback consistente para strings vazias.

#### (e) Trava de abas por localStorage (`useSlideToggle`)
A aba ativa (`code`/`why`/`fix`) é persistida por pathname. Se o padrão não tiver descrição/recomendação, o usuário fica travado numa aba que mostra "Não há descrição cadastrada", sem indicação visual clara de que o conteúdo está ausente por falta de cadastro, não por erro de carregamento.

---

### 2.2. Observation Drawer (`components/ObservationDrawer.tsx`)

#### (f) Typo de CSS — classe `borde` inválida
**Linha 272:**
```tsx
<div className="bg-sunken p-4 rounded-lg borde">
```
`borde` não é uma classe Tailwind válida (provavelmente quis dizer `border`). O bloco da aba "security" perde a borda e pode quebrar o layout visual.

#### (g) Links externos sem validação de URL
Linhas 285, 301: `<a href={externalOWASPLink}>` e `<a href={externalCWELink}>`. Se `externalLink` ou `externalLinkCWE` contiverem `javascript:...` ou `data:text/html,...`, há risco de XSS via clique. Não há validação/allowlist de protocolo.

#### (h) Aba "security" renderiza `MarkdownRenderer` mas não exibe `score` adequadamente
O `ScoreGauge` recebe `score * 10.0`, assumindo que `pattern.score` está em escala 0-10. Se algum pattern importado tiver score fora desse intervalo, o gauge quebra visualmente.

---

### 2.3. Lista de Observations (`app/observations/ObservationsClient.tsx`)

#### (i) `assignedTo` renderiza `AssigneeSelect` dentro de cada linha da DataTable
Cada linha renderiza um `AssigneeSelect` com `onChange` que dispara `fetch PATCH /api/observations/{id}`. Se houver 50 linhas na página, há 50 instâncias de select com event listeners individuais. Não há debounce — mudança rápida de múltiplos responsáveis dispara múltiplas requisições PATCH sequenciais sem controle de concorrência.

#### (j) Não há exibição de `description`/`recommendation` na lista
A lista mostra apenas metadados. O usuário precisa abrir o drawer ou a página de detalhe para ver o conteúdo Markdown. Não é uma falha, mas uma lacuna de UX para triagem rápida.

---

## 3. Integrações (SonarQube, Trivy, OWASP ZAP)

### 3.1. O que está implementado vs. o que está apenas no schema

| Ferramenta | Schema (Model/Type) | Implementação Real | Status |
|-----------|-------------------|-------------------|--------|
| **Azure DevOps Search Code** | `origin: "azure-search-code"` | `lib/azureSearch.ts`, `app/api/sast/run/route.ts` | ✅ Implementado |
| **OWASP ZAP (DAST)** | `origin: "zap"` | `lib/dast/zap-client.ts`, `worker/dast-worker.ts` | ✅ Implementado (worker dedicado) |
| **SonarQube** | `origin: "sonarqube"` | Apenas enum; nenhuma rota de importação | ❌ Não implementado |
| **Trivy** | `origin: "trivy"` | Apenas enum; nenhuma rota de importação | ❌ Não implementado |
| **Dependency-track** | `origin: "dependency-track"` | Apenas enum | ❌ Não implementado |
| **Snyk** | `origin: "snyk"` | Apenas enum | ❌ Não implementado |

### 3.2. Falhas na arquitetura de integração

1. **`app/api/sast/run/route.ts` linha 336:** `origin: "azure-search-code"` está **hardcoded**. Mesmo que o admin selecione um pattern de origem `sonarqube`, o scan gravado fica como `azure-search-code`. Não há como diferenciar a origem do scan no banco.

2. **Não existe container dedicado para SAST externo:** O Docker Compose tem `debitboard-zap` e `debitboard-dast-worker`, mas não há container/worker para rodar SonarQube scanner, Trivy, etc. A promessa de "container interno dedicado" para essas ferramentas não está materializada.

3. **Falta de abstração de scanner:** Não há interface/adapter para adicionar novos scanners. Cada novo scanner exigiria modificar `run/route.ts` diretamente (violação de Open/Closed Principle).

4. **Trivy e SonarQube precisam de mapeamento de regras:** Como mencionado no README (linha 87), é necessário uma tabela de mapeamento `SonarQubeRule → VulnerabilityPattern` para não recriar patterns a cada import. Isso não existe.

---

## 4. Análise de Segurança

### 🔴 Crítico

#### 4.1. Secrets expostos no repositório
Arquivos `.env.development.local` e `.env.production.local` contêm valores reais commitados:
- `NEXTAUTH_SECRET`
- `KEYCLOAK_CLIENT_SECRET`
- `KEYCLOAK_ADMIN_TOKEN` (JWT com expiração em 0 — token inválido, mas exposto)
- `KEYCLOAK_ADMIN_CLIENT_SECRET`
- `CRON_TOKEN`
- `EXPORTER_TOKEN`
- `SENTRY_DSN`

**Risco:** Qualquer pessoa com acesso ao repositório pode se passar por admin, gerar tokens de sessão, acessar o Keycloak e exfiltrar dados.

#### 4.2. Stored XSS via Markdown
Como descrito em 2.1(a), campos `description` e `recommendation` de `VulnerabilityPattern` são renderizados como Markdown sem sanitização. Um admin (ou processo de importação automatizado) pode injetar `<script>` ou `javascript:` URLs.

#### 4.3. Chave API do ZAP hardcoded
`lib/dast/zap-client.ts` linha 23: `apiKey = "debitboard-zap-secret-key"` — valor fixo no código, não variável de ambiente.

### 🟠 Alto

#### 4.4. Ausência de CSRF protection
As rotas de API (PATCH/PATCH/DELETE) não possuem validação de CSRF token. Como a autenticação é por cookie (NextAuth JWT), o navegador envia cookies automaticamente. Um site malicioso pode forçar o navegador do usuário logado a fazer requisições não autorizadas.

#### 4.5. Rate limiting ausente
Não há limitação de taxa em `/api/observations`, `/api/sast/run` ou endpoints de autenticação. Suscetível a brute force e DoS.

#### 4.6. Logs expõem URI do MongoDB
`lib/mongodb.ts` linha 47: `console.log("[mongodb] connecting to:", uri)` — imprime a string de conexão completa (incluindo credenciais se houver) nos logs do servidor.

#### 4.7. Transmissão de credenciais Azure DevOps em Base64
`lib/azureSearch.ts` linha 118: `Buffer.from(`${authUser}:${pat}`).toString('base64')` — Basic Auth via Base64 (não criptografado, apenas codificado). Funciona apenas sobre HTTPS, mas se `ignoreTls` for verdadeiro, as credenciais trafegam em texto claro.

### 🟡 Médio

#### 4.8. No `worker/dast-worker.ts` linha 118, o campo `snippet` da observation armazena conteúdo bruto do ZAP (URL, evidence, param) em formato Markdown sem escapar caracteres especiais. Se a evidence contiver caracteres de controle de Markdown, pode quebrar a renderização.

#### 4.9. Não há validação de entrada nos campos `externalLink` e `externalLinkCWE` do pattern — podem apontar para URLs maliciosas.

---

## 5. Estratégia de Banco: MongoDB (Hot) ↔ PostgreSQL (Cold)

### 5.1. Estado atual
- 100% dos dados da aplicação estão em MongoDB via Mongoose
- PostgreSQL existe apenas para o Keycloak (infraestrutura de identidade)
- Não há driver/ORM PostgreSQL instalado (`pg`, `prisma`, `drizzle`, etc.)
- Não há camada de repositório abstrata — todos os acessos são diretos via Mongoose models

### 5.2. Desafios da migração (Hot/Cold)

| Desafio | Detalhe |
|---------|---------|
| **Modelagem de dados** | Mongoose schemas são flexíveis (schema-less no nível do driver). PostgreSQL exige schema rígido. `SASTScanResult.patterns` é um array de objetos mistos (`Schema.Types.Mixed`) — difícil de modelar em SQL relacional. |
| **Índices e queries** | Muitos índices compostos no MongoDB (`tenantId + status`, `tenantId + filePath + patternId`, etc.) precisariam ser recriados em SQL. |
| **Transações** | MongoDB replica set já dá suporte a transações multi-documento. PostgreSQL tem ACID nativo — seria uma melhoria. |
| **Change Streams** | Se o app usa change streams do MongoDB para reatividade, não há equivalente direto em PostgreSQL (precisaria de `LISTEN/NOTIFY` ou polling). |
| **Dupilcidade de dados** | Estratégia Hot/Cold requer sincronização, CDC (Change Data Capture) ou ETL. Adiciona complexidade operacional significativa. |

### 5.3. Recomendação de arquitetura para migração

1. **Não fazer "Hot/Cold" imediatamente** — adicione complexidade operacional sem benefício claro para um ASPM de porte médio.
2. **Camada de abstração (Repository Pattern)** — criar interfaces para `ObservationRepository`, `PatternRepository`, etc., implementadas primeiro sobre Mongoose, depois migráveis para PostgreSQL.
3. **Migrar gradualmente:** começar por entidades menos vinculadas (ex.: `SavedQuery`, `DashboardProfile`) e deixar `Observation` para o fim.
4. **Manter MongoDB como source of truth durante a transição**, com PostgreSQL como réplica para leitura (read replicas) ou analytics frio.

---

## 6. Outros Problemas Funcionais Encontrados

| # | Arquivo | Linha | Problema | Severidade |
|---|---------|-------|----------|------------|
| 1 | `components/ObservationDrawer.tsx` | 272 | Classe CSS `borde` inválida (typo) | Baixa |
| 2 | `lib/mongodb.ts` | 47 | `console.log` imprime URI completa do MongoDB | Média |
| 3 | `app/api/sast/run/route.ts` | 336 | `origin` hardcoded como `azure-search-code` | Alta |
| 4 | `components/MarkdownRenderer.tsx` | 30, 37 | Tema de syntax highlighting hardcoded (dark) | Média |
| 5 | `app/observations/[id]/page.tsx` | 427, 439 | Sem sanitização de HTML no Markdown (XSS) | Crítico |
| 6 | `lib/dast/zap-client.ts` | 23 | API key do ZAP hardcoded | Alta |
| 7 | `.env.*` | — | Secrets reais commitados no repositório | Crítico |
| 8 | `app/api/observations/[id]/route.ts` | 51 | `tenantId` usado como string em comparação com ObjectId (funciona por coerção do Mongoose, mas frágil) | Baixa |
| 9 | `ObservationDrawer.tsx` | 248 | Link `href={externalLink ?? "#"}` — se `externalLink` for `null`, aponta para "#" (link quebrado) | Baixa |

---

## 7. Plano de Ação Priorizado

### Fase 1 — Segurança (Imediato)
1. **Remover todos os secrets do repositório:** mover `.env.development.local` e `.env.production.local` para `.gitignore` (se não estiver) e usar vault/CI secrets.
2. **Adicionar sanitização ao Markdown:** usar `rehype-sanitize` (já está no `node_modules` como dependência transitória) ou `dompurify` nos campos `description` e `recommendation` antes de renderizar.
3. **Validar URLs externas** em `externalLink`, `externalLinkCWE`, `externalOWASPLink` — permitir apenas `http:` e `https:`.
4. **Remover API key hardcoded do ZAP:** mover para variável de ambiente.

### Fase 2 — Correções de Renderização (Curto prazo)
5. **Unificar componente de Markdown:** criar um `MarkdownRenderer` único, tema-aware (claro/escuro), usado tanto em `[id]/page.tsx` quanto em `ObservationDrawer.tsx`.
6. **Corrigir typo `borde` → `border`** em `ObservationDrawer.tsx` linha 272.
7. **Adicionar `showLineNumbers` condicional e tema dinâmico** no `MarkdownRenderer.tsx`.

### Fase 3 — Integrações (Médio prazo)
8. **Implementar adaptadores de scanner** (SonarQube, Trivy) seguindo padrão Strategy/Adapter.
9. **Criar container dedicado para SAST externo** no Docker Compose.
10. **Implementar tabela de mapeamento** `ScannerRule → VulnerabilityPattern` para não recriar patterns.

### Fase 4 — Banco de dados (Longo prazo)
11. **Implementar Repository Pattern** para abstrair o acesso a dados.
12. **Avaliar PostgreSQL** para entidades analíticas/frias, mantendo MongoDB como hot para observations ativas.

---

## 8. Exemplo de Correção — Markdown com Sanitização

Para a tela de Observations (`[id]/page.tsx`), recomendo substituir o uso direto de `<Markdown>` por um componente seguro:

```tsx
import ReactMarkdown from 'react-markdown';
import remarkGfm from 'remark-gfm';
import rehypeSanitize from 'rehype-sanitize';

export function SafeMarkdown({ content }: { content: string }) {
  if (!content) return null;
  return (
    <ReactMarkdown
      remarkPlugins={[remarkGfm]}
      rehypePlugins={[rehypeSanitize]}
      components={{ /* code blocks com syntax highlighting tema-aware */ }}
    >
      {content}
    </ReactMarkdown>
  );
}
```

---

## 9. Conclusão

O Debit Board tem uma **arquitetura sólida de base** (Next.js + Mongoose + Keycloak + worker dedicado para DAST), com boas práticas de indexação, paginação, trilhas de eventos e relatórios. No entanto, apresenta **falhas críticas de segurança** (secrets expostos, XSS via Markdown, CSRF ausente) e **lacunas de funcionalidade** nas integrações prometidas (SonarQube e Trivy existem apenas no schema, não na execução).

A renderização de Markdown nas telas de Observations é o ponto mais frágil do frontend: inconsistente entre páginas, sem tema adaptativo e vulnerável a injeção de código malicioso. Corrigir isso deve ser a prioridade imediata antes de qualquer expansão de integrações ou migração de banco.

Deseja que eu prossiga com a implementação de alguma correção específica (por exemplo, o componente `SafeMarkdown` sanitizado, ou a remoção de secrets do repositório)?