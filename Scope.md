## Scope
> Scope is designed to test and verify a scope against an entity

### Eval

     OGX.Scope.eval(_SCOPE_EXPRESSION_, _SCOPE_);

### Scope Expression
> A Scope Expression contains the testing part. For instance, if you wish to test an entity scope and check if it has the required scope:

      OGX.Scope.eval('admin|manager', entity.scope);