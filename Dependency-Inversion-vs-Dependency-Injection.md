## Dependency Inversion
- Dependency inversion should not depend on low-level implementations, but instead, rely on high-level abstractions.
- Program against **interfaces** not implementations.

## Dependency Injection
- Dependency Injection separates creation from use.

_Non Inverted Way
```javascript
function preparePizza() {
 const grandmasPizzaRecipe = GrandmasPizzaRecipe()
 const grandmaPizzaPreparer = GrandmaPizzaPreparer()
 
 return grandmaPizzaPreparer.preparePizza(grandmasPizzaRecipe)
}
```

_Inverted Way
```javascript
function preparePizza(recipe: IPizzaRecipe, preparer: IPizzaPreparer) {
  return preparer.preparePizza(recipe)
}
```

