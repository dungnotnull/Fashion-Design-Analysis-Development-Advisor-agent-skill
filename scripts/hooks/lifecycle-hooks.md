# Lifecycle Hooks — Fashion Design Analysis Advisor

> Production-grade hook system for skill lifecycle management, state synchronization, and event emission.

---

## Hook System Overview

The hook system provides event-driven architecture for skill operations, enabling:

- **Lifecycle management**: Initialize, configure, and cleanup skill operations
- **State synchronization**: Maintain consistent state across skill invocations
- **Event emission**: Broadcast significant events for logging and monitoring
- **Error handling**: Graceful fallbacks when operations fail
- **Performance monitoring**: Track token usage, timing, and resource consumption

---

## Hook Types

### 1. Pre-Analysis Hooks

**Trigger**: Before analysis begins

**Purpose**: Validate inputs, load configuration, prepare context

**Available Hooks**:

#### `beforeAnalysis(context)`
```typescript
interface BeforeAnalysisContext {
  userInput: string;
  taskType: 'critique' | 'collection' | 'color' | 'technical' | 'trend';
  frameworkSelection: string[];
  referenceFiles: string[];
  config: SkillConfig;
}

interface BeforeAnalysisResult {
  valid: boolean;
  context?: PreAnalysisContext;
  errors?: string[];
}
```

**Implementation**: Validate input parameters, load required references, prepare analysis context.

---

### 2. Framework Selection Hooks

**Trigger**: When selecting analysis frameworks

**Purpose**: Determine which methodologies to apply based on task type

**Available Hooks**:

#### `selectFrameworks(taskType)`
```typescript
interface FrameworkSelectionContext {
  taskType: string;
  userInput: string;
  availableFrameworks: Framework[];
}

interface FrameworkSelectionResult {
  primaryFrameworks: string[];
  secondaryFrameworks: string[];
  reasoning: string;
}
```

**Implementation**: Map task types to appropriate frameworks using the framework selection table from SKILL.md.

---

### 3. Reference Loading Hooks

**Trigger**: Before loading reference files

**Purpose**: Optimize reference file loading for token efficiency

**Available Hooks**:

#### `beforeLoadReferences(frameworks)`
```typescript
interface ReferenceLoadContext {
  frameworks: string[];
  tokenBudget: number;
  priority: 'primary' | 'secondary';
}

interface ReferenceLoadResult {
  references: string[];
  estimatedTokens: number;
  loadStrategy: 'eager' | 'lazy' | 'streaming';
}
```

**Implementation**: Load only required references based on frameworks, respecting token budget.

---

### 4. Tool Invocation Hooks

**Trigger**: Before tool execution

**Purpose**: Validate tool inputs, prepare tool execution

**Available Hooks**:

#### `beforeToolExecution(toolName, inputs)`
```typescript
interface ToolExecutionContext {
  toolName: string;
  inputs: Record<string, unknown>;
  timeout: number;
  config: ToolConfig;
}

interface ToolExecutionResult {
  valid: boolean;
  sanitizedInputs?: Record<string, unknown>;
  errors?: string[];
}
```

**Implementation**: Validate tool inputs against schemas, sanitize parameters, prepare execution context.

---

### 5. Analysis Hooks

**Trigger**: During analysis execution

**Purpose**: Monitor analysis progress, emit events

**Available Hooks**:

#### `onAnalysisProgress(progress)`
```typescript
interface AnalysisProgressContext {
  stage: 'framework-selection' | 'reference-loading' | 'analysis' | 'output-generation';
  progress: number; // 0-100
  framework?: string;
  referenceFile?: string;
}

interface AnalysisProgressResult {
  logged: boolean;
  events?: string[];
}
```

**Implementation**: Log progress milestones, emit monitoring events.

---

#### `onAnalysisComplete(result)`
```typescript
interface AnalysisCompleteContext {
  result: AnalysisResult;
  duration: number;
  tokensUsed: number;
  frameworksApplied: string[];
}

interface AnalysisCompleteResult {
  logged: boolean;
  metrics?: AnalysisMetrics;
}
```

**Implementation**: Log completion, record metrics, emit completion event.

---

### 6. Output Generation Hooks

**Trigger**: Before generating output

**Purpose**: Select appropriate template, structure output

**Available Hooks**:

#### `beforeOutputGeneration(result, templateType)`
```typescript
interface OutputGenerationContext {
  result: AnalysisResult;
  templateType: 'critique' | 'collection' | 'color' | 'technical';
  config: OutputConfig;
}

interface OutputGenerationResult {
  template: string;
  structure: OutputStructure;
  validation?: ValidationResult;
}
```

**Implementation**: Select appropriate template from `assets/templates/`, validate structure.

---

### 7. Post-Analysis Hooks

**Trigger**: After analysis completes

**Purpose**: Cleanup resources, emit final events

**Available Hooks**:

#### `afterAnalysis(result, metrics)`
```typescript
interface PostAnalysisContext {
  result: AnalysisResult;
  metrics: AnalysisMetrics;
  errors?: Error[];
}

interface PostAnalysisResult {
  cleaned: boolean;
  events?: string[];
}
```

**Implementation**: Release resources, emit final metrics, perform cleanup.

---

### 8. Error Handling Hooks

**Trigger**: When errors occur during analysis

**Purpose**: Graceful error handling, fallback strategies

**Available Hooks**:

#### `onError(error, context)`
```typescript
interface ErrorContext {
  error: Error;
  stage: 'validation' | 'analysis' | 'output' | 'system';
  severity: 'fatal' | 'error' | 'warning' | 'info';
  recoverable: boolean;
  fallbackAvailable: boolean;
}

interface ErrorResult {
  handled: boolean;
  fallbackApplied?: boolean;
  fallbackResult?: unknown;
  logged: boolean;
}
```

**Implementation**: Log error, apply fallback strategy if available, continue or gracefully fail.

---

## Hook Implementation Guide

### Hook Registration

Hooks are registered in the skill configuration system:

```json
{
  "hooks": {
    "beforeAnalysis": ["validateInput", "loadConfig"],
    "selectFrameworks": ["mapTaskTypeToFameworks"],
    "beforeLoadReferences": ["optimizeTokenBudget"],
    "beforeToolExecution": ["validateToolInputs"],
    "onAnalysisProgress": ["logProgress", "emitMetrics"],
    "onAnalysisComplete": ["recordMetrics", "logCompletion"],
    "beforeOutputGeneration": ["selectTemplate", "validateStructure"],
    "afterAnalysis": ["cleanupResources", "emitFinalEvents"],
    "onError": ["logError", "applyFallback"]
  }
}
```

---

### Hook Execution Order

Hooks execute in this sequence:

1. `beforeAnalysis` — Initialize and validate
2. `selectFrameworks` — Determine methodologies
3. `beforeLoadReferences` — Prepare reference loading
4. `beforeToolExecution` — For each tool invocation
5. `onAnalysisProgress` — During analysis (multiple times)
6. `onAnalysisComplete` — When analysis finishes
7. `beforeOutputGeneration` — Prepare output
8. `afterAnalysis` — Cleanup and final events
9. `onError` — If errors occur (at any point)

---

### Hook Return Values

Each hook should return:

- **Success**: Object with appropriate result fields
- **Failure**: Object with `errors` array and `valid: false`
- **Fallback**: Object with `fallbackApplied: true` and `fallbackResult`

---

## State Synchronization

### Context State

The skill maintains context state across hook invocations:

```typescript
interface SkillContextState {
  analysisId: string;
  startTime: number;
  taskType: string;
  frameworks: string[];
  references: string[];
  toolInvocations: ToolInvocation[];
  metrics: AnalysisMetrics;
  errors: Error[];
  config: SkillConfig;
}
```

---

### State Update Hooks

#### `updateState(newState)`
```typescript
interface StateUpdateContext {
  newState: Partial<SkillContextState>;
  source: string; // Which hook triggered update
}

interface StateUpdateResult {
  updated: boolean;
  previousState?: SkillContextState;
}
```

---

## Event Emission

### Event Types

Events are emitted at key points:

| Event Type | Trigger | Payload |
|------------|---------|---------|
| `analysis.started` | Analysis begins | `{analysisId, taskType, frameworks}` |
| `framework.selected` | Framework chosen | `{framework, reasoning}` |
| `reference.loaded` | Reference file loaded | `{referenceFile, estimatedTokens}` |
| `tool.invoked` | Tool execution begins | `{toolName, inputs}` |
| `tool.completed` | Tool execution ends | `{toolName, result, duration}` |
| `analysis.progress` | Analysis milestone | `{stage, progress}` |
| `analysis.completed` | Analysis finishes | `{result, metrics}` |
| `output.generated` | Output created | `{templateType, structure}` |
| `error.occurred` | Error happens | `{error, severity, recoverable}` |

---

## Performance Monitoring

### Metrics Collection

The hook system collects performance metrics:

```typescript
interface AnalysisMetrics {
  analysisId: string;
  duration: number; // milliseconds
  totalTokens: number;
  tokensByStage: {
    skillInstructions: number;
    references: number;
    userContext: number;
    outputGeneration: number;
  };
  toolInvocations: {
    toolName: string;
    duration: number;
    tokens: number;
  }[];
  frameworks: string[];
  referenceFiles: string[];
  errors: number;
  fallbacksApplied: number;
}
```

---

## Error Recovery

### Fallback Strategies

When errors occur, hooks apply fallback strategies:

| Error Type | Fallback Strategy |
|------------|------------------|
| **Reference load failure** | Use alternative reference, continue with reduced context |
| **Tool execution timeout** | Return simplified result, continue with partial analysis |
| **Template not found** | Use default template structure |
| **Configuration error** | Use default configuration values |
| **Fatal error** | Gracefully fail with informative error message |

---

## Hook Development Guide

### Creating New Hooks

1. **Define hook interface**: Specify inputs and outputs
2. **Implement hook logic**: Core functionality
3. **Handle errors**: Error cases and fallbacks
4. **Register hook**: Add to configuration
5. **Test hook**: Verify with test cases
6. **Document hook**: Update this file

### Hook Best Practices

- **Keep hooks focused**: Single responsibility per hook
- **Return structured results**: Use defined interfaces
- **Handle errors gracefully**: Always provide fallback
- **Log appropriately**: Use structured logging
- **Be efficient**: Respect token budgets and timeouts
- **Be idempotent**: Safe to call multiple times

---

## Monitoring & Debugging

### Hook Logging

All hook executions are logged with:

- Hook name
- Input parameters
- Output results
- Duration
- Token usage (if applicable)

### Debug Mode

Enable debug mode for verbose logging:

```json
{
  "logging": {
    "level": "debug",
    "includeHookTraces": true,
    "includeStateSnapshots": true
  }
}
```

---

## Integration Points

Hooks integrate with:

- **Configuration system**: Load behavior from config
- **Tool system**: Validate and monitor tool execution
- **Reference system**: Optimize reference loading
- **Template system**: Select and validate output templates
- **Logging system**: Emit structured logs
- **Metrics system**: Collect performance data

---

## Key Terms

| Term | Definition |
|------|------------|
| **Hook** | Event-driven callback at specific lifecycle points |
| **Context** | Shared state across hook invocations |
| **Fallback** | Alternative behavior when errors occur |
| **Event** | Notification emitted at key points |
| **Metrics** | Performance and usage data |
| **State** | Persistent data across skill invocation |

---

## For Further Reference

- Tool definitions: `scripts/tools/tool-definitions.md`
- Configuration: `config/skill-config.json`
- Logging: `ARCHITECTURE.md` (Logging section)
