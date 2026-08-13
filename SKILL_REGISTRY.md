# SKILL_REGISTRY.md — Fashion Design Analysis Advisor

> Complete skill documentation explaining registration, resolution, execution, and validation with input/output JSON schemas.

---

## Skill Overview

**Name**: `fashion-design-analysis-advisor`

**Version**: 1.0.0

**Description**: A comprehensive fashion design analysis and development advisor that applies established design-theory principles (elements and principles of design, trend forecasting, silhouette/proportion theory) and apparel-industry technical standards to analyze garments and collections.

**Minimum Claude Version**: 4.5

**Skill Type**: Analysis and advisory (not generative)

---

## Skill Registration

### Registration Process

Skills are registered through the skill configuration system:

1. **Skill directory**: Place skill folder in skills directory
2. **SKILL.md**: Required skill definition file with frontmatter
3. **Configuration**: Optional `config/skill-config.json`
4. **Dependencies**: Optional references, scripts, assets

### Registration Verification

Verify successful registration:

```bash
# List registered skills
claude skill list

# View skill details
claude skill info fashion-design-analysis-advisor
```

---

## Skill Resolution

### Resolution Process

When a skill might be applicable, Claude:

1. **Reads skill frontmatter**: name + description (always in context)
2. **Evaluates relevance**: Does description match user request?
3. **Loads SKILL.md body**: If relevant, reads full skill instructions
4. **Executes skill**: Follows skill workflows to complete task

### Resolution Criteria

This skill resolves when the user request involves:

- Design critique or analysis
- Garment or collection evaluation
- Color palette guidance
- Trend analysis
- Technical design assessment
- Fashion education contexts

**Infer intent from context** — trigger even without explicit keywords.

---

## Skill Execution

### Execution Architecture

```
User Request
    ↓
Skill Resolution (description matches intent?)
    ↓
Load SKILL.md (full instructions)
    ↓
Execute Workflow (identify task type → select frameworks → analyze → output)
    ↓
Return Result (structured analysis using templates)
```

---

### Execution Workflow

#### Step 1: Identify Request Type

Determine what analysis is needed:

| Request Type | Framework(s) | Output Template |
|--------------|-------------|-----------------|
| Design critique | Elements & Principles, Silhouette, Technical | `critique-structured-feedback.md` |
| Collection review | All frameworks + Trend | `collection-development-analysis.md` |
| Color palette | Color Theory | `color-palette-analysis.md` |
| Technical feasibility | Pattern-Making, Textile | `technical-feasibility-report.md` |
| Trend analysis | Trend Forecasting | (custom or integrated into other templates) |

#### Step 2: Select Frameworks

Choose methodologies based on task type:

```typescript
interface FrameworkSelection {
  taskType: string;
  primaryFrameworks: string[];
  secondaryFrameworks: string[];
}
```

**Framework selection logic**:
- Critique → Elements & Principles (primary), others as needed
- Collection → All frameworks
- Color → Color Theory only
- Technical → Pattern-Making + Textile only
- Trends → Trend Forecasting only

#### Step 3: Load References

Load reference files based on selected frameworks:

```typescript
interface ReferenceLoad {
  frameworks: string[];
  references: string[];
  estimatedTokens: number;
}
```

**Progressive disclosure**:
- Primary frameworks: Load immediately
- Secondary frameworks: Load on-demand if needed
- Token budget: Respect configured limits

#### Step 4: Execute Analysis

Apply selected frameworks systematically:

1. **Describe observations objectively** (what you see)
2. **Apply framework** (which methodology, what does it tell us?)
3. **Assess effect** (how does this serve or conflict with intent?)
4. **Provide recommendation** (specific adjustment with expected outcome)

#### Step 5: Generate Output

Use appropriate template from `assets/templates/`:

- **Comprehensive critique**: `critique-structured-feedback.md`
- **Collection analysis**: `collection-development-analysis.md`
- **Color palette**: `color-palette-analysis.md`
- **Technical report**: `technical-feasibility-report.md`

---

## Input/Output Schemas

### Input Schema (Implicit)

The skill accepts natural language input describing:

- Design or collection to analyze
- Specific questions or concerns
- Design intent (optional but helpful)
- Context (market, season, wearer, etc.)

**Format**: Free-form text, no schema requirements

---

### Output Schema (Implicit)

The skill produces structured markdown output following template structure:

```typescript
interface SkillOutput {
  templateType: 'critique' | 'collection' | 'color' | 'technical';
  structure: {
    executiveSummary: string;
    frameworksApplied: string[];
    strengths: StrengthSection[];
    developmentOpportunities: OpportunitySection[];
    technicalAssessment?: TechnicalSection;
    trendAlignment?: TrendSection;
    colorAssessment?: ColorSection;
    recommendations: string[];
    overallAssessment: string;
  };
}
```

---

## Tool Invocation

### Available Tools

The skill integrates these tools:

| Tool | Purpose | When Used |
|------|---------|-----------|
| `analyze_elements_principles` | Systematic evaluation of elements and principles | Visual composition analysis |
| `evaluate_silhouette_proportion` | Body-form and visual weight assessment | Silhouette and proportion questions |
| `generate_color_palette` | Color theory-based palette generation | Color development requests |
| `assess_trend_alignment` | Macro/micro trend position analysis | Trend-related inquiries |
| `check_technical_feasibility` | Pattern-making and construction assessment | Technical feasibility questions |
| `structure_critique` | Template-based critique generation | Structured feedback delivery |
| `score_design` | Quantitative design evaluation | Comparative scoring requests |

### Tool Schemas

See `scripts/tools/tool-definitions.md` for complete tool schemas.

---

## Hook System

### Available Hooks

The skill uses these lifecycle hooks:

| Hook | Trigger | Purpose |
|------|---------|---------|
| `beforeAnalysis` | Before analysis begins | Validate inputs, load configuration |
| `selectFrameworks` | When selecting frameworks | Determine methodologies to apply |
| `beforeLoadReferences` | Before loading references | Optimize reference loading |
| `beforeToolExecution` | Before tool execution | Validate tool inputs |
| `onAnalysisProgress` | During analysis | Monitor progress, emit events |
| `onAnalysisComplete` | After analysis | Record metrics, log completion |
| `beforeOutputGeneration` | Before generating output | Select template, validate structure |
| `afterAnalysis` | After completion | Cleanup, emit final events |
| `onError` | On errors | Apply fallback strategies |

### Hook Schemas

See `scripts/hooks/lifecycle-hooks.md` for complete hook definitions.

---

## Configuration Management

### Configuration Schema

The skill uses type-safe configuration:

```typescript
interface SkillConfig {
  skill: {
    name: string;
    version: string;
    minClaudeVersion: string;
  };
  agentArchitecture: {
    routingStrategy: 'chain-of-thought' | 'modular-registry' | 'hybrid';
    maxAgentDepth: number;
    timeoutSeconds: number;
    fallbackBehavior: 'graceful-degrade' | 'fail-fast' | 'retry-with-backoff';
  };
  llmParameters: {
    defaultModel: string;
    temperature: number;
    maxTokens: number;
    enableCaching: boolean;
  };
  contextManagement: {
    maxContextTokens: number;
    tokenBudget: {
      skillInstructions: number;
      references: number;
      userContext: number;
      outputGeneration: number;
    };
    compressionStrategy: 'aggressive' | 'balanced' | 'minimal';
  };
  logging: {
    level: 'debug' | 'info' | 'warn' | 'error';
    structuredOutput: boolean;
    includeMetadata: boolean;
    logDecisionPoints: boolean;
  };
  featureFlags: {
    enableImageAnalysis: boolean;
    enableMarketData: boolean;
    enableSustainabilityScoring: boolean;
    enableCostEstimation: boolean;
  };
  toolRegistry: {
    enabledTools: string[];
    toolTimeouts: Record<string, number>;
  };
  guardrails: {
    maxOutputLength: number;
    requireMethodologyCitation: boolean;
    confidenceThreshold: number;
    allowUncertainty: boolean;
  };
}
```

### Configuration File

`config/skill-config.json` contains current configuration.

### Configuration Schema

`config/skill-config.schema.json` validates configuration.

---

## Validation System

### Input Validation

**Implicit validation**: Natural language input doesn't require schema validation.

**Tool input validation**: Each tool validates its inputs against JSON schemas.

---

### Output Validation

**Template validation**: Output structure validated against template requirements.

**Quality validation**: Output checked for:
- Framework citation (are methodologies named?)
- Intent alignment (does feedback connect to goals?)
- Specificity (are recommendations actionable?)
- Guardrails (are limitations acknowledged?)

---

## Error Handling

### Error Types

| Error Type | Severity | Recovery Strategy |
|------------|----------|-------------------|
| **Reference load failure** | Error | Use alternative reference, continue with reduced context |
| **Tool execution timeout** | Error | Return simplified result, continue with partial analysis |
| **Template not found** | Error | Use default template structure |
| **Configuration error** | Warning | Use default configuration values |
| **Fatal error** | Fatal | Gracefully fail with informative error message |

### Error Response Format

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

## Performance Monitoring

### Metrics Collection

The skill collects these metrics:

```typescript
interface SkillMetrics {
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

### Logging

**Structured logging**: All events logged with:

- Timestamp
- Event type
- Context (framework, tool, reference)
- Duration (if applicable)
- Token usage (if applicable)

**Log levels**: debug, info, warn, error (configurable)

---

## Extension Points

### Adding New Frameworks

1. Create reference file in `references/`
2. Document framework in reference file
3. Update framework selection table in SKILL.md
4. Update `SKILL_REGISTRY.md` with framework details

---

### Adding New Tools

1. Define tool in `scripts/tools/tool-definitions.md`
2. Create input/output JSON schemas
3. Implement execution handler
4. Register tool in `config/skill-config.json`
5. Update `SKILL_REGISTRY.md` with tool details

---

### Adding New Templates

1. Create template in `assets/templates/`
2. Document template structure
3. Update template selection logic in SKILL.md
4. Update `SKILL_REGISTRY.md` with template details

---

## Quality Assurance

### Testing

**Test cases**: See `evals/evals.json`

**Test execution**:
1. Run test cases with skill enabled
2. Run baseline test cases without skill
3. Compare outputs qualitatively and quantitatively
4. Generate benchmark report

**Evaluation criteria**:
- Framework application (are methodologies correctly applied?)
- Output structure (does output follow templates?)
- Specificity (are recommendations actionable?)
- Guardrails (are limitations acknowledged?)

---

## Documentation Structure

### Core Documentation

| File | Purpose |
|------|---------|
| `SKILL.md` | Main skill instructions (always loaded when skill triggers) |
| `CLAUDE.md` | Operating instructions for future Claude instances |
| `README.md` | Project overview and setup guide |
| `SKILL_REGISTRY.md` | This file — complete skill documentation |

### Reference Documentation

| Directory | Purpose |
|-----------|---------|
| `references/` | Framework-specific methodology references |
| `assets/templates/` | Output structure templates |
| `scripts/hooks/` | Hook system documentation |
| `scripts/tools/` | Tool definitions and schemas |
| `config/` | Configuration files and schemas |
| `docs/` | Additional documentation |
| `examples/` | Usage examples |

---

## Key Terms

| Term | Definition |
|------|------------|
| **Skill** | Complete analysis package with instructions, references, tools |
| **Framework** | Established methodology for analysis |
| **Reference** | Detailed methodology documentation |
| **Tool** | Reusable analysis function with schema |
| **Hook** | Event-driven callback at lifecycle points |
| **Template** | Output structure guide |
| **Configuration** | Type-safe skill behavior settings |
| **Resolution** | Process of determining if skill applies to request |
| **Execution** | Process of applying skill to complete task |

---

## Dependencies

### Required

- Claude 4.5 or higher
- SKILL.md (skill definition)
- Reference files (framework methodologies)

### Optional

- Configuration files (`config/skill-config.json`)
- Tools (tool definitions)
- Templates (output templates)
- Hooks (lifecycle management)

---

## For Further Reference

- Skill instructions: `SKILL.md`
- Framework methodologies: `references/*.md`
- Tool definitions: `scripts/tools/tool-definitions.md`
- Hook system: `scripts/hooks/lifecycle-hooks.md`
- Configuration: `config/skill-config.json`
- Evaluation: `evals/evals.json`
