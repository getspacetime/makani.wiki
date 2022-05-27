# Goal
Provide a default theme, but still allow customization with Tailwind.

## Existing Patterns

To modify themes, structures, and sizes many libraries provide an `enum`. What needs to be determined is,

1. Does this pattern work with extensibility in Tailwind?
2. If so, how would this look to a user of the library?

```csharp
public enum Color 
{
  Primary,
  Secondary,
  // etc
}
```

For sizing, many libraries provide an enum such as `Size`
```csharp
public enum Size
{
  Small,
  Medium,
  Large,
}
```
