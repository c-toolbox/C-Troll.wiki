# V1 -> V2
## Programs
1. The string list of clusters has to become a list of objects with the `name` key instead
Example
```json
  "clusters": [
    "Local",
    "Local+Office",
    "Local+Home"
  ]
```
must become:
```json
  "clusters": [
    { "name": "Local" },
    { "name": "Local+Office" },
    { "name": "Local+Home" }
  ]
```