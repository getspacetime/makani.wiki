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

### Option 1: Use `@apply` to create custom classes

* Use `@apply` to combine Tailwind classes into custom CSS
* Add a [Parameter] that allows the caller of the component to pass in their own Tailwind classes, effectively overriding the built-in style

**Pros**
* Provides default styling to components
* Easy adoption, familiar pattern for those used to other libraries such as Bootstrap

**Cons**
* See note below from Tailwind Documentation.

> Use Tailwind’s utilities directly in your markup the way they are intended to be used, and don’t abuse the @apply feature to do things like this > and you will have a much better experience.

[Tailwind docs for @apply](https://tailwindcss.com/docs/reusing-styles#extracting-classes-with-apply)
