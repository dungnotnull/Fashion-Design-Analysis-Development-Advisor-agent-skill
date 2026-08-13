# Tool Definitions — Fashion Design Analysis Advisor

> Production-grade tool definitions with JSON schemas, execution handlers, and validation logic.

---

## Tool System Overview

The tool system provides:

- **Tool registration**: Define available tools with schemas
- **Input validation**: Validate tool inputs against JSON schemas
- **Execution handlers**: Process tool requests and return results
- **Error handling**: Graceful error handling with fallback strategies
- **Performance monitoring**: Track tool execution time and token usage
- **Timeout management**: Enforce tool execution timeouts

---

## Tool Registry

### Registered Tools

| Tool ID | Purpose | Timeout | Schema Version |
|---------|---------|---------|----------------|
| `analyze_elements_principles` | Systematic evaluation of elements and principles of design | 30s | 1.0 |
| `evaluate_silhouette_proportion` | Body-form and visual weight assessment | 20s | 1.0 |
| `generate_color_palette` | Color theory-based palette generation | 15s | 1.0 |
| `assess_trend_alignment` | Macro/micro trend position analysis | 25s | 1.0 |
| `check_technical_feasibility` | Pattern-making and construction assessment | 30s | 1.0 |
| `structure_critique` | Template-based critique generation | 20s | 1.0 |
| `score_design` | Quantitative design evaluation | 15s | 1.0 |

---

## Tool Definitions

### Tool 1: analyze_elements_principles

**Purpose**: Systematic evaluation of elements (line, shape, form, color, texture) and principles (balance, proportion, rhythm, emphasis, unity, variety) of design.

**Input Schema**:
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "Analyze Elements & Principles",
  "type": "object",
  "properties": {
    "designDescription": {
      "type": "string",
      "description": "Text description or image analysis of the design"
    },
    "focusAreas": {
      "type": "array",
      "items": {
        "type": "string",
        "enum": ["line", "shape", "form", "color", "texture", "balance", "proportion", "rhythm", "emphasis", "unity", "variety"]
      },
      "description": "Specific elements or principles to analyze (empty = all)"
    },
    "designIntent": {
      "type": "string",
      "description": "Stated intent for mood, market, wearer, season"
    }
  },
  "required": ["designDescription"]
}
```

**Output Schema**:
```json
{
  "type": "object",
  "properties": {
    "elementsAnalysis": {
      "type": "object",
      "properties": {
        "line": {"type": "string"},
        "shape": {"type": "string"},
        "form": {"type": "string"},
        "color": {"type": "string"},
        "texture": {"type": "string"}
      }
    },
    "principlesAnalysis": {
      "type": "object",
      "properties": {
        "balance": {"type": "string"},
        "proportion": {"type": "string"},
        "rhythm": {"type": "string"},
        "emphasis": {"type": "string"},
        "unity": {"type": "string"},
        "variety": {"type": "string"}
      }
    },
    "strengths": {"type": "array", "items": {"type": "string"}},
    "developmentOpportunities": {"type": "array", "items": {"type": "string"}}
  }
}
```

**Execution Handler**: Process design description through elements & principles framework from `references/elements-principles-design.md`.

---

### Tool 2: evaluate_silhouette_proportion

**Purpose**: Body-form and visual weight assessment using classical proportion systems.

**Input Schema**:
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "Evaluate Silhouette & Proportion",
  "type": "object",
  "properties": {
    "designDescription": {
      "type": "string",
      "description": "Text description or image analysis of the design"
    },
    "bodyType": {
      "type": "string",
      "enum": ["hourglass", "pear", "inverted-triangle", "rectangle", "apple", "unknown"],
      "description": "Body type for proportion analysis"
    },
    "proportionSystem": {
      "type": "string",
      "enum": ["golden-ratio", "rule-of-thirds", "root-rectangles", "custom"],
      "description": "Proportion system to apply (default: automatic detection)"
    },
    "designIntent": {
      "type": "string",
      "description": "Stated intent for silhouette and proportion effect"
    }
  },
  "required": ["designDescription"]
}
```

**Output Schema**:
```json
{
  "type": "object",
  "properties": {
    "silhouetteType": {"type": "string"},
    "bodyFormRelationship": {"type": "string"},
    "proportionAnalysis": {"type": "string"},
    "visualWeightDistribution": {"type": "string"},
    "recommendations": {"type": "array", "items": {"type": "string"}}
  }
}
```

**Execution Handler**: Process design description through silhouette & proportion framework from `references/silhouette-proportion-theory.md`.

---

### Tool 3: generate_color_palette

**Purpose**: Color theory-based palette generation for collections or specific garments.

**Input Schema**:
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "Generate Color Palette",
  "type": "object",
  "properties": {
    "season": {
      "type": "string",
      "enum": ["spring", "summer", "autumn", "winter", "seasonless"],
      "description": "Target season for palette"
    },
    "mood": {
      "type": "string",
      "enum": ["energetic", "calm", "romantic", "professional", "playful", "sophisticated", "edgy"],
      "description": "Target mood for palette"
    },
    "harmonyType": {
      "type": "string",
      "enum": ["monochromatic", "analogous", "complementary", "split-complementary", "triadic", "tetradic", "custom"],
      "description": "Color harmony type (default: automatic based on mood/season)"
    },
    "baseColor": {
      "type": "string",
      "description": "Base color to build palette from (hex or color name, optional)"
    },
    "designIntent": {
      "type": "string",
      "description": "Additional context for palette generation"
    }
  },
  "required": ["season", "mood"]
}
```

**Output Schema**:
```json
{
  "type": "object",
  "properties": {
    "paletteName": {"type": "string"},
    "harmonyType": {"type": "string"},
    "colors": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "name": {"type": "string"},
          "hex": {"type": "string"},
          "role": {"type": "string", "enum": ["dominant", "supporting", "accent"]},
          "psychology": {"type": "string"}
        }
      }
    },
    "rationale": {"type": "string"},
    "fabricRecommendations": {"type": "array", "items": {"type": "string"}}
  }
}
```

**Execution Handler**: Generate palette using color theory framework from `references/color-theory-palettes.md`.

---

### Tool 4: assess_trend_alignment

**Purpose**: Macro/micro trend position analysis using industry forecasting methodology.

**Input Schema**:
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "Assess Trend Alignment",
  "type": "object",
  "properties": {
    "designDescription": {
      "type": "string",
      "description": "Text description or image analysis of the design"
    },
    "market": {
      "type": "string",
      "enum": ["luxury", "contemporary", "bridge", "mass-market", "avant-garde"],
      "description": "Target market positioning"
    },
    "season": {
      "type": "string",
      "description": "Target season for trend analysis"
    },
    "knownTrends": {
      "type": "array",
      "items": {"type": "string"},
      "description": "Specific trends the designer is aware of or incorporating"
    },
    "designIntent": {
      "type": "string",
      "description": "Stated intent for trend positioning (e.g., trend-dominant, trend-accent, trend-inspired)"
    }
  },
  "required": ["designDescription"]
}
```

**Output Schema**:
```json
{
  "type": "object",
  "properties": {
    "macroTrendAlignment": {"type": "string"},
    "microTrendElements": {"type": "array", "items": {"type": "string"}},
    "trendStrategy": {"type": "string"},
    "lifecycleAnalysis": {"type": "object"},
    "authenticityAssessment": {"type": "string"},
    "recommendations": {"type": "array", "items": {"type": "string"}}
  }
}
```

**Execution Handler**: Analyze trends using forecasting methodology from `references/trend-forecasting-methodology.md`.

---

### Tool 5: check_technical_feasibility

**Purpose**: Pattern-making and construction feasibility assessment.

**Input Schema**:
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "Check Technical Feasibility",
  "type": "object",
  "properties": {
    "designDescription": {
      "type": "string",
      "description": "Text description or image analysis of the design"
    },
    "fabricType": {
      "type": "string",
      "description": "Intended fabric or fabric category"
    },
    "productionContext": {
      "type": "string",
      "enum": ["mass-production", "small-batch", "bespoke", "couture"],
      "description": "Production context for feasibility assessment"
    },
    "targetPricePoint": {
      "type": "string",
      "enum": ["luxury", "contemporary", "bridge", "mass-market", "budget"],
      "description": "Target price point affecting construction decisions"
    },
    "designIntent": {
      "type": "string",
      "description": "Additional context for feasibility analysis"
    }
  },
  "required": ["designDescription"]
}
```

**Output Schema**:
```json
{
  "type": "object",
  "properties": {
    "patternComplexity": {"type": "string", "enum": ["simple", "moderate", "complex", "very-complex"]},
    "constructionComplexity": {"type": "string", "enum": ["simple", "moderate", "complex", "very-complex"]},
    "wearabilityAssessment": {"type": "string"},
    "productionConsiderations": {"type": "array", "items": {"type": "string"}},
    "feasibilityScore": {"type": "number", "minimum": 1, "maximum": 5},
    "recommendations": {"type": "array", "items": {"type": "string"}}
  }
}
```

**Execution Handler**: Assess feasibility using pattern-making and textile frameworks from `references/pattern-making-fit.md` and `references/textile-behavior-drape.md`.

---

### Tool 6: structure_critique

**Purpose**: Template-based critique generation for structured feedback delivery.

**Input Schema**:
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "Structure Critique",
  "type": "object",
  "properties": {
    "critiqueType": {
      "type": "string",
      "enum": ["comprehensive", "focused", "collection"],
      "description": "Type of critique structure"
    },
    "analysisResults": {
      "type": "object",
      "description": "Analysis results from other tools to structure into critique"
    },
    "designIntent": {
      "type": "string",
      "description": "Designer's stated intent"
    },
    "focusAreas": {
      "type": "array",
      "items": {"type": "string"},
      "description": "Specific areas to focus critique on"
    }
  },
  "required": ["critiqueType", "analysisResults"]
}
```

**Output Schema**:
```json
{
  "type": "object",
  "properties": {
    "critiqueStructure": {"type": "string"},
    "templateUsed": {"type": "string"},
    "sections": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "title": {"type": "string"},
          "content": {"type": "string"},
          "framework": {"type": "string"}
        }
      }
    },
    "recommendations": {"type": "array", "items": {"type": "string"}}
  }
}
```

**Execution Handler**: Structure critique using templates from `assets/templates/` and framework from `references/critique-frameworks.md`.

---

### Tool 7: score_design

**Purpose**: Quantitative design evaluation for comparative assessment.

**Input Schema**:
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "Score Design",
  "type": "object",
  "properties": {
    "designDescription": {
      "type": "string",
      "description": "Text description or image analysis of the design"
    },
    "scoringCategories": {
      "type": "array",
      "items": {
        "type": "string",
        "enum": ["intent-clarity", "framework-application", "technical-execution", "trend-alignment", "innovation", "cohesion"]
      },
      "description": "Categories to score (empty = all)"
    },
    "designIntent": {
      "type": "string",
      "description": "Designer's stated intent for scoring context"
    }
  },
  "required": ["designDescription"]
}
```

**Output Schema**:
```json
{
  "type": "object",
  "properties": {
    "overallScore": {"type": "number", "minimum": 6, "maximum": 30},
    "categoryScores": {
      "type": "object",
      "properties": {
        "intent-clarity": {"type": "number", "minimum": 1, "maximum": 5},
        "framework-application": {"type": "number", "minimum": 1, "maximum": 5},
        "technical-execution": {"type": "number", "minimum": 1, "maximum": 5},
        "trend-alignment": {"type": "number", "minimum": 1, "maximum": 5},
        "innovation": {"type": "number", "minimum": 1, "maximum": 5},
        "cohesion": {"type": "number", "minimum": 1, "maximum": 5}
      }
    },
    "assessment": {"type": "string"},
    "strengths": {"type": "array", "items": {"type": "string"}},
    "developmentAreas": {"type": "array", "items": {"type": "string"}}
  }
}
```

**Execution Handler**: Score design using rubric from `references/critique-frameworks.md`.

---

## Tool Execution Flow

### 1. Tool Registration

Tools are registered in configuration:

```json
{
  "toolRegistry": {
    "enabledTools": [
      "analyze_elements_principles",
      "evaluate_silhouette_proportion",
      "generate_color_palette",
      "assess_trend_alignment",
      "check_technical_feasibility",
      "structure_critique",
      "score_design"
    ],
    "toolTimeouts": {
      "analyze_elements_principles": 30,
      "evaluate_silhouette_proportion": 20,
      "generate_color_palette": 15,
      "assess_trend_alignment": 25,
      "check_technical_feasibility": 30,
      "structure_critique": 20,
      "score_design": 15
    }
  }
}
```

---

### 2. Tool Invocation

Tools are invoked through the hook system:

1. `beforeToolExecution` hook validates inputs
2. Tool executes with timeout enforcement
3. `tool.completed` event emits result
4. Result returned to caller

---

### 3. Error Handling

Tool errors are handled gracefully:

| Error Type | Handler Strategy |
|------------|------------------|
| **Validation error** | Return detailed error message, don't execute |
| **Timeout** | Return partial result or error with timeout indication |
| **Execution error** | Return error message with fallback result if available |
| **Schema mismatch** | Return validation error with expected format |

---

## Tool Development Guide

### Creating New Tools

1. **Define tool ID**: Unique identifier
2. **Specify purpose**: Clear description of what tool does
3. **Create input schema**: JSON Schema for validation
4. **Create output schema**: JSON Schema for result structure
5. **Implement execution handler**: Core processing logic
6. **Register tool**: Add to configuration
7. **Document tool**: Update this file and `SKILL_REGISTRY.md`
8. **Test tool**: Verify with test cases

---

### Tool Best Practices

- **Validate inputs**: Use JSON Schema validation
- **Handle errors**: Graceful error handling with fallbacks
- **Return structured results**: Follow output schema
- **Document assumptions**: Clear documentation in tool description
- **Be efficient**: Respect timeouts and token budgets
- **Be idempotent**: Same inputs produce same outputs
- **Log appropriately**: Use structured logging

---

## Integration Points

Tools integrate with:

- **Hook system**: Tool invocation through hooks
- **Reference system**: Tools load relevant references
- **Template system**: Tools may use templates for output
- **Configuration system**: Tool behavior from config
- **Logging system**: Tool execution logging
- **Metrics system**: Tool performance tracking

---

## Key Terms

| Term | Definition |
|------|------------|
| **Tool** | Reusable analysis function with defined schema |
| **Input schema** | JSON Schema for tool input validation |
| **Output schema** | JSON Schema for tool result structure |
| **Execution handler** | Core processing logic for tool |
| **Timeout** | Maximum time allowed for tool execution |
| **Tool registry** | Central registry of available tools |

---

## For Further Reference

- Hook system: `scripts/hooks/lifecycle-hooks.md`
- Configuration: `config/skill-config.json`
- Reference files: `references/`
- Templates: `assets/templates/`
