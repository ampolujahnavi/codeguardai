# CodeGuard AI - Analyzer API Contract

## Purpose
All language analyzers must return findings using the same JSON response structure.

## Supported Languages
- Python
- JavaScript
- Java
- C
- C++

## Standard Analyzer Response
```json
{
  "language": "javascript",
  "issues": [
    {
      "tool": "ESLint",
      "rule_id": "no-undef",
      "severity": "error",
      "message": "Undefined variable detected",
      "line": 5,
      "column": 3,
      "suggestion": "Declare the variable before using it"
    }
  ]
}
```

## Field Definitions
| Field | Description |
|---|---|
| language | Detected programming language |
| issues | List of findings |
| tool | Analyzer name |
| rule_id | Analyzer rule identifier, when available |
| severity | error, warning, or info |
| message | Description of the finding |
| line | Source line number, starting at 1 |
| column | Source column number, starting at 1 |
| suggestion | Optional improvement suggestion |

## Important Rules
- All analyzers must follow this response structure.
- Use the same severity values: error, warning, info.
- Line and column numbers start at 1.
- Preserve the original analyzer message where practical.
- Use null when a location is unavailable.
- Suggestions are optional.
- Never invent issues or claim that code is bug-free.

## Empty Result Example
```json
{
  "language": "python",
  "issues": []
}
```

## Integration
The backend receives analyzer results and sends the normalized response to the React frontend.
