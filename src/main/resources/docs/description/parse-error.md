This checks that each JSON file can be parsed. A file that the parser rejects, such as one with an unclosed string, a missing value or a stray comma, is reported at the line where parsing failed.

```json
{
  "foo": "xpto,
  "foo2": 42
}

// the string for "foo" is never closed, so the file cannot be parsed
```
