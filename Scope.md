## Scope
> Scope is designed to test and verify a scope against an entity

### Eval

     OGX.Scope.eval(_SCOPE_EXPRESSION_, _SCOPE_);

### Scope Expression
> A Scope Expression contains the testing part. For instance, if you wish to test an entity scope and check if it has the required scope:

      OGX.Scope.eval('manager', entity.scope);

> Consider the entity

      let entity = {scope:'admin'};

> It can also be composed with logical operator, in this case we test if the entity.scope has either `admin` or `support` **and** `csuite` scopes

      const has_required_scope = OGX.Scope.eval('admin|(support+csuite)', entity.scope);
      //true

      const has_required_scope = OGX.Scope.eval('manager|(support+csuite)', entity.scope);
      //false

