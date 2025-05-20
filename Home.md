# Vibe coding


## 1. Cursor
### 1.1 [Cursor rules](https://docs.cursor.com/context/rules)
  * Project rules
    * `.cursor/rules`
    * .cursorrules (Legacy)

Structure
```
project/
  .cursor/rules/        # Project-wide rules
  backend/
    server/
      .cursor/rules/    # Backend-specific rules
  frontend/
    .cursor/rules/      # Frontend-specific rules
```


### 1.2 Best practices for Rules
* Good rules are focused, actionable, and scoped.
* Keep rules concise. Under 500 lines is a good target
* Split large concepts into multiple, composable rules
* Provide concrete examples or referenced files when helpful
* Avoid vague guidance. Write rules the way you would write a clear internal doc
* Reuse rules when you find yourself repeating prompts in chat

### 1.3 [MCP](https://docs.cursor.com/context/model-context-protocol) (Model Context Protocol)
* Config in `.cursor/mcp.json`

