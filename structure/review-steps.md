# The order of the steps

```mermaid
flowchart TD
  A[Push on GitHub] --> B{Is the signature right?}
  B -- no --> X[Rejected]
  B -- yes --> C{Seen before?}
  C -- yes --> Y[Ignored]
  C -- no --> D[Drop lock, minified and vendor files]
  D --> E[Replace keys and tokens with a marker]
  E --> F[The model writes the review]
  F --> G[Report saved for that customer only]
```

## Folders

| Part | What it holds |
|---|---|
| `webhook` | Receives the message and checks the signature |
| `analyzer` | Cleans the change, hides secrets, asks the model |
| `pipeline` | Runs the steps in order |
| `database` | Tables and the rules between customers |
| `delivery` | Sends the report |
| `tests` | The 81 tests |
