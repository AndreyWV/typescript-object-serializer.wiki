If other application send you `null` value instead of nothing and you want to use default value of property, for example
```typescript
class Person {
  @property()
  public readonly credentials: Credential[] = [];
}

const personWithoutCredentials = deserialize(Person, {});
console.log(personWithoutCredentials);  // Person { credentials: [] }

const personWithNullCredentials = deserialize(Person, {
  credentials: null,
});
console.log(personWithNullCredentials);  // Person { credentials: null }
// personWithNullCredentials.credentials.find() Will throw error
```

To use default value instead of `null` add custom modifier
```typescript
class EmptyValueModifier extends Modifier {
  public onDeserialize(data: unknown): unknown {
    return data ?? undefined;
  }
}

class Person {
  @property()
  @modifier(EmptyValueModifier)
  public readonly credentials: Credential[] = [];
}

const personWithDefaultCredentials = deserialize(Person, {
  credentials: null,
});
console.log(personWithDefaultCredentials);  // Person { credentials: []}
```