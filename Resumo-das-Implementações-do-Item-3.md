## Resumo das Implementações do Item 3

### 1. Modelo TechnicalDebt (`types/ITechnicalDebt.ts` e `models/TechnicalDebt.ts`)
- Entidade completa para Débitos Técnicos com nomenclatura da indústria
- Tipos: `TechnicalDebtSeverity`, `TechnicalDebtStatus`, `TechnicalDebtCategory`
- Ciclo de vida: `open` → `acknowledged` → `in_progress` → `resolved`/`wont_fix`/`expired`
- Campos: `debtId`, `title`, `description`, `remediationPlan`, `category`, `subcategory`, `severity`, `status`, `slaHours`, `sourceObservations`, `relatedPatternIds`
- Índices para queries frequentes (por status, categoria, severidade, devido, criado)
- Métodos estáticos: `findOverdueSla()`, `findByCategory()`

### 2. Abstração de Scanner (Strategy Pattern) `lib/scanner/`
- **`scanner-interface.ts`**: Interface `IScanner` com métodos `isAvailable()` e `execute()`
- **`scanner-registry.ts`**: Registry que registra scanners e permite busca por `origin` ou `type`
- **`azure-search-code.scanner.ts`**: Adaptador do SAST do Azure DevOps Search Code (já existente, agora encapsulado)
- **`zap.scanner.ts`**: Adaptador do DAST OWASP ZAP (baseline scan)
- **`scan-orchestrator.ts`**: Motor central que:
  - Cria registro do Scan no banco
  - Executa o scanner adequado via estratégia
  - Processa results: cria Observations novas, atualiza existentes, detecta regressões, merge de duplicatas, auto-resolução
  - Persiste `SASTScanResult` com patterns detalhados
  - Calcula risk score via `aggregateRisk()`
  - Suporta re-run (modo full/failed), perfis de scan, e target URL para DAST
  - `compareScans()` estático para comparação entre dois scans

### 3. API Unificada de Scan `app/api/scans/route.ts`
- **GET /api/scans**: Lista scans filtrados por `type` e `origin`, com paginação
- **POST /api/scans**: Executa scan novo com body:
  - `type`: "sast" | "dast" | "sca" | "container"
  - `origin`: "azure-search-code" | "sonarqube" | "trivy" | "dependency-track" | "snyk" | "zap"
  - `patternIds`: seleção explícita
  - `rerunOfScanId` + `mode`: re-execução de scan anterior
  - `profileId`: perfil de padrões salvos
  - `targetUrl`: para scanners DAST
  - `settings`: configurações da ferramenta (instanceUrl, token, username, ignoreTls)

### 4. Tela Unificada de Scans `app/scans/page.tsx`
- Listagem de scans com colunas: ID, Tipo, Origem, Data, Status, Risco, Ocorrências, Duração
- Filtros por tipo e origem
- Execução de novo scan via modal com seleção de tipo/origem/configurações
- Detalhe do scan com KPIs e lista de patterns
- Funcionalidade de comparação entre scans (planeada para futura expansão)

### Qualidade do Código
- TypeScript em todo o código novo com tipos corretos
- Padrão Strategy para facilitar adição de novos scanners (SonarQube, Trivy, etc.)
- Encapsulamento de lógica complexa no orchestrator
- Integração com observação existente (criação de Observations a partir de scan results)
- Tratamento de deduplicação e auto-resolução de patterns

---
**Próximos passos recomendados:**
1. Implementar adaptadores SonarQube e Trivy no `lib/scanner/`
2. Criar perfis de scan e interface de administração
3. Integrar a tela de TechnicalDebt nas dashboards e listings
4. Implementar a funcionalidade de criar Débitos Técnicos a partir da lista de Observations (item 2.3 posterior)