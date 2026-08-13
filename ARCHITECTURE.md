# Architecture — Fashion Design Analysis Advisor

> System architecture documentation for the Fashion Design Analysis & Development Advisor skill.

---

## System Overview

The Fashion Design Analysis Advisor is a production-grade Claude skill that applies established fashion design theory and industry technical standards to analyze garments and collections.

### Architecture Goals

- **Modularity**: Frameworks, tools, and templates are independent components
- **Extensibility**: Easy to add new frameworks, tools, and templates
- **Performance**: Optimized token usage and context management
- **Reliability**: Production-grade error handling and fallback strategies
- **Maintainability**: Clear documentation and consistent patterns

---

## System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     User Request                             │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                  Skill Resolution                            │
│  ┌──────────────────────────────────────────────────────┐  │
│  │ Does skill description match user intent?            │  │
│  │ • Load skill frontmatter (name + description)        │  │
│  │ • Evaluate relevance                                 │  │
│  │ • If relevant → Load full SKILL.md                   │  │
│  └──────────────────────────────────────────────────────┘  │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                  Task Type Identification                   │
│  ┌──────────────────────────────────────────────────────┐  │
│  │ What type of analysis is needed?                     │  │
│  │ • Design critique                                    │  │
│  │ • Collection review                                   │  │
│  │ • Color palette development                           │  │
│  │ • Technical feasibility                               │  │
│  │ • Trend analysis                                      │  │
│  └──────────────────────────────────────────────────────┘  │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│              Framework Selection (Hook)                     │
│  ┌──────────────────────────────────────────────────────┐  │
│  │ Select appropriate methodologies                      │  │
│  │ • Primary frameworks for task type                   │  │
│  │ • Secondary frameworks as needed                      │  │
│  │ • Progressive disclosure for token efficiency         │  │
│  └──────────────────────────────────────────────────────┘  │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│              Reference Loading (Hook)                        │
│  ┌──────────────────────────────────────────────────────┐  │
│  │ Load framework methodology references                   │  │
│  │ • Primary frameworks → Load immediately               │  │
│  │ • Secondary frameworks → Load on-demand               │  │
│  │ • Respect token budget                                │  │
│  └──────────────────────────────────────────────────────┘  │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                  Tool Execution (Hook)                       │
│  ┌──────────────────────────────────────────────────────┐  │
│  │ Execute analysis tools as needed                       │  │
│  │ • Input validation (JSON Schema)                      │  │
│  │ • Timeout enforcement                                  │  │
│  │ • Result collection                                    │  │
│  │ • Error handling with fallbacks                        │  │
│  └──────────────────────────────────────────────────────┘  │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                Output Generation (Hook)                      │
│  ┌──────────────────────────────────────────────────────┐  │
│  │ Generate structured output using templates             │  │
│  │ • Select appropriate template                         │  │
│  │ • Validate structure                                   │  │
│  │ • Format according to template                         │  │
│  └──────────────────────────────────────────────────────┘  │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│              Structured Analysis Output                       │
│  ┌──────────────────────────────────────────────────────┐  │
│  │ Return comprehensive analysis                           │  │
│  │ • Framework-based observations                         │  │
│  │ • Actionable recommendations                           │  │
│  │ • Connected to design intent                           │  │
│  └──────────────────────────────────────────────────────┘  │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                 Post-Analysis (Hook)                         │
│  ┌──────────────────────────────────────────────────────┐  │
│  │ Cleanup and metrics collection                         │  │
│  │ • Release resources                                   │  │
│  │ • Record performance metrics                          │  │
│  │ • Emit completion events                              │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

---

## Component Architecture

### Core Components

| Component | Purpose | Location |
|-----------|---------|----------|
| **SKILL.md** | Main skill instructions and workflows | Root |
| **SKILL_REGISTRY.md** | Complete technical documentation | Root |
| **Configuration** | Type-safe skill behavior settings | `config/` |
| **References** | Framework methodology documentation | `references/` |
| **Templates** | Output structure guides | `assets/templates/` |
| **Tools** | Analysis functions with schemas | `scripts/tools/` |
| **Hooks** | Lifecycle management system | `scripts/hooks/` |
| **Evals** | Test cases and evaluation | `evals/` |

---

## Data Flow

### 1. Skill Resolution Flow

```
User Input → Skill Description Match? → NO: Use other methods
                                         ↓ YES
                                   Load SKILL.md
                                         ↓
                                   Execute Workflow
```

### 2. Analysis Flow

```
Task Type → Framework Selection → Reference Loading → Tool Execution → Output Generation
```

### 3. Tool Invocation Flow

```
Tool Request → Input Validation → Execution Handler → Result Collection → Return Result
```

---

## Framework Architecture

### Framework Registry

Frameworks are registered in `SKILL_REGISTRY.md` with:

- **Name**: Framework identifier
- **Purpose**: What the framework does
- **Reference**: Documentation file
- **Application**: When to use the framework
- **Integration**: Connection to other frameworks

### Framework Loading

Progressive disclosure strategy:

```typescript
interface FrameworkLoadStrategy {
  primary: string[];      // Load immediately
  secondary: string[];    // Load on-demand if needed
  tokenBudget: number;    // Maximum tokens for references
}
```

### Framework Selection Logic

```typescript
interface FrameworkSelection {
  taskType: string;
  primaryFrameworks: string[];
  secondaryFrameworks: string[];
}
```

**Task Type → Framework Mapping**:
- `critique` → elements-principles (primary), others as needed
- `collection` → all frameworks
- `color` → color-theory only
- `technical` → pattern-making + textile
- `trend` → trend-forecasting only

---

## Tool Architecture

### Tool Registry

Tools are registered in `config/skill-config.json`:

```typescript
interface ToolRegistry {
  enabledTools: string[];
  toolTimeouts: Record<string, number>;
}
```

### Tool Execution

```typescript
interface ToolExecution {
  toolName: string;
  inputs: Record<string, unknown>;
  timeout: number;
  result: ToolResult;
  duration: number;
  tokensUsed: number;
}
```

### Tool Schema Validation

- **Input validation**: JSON Schema against tool inputs
- **Output validation**: JSON Schema against tool results
- **Error handling**: Graceful fallbacks for validation failures

---

## Template Architecture

### Template Registry

Templates are registered in `assets/templates/`:

| Template | Purpose | Frameworks |
|----------|---------|------------|
| `critique-structured-feedback.md` | Comprehensive design critique | All frameworks |
| `collection-development-analysis.md` | Collection review | All frameworks |
| `color-palette-analysis.md` | Color palette development | Color theory |

### Template Selection

```typescript
interface TemplateSelection {
  taskType: string;
  template: string;
  validation: TemplateValidation;
}
```

---

## Hook Architecture

### Hook Registry

Hooks are registered in configuration:

```typescript
interface HookRegistry {
  beforeAnalysis: Hook[];
  selectFrameworks: Hook[];
  beforeLoadReferences: Hook[];
  beforeToolExecution: Hook[];
  onAnalysisProgress: Hook[];
  onAnalysisComplete: Hook[];
  beforeOutputGeneration: Hook[];
  afterAnalysis: Hook[];
  onError: Hook[];
}
```

### Hook Execution Flow

```
Event → Hook Registration → Execute Hooks → Collect Results → Continue/Abort
```

### Hook Error Handling

- **Fatal errors**: Stop execution, return error
- **Recoverable errors**: Log error, apply fallback, continue
- **Warnings**: Log warning, continue execution

---

## Configuration Architecture

### Configuration Schema

Configuration is type-safe using JSON Schema:

```typescript
interface SkillConfig {
  skill: SkillMetadata;
  agentArchitecture: AgentConfig;
  llmParameters: LLMConfig;
  contextManagement: ContextConfig;
  logging: LoggingConfig;
  featureFlags: FeatureFlags;
  toolRegistry: ToolRegistryConfig;
  guardrails: GuardrailConfig;
}
```

### Configuration Loading

1. Load `config/skill-config.json`
2. Validate against `config/skill-config.schema.json`
3. Apply defaults for missing values
4. Use configuration throughout skill execution

---

## Logging Architecture

### Log Levels

| Level | Purpose | Examples |
|-------|---------|----------|
| **debug** | Detailed debugging information | Hook traces, state snapshots |
| **info** | General informational messages | Framework selection, tool invocation |
| **warn** | Warning messages for non-critical issues | Fallback applied, degraded mode |
| **error** | Error messages for failures | Tool failure, reference load error |

### Log Structure

```typescript
interface LogEntry {
  timestamp: string;
  level: 'debug' | 'info' | 'warn' | 'error';
  event: string;
  context?: Record<string, unknown>;
  duration?: number;
  tokens?: number;
}
```

### Log Destinations

- **Structured output**: JSON-formatted logs
- **Decision points**: Logged when enabled
- **Performance metrics**: Logged for monitoring

---

## Error Handling Architecture

### Error Types

| Error Type | Severity | Recovery |
|------------|----------|-----------|
| **Reference load failure** | Error | Use alternative reference |
| **Tool timeout** | Error | Return partial result |
| **Validation error** | Warning | Don't execute tool |
| **Configuration error** | Warning | Use defaults |
| **Fatal error** | Fatal | Gracefully fail |

### Error Response

```typescript
interface ErrorResponse {
  success: false;
  error: {
    type: string;
    message: string;
    severity: 'fatal' | 'error' | 'warning' | 'info';
    recoverable: boolean;
    fallbackAvailable: boolean;
    fallbackApplied?: boolean;
  };
}
```

---

## Performance Architecture

### Token Budget Management

```typescript
interface TokenBudget {
  skillInstructions: number;  // ~3,000 tokens
  references: number;         // ~8,000 tokens
  userContext: number;        // ~5,000 tokens
  outputGeneration: number;   // ~4,000 tokens
}
```

### Optimization Strategies

- **Progressive disclosure**: Load references on-demand
- **Template reuse**: Reference templates, don't regenerate
- **Tool abstraction**: Complex operations in tools
- **Caching**: Enable LLM caching for repeated operations

---

## Metrics Architecture

### Metrics Collection

```typescript
interface SkillMetrics {
  analysisId: string;
  duration: number;
  totalTokens: number;
  tokensByStage: TokenBreakdown;
  toolInvocations: ToolMetric[];
  frameworks: string[];
  referenceFiles: string[];
  errors: number;
  fallbacksApplied: number;
}
```

### Metrics Reporting

- **Duration**: Analysis execution time
- **Tokens**: Total and per-stage token usage
- **Tools**: Tool invocation metrics
- **Errors**: Error count and types
- **Fallbacks**: Fallback application count

---

## Security Architecture

### Input Validation

- **Natural language input**: No schema validation (flexible input)
- **Tool inputs**: JSON Schema validation
- **Configuration**: JSON Schema validation

### Output Guardrails

- **Framework citation**: Require methodology naming
- **Intent alignment**: Connect to stated goals
- **Uncertainty acknowledgment**: Express limitations
- **No fabrication**: Don't invent citations

### Privacy

- **No data collection**: No user data storage
- **No external APIs**: No external service calls
- **Local execution**: All processing within Claude

---

## Extension Architecture

### Extension Points

| Extension Point | How to Extend |
|----------------|---------------|
| **New frameworks** | Add to `references/`, update `SKILL_REGISTRY.md` |
| **New tools** | Add to `scripts/tools/`, register in config |
| **New templates** | Add to `assets/templates/`, update selection logic |
| **New hooks** | Add to `scripts/hooks/`, register in config |
| **Configuration** | Modify `config/skill-config.json` |

### Extension Guidelines

- Follow existing patterns
- Document thoroughly
- Add test cases
- Update relevant documentation

---

## Testing Architecture

### Test Structure

Tests are defined in `evals/evals.json`:

```typescript
interface TestEval {
  id: number;
  name: string;
  prompt: string;
  expected_output: string;
  frameworks: string[];
  template: string;
  assertions: TestAssertion[];
}
```

### Test Execution

1. Load test cases from `evals/evals.json`
2. Run with skill enabled
3. Run baseline (without skill)
4. Compare outputs
5. Generate benchmark report

---

## Deployment Architecture

### Skill Distribution

**Packaging**: Skill directory with all components

**Installation**: Copy to skills directory

**Verification**: `claude skill list`

**Configuration**: Optional `config/skill-config.json`

---

## Monitoring Architecture

### Health Checks

- **Skill loaded**: Verify skill is accessible
- **References accessible**: Verify reference files exist
- **Configuration valid**: Verify config matches schema
- **Tools registered**: Verify tools are available

### Performance Monitoring

- **Execution duration**: Track analysis time
- **Token usage**: Track token consumption
- **Tool performance**: Track tool execution metrics
- **Error rates**: Track error frequency

---

## Key Architectural Decisions

### 1. Progressive Disclosure

**Decision**: Load references on-demand rather than all at once.

**Rationale**: Optimizes token usage while maintaining access to all frameworks.

**Trade-off**: Slightly increased complexity for significant token savings.

### 2. Template-Based Output

**Decision**: Use templates for output structure rather than free-form generation.

**Rationale**: Ensures consistent, evaluable outputs across sessions.

**Trade-off**: Less flexibility for improved consistency and comparability.

### 3. Hook-Based Lifecycle

**Decision**: Use event-driven hooks for lifecycle management.

**Rationale**: Enables modular extension and monitoring.

**Trade-off**: Increased complexity for improved extensibility.

### 4. JSON Schema Validation

**Decision**: Use JSON Schema for tool and configuration validation.

**Rationale**: Type safety and early error detection.

**Trade-off**: Additional schema maintenance for reliability.

---

## Future Architectural Considerations

### Potential Enhancements

1. **Multi-language support**: Internationalize references and templates
2. **Plugin system**: Dynamic framework/tool loading
3. **API interface**: External API for integration
4. **Caching layer**: Reference result caching
5. **Parallel execution**: Concurrent tool execution

### Scalability

Current architecture supports:

- **7 frameworks**: Expandable to 15-20 without optimization
- **7 tools**: Expandable to 15-20 without optimization
- **3 templates**: Expandable to 10+ without optimization

Beyond these scales, consider:

- Framework clustering
- Tool categorization
- Template modularization

---

**Last Updated**: 2026-08-04

**Version**: 1.0.0
