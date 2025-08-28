[frontend](../wiki/packages) / [lib/db/schema](../wiki/lib.db.schema) / schema

# Variable: schema

> `const` **schema**: `object`

Defined in: [apps/frontend/src/lib/db/schema.ts:215](https://github.com/benhorner-dev/portfolio/blob/af8f40dbe63b02082cb88421ea1239d046a1b24d/apps/frontend/src/lib/db/schema.ts#L215)

## Type Declaration

### agentConfigs

> **agentConfigs**: `PgTableWithColumns`\<\{ \}\>

### agentConfigsRelations

> **agentConfigsRelations**: `Relations`\<`"agent_configs"`, \{ `generationEvaluations`: `Many`\<`"generation_evaluations"`\>; `humanEvaluations`: `Many`\<`"human_evaluations"`\>; `retrievalEvaluations`: `Many`\<`"retrieval_evaluations"`\>; `systemMetrics`: `Many`\<`"system_evaluations"`\>; \}\>

### generationEvaluations

> **generationEvaluations**: `PgTableWithColumns`\<\{ \}\>

### generationEvaluationsRelations

> **generationEvaluationsRelations**: `Relations`\<`"generation_evaluations"`, \{ `agentConfig`: `One`\<`"agent_configs"`, `true`\>; \}\>

### humanEvaluations

> **humanEvaluations**: `PgTableWithColumns`\<\{ \}\>

### humanEvaluationsRelations

> **humanEvaluationsRelations**: `Relations`\<`"human_evaluations"`, \{ `config`: `One`\<`"agent_configs"`, `true`\>; \}\>

### retrievalEvaluations

> **retrievalEvaluations**: `PgTableWithColumns`\<\{ \}\>

### retrievalEvaluationsRelations

> **retrievalEvaluationsRelations**: `Relations`\<`"retrieval_evaluations"`, \{ `agentConfig`: `One`\<`"agent_configs"`, `true`\>; \}\>

### systemMetrics

> **systemMetrics**: `PgTableWithColumns`\<\{ \}\> = `systemEvaluations`

### systemMetricsRelations

> **systemMetricsRelations**: `Relations`\<`"system_evaluations"`, \{ `agentConfig`: `One`\<`"agent_configs"`, `true`\>; \}\> = `systemEvaluationsRelations`

### users

> **users**: `PgTableWithColumns`\<\{ \}\>
