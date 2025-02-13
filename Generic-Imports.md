The `generic-alias` feature provides the capability to declare generic using directives (in C#) / import clauses (in VB), and use generic name in codes to reference them.

Also implements imports in both languages to target to all types (like array, value tuple, pointer, function pointer, and even the type parameter of the alias!).

# Sample
```CSharp
using A<T> = T[];
using B<T> = (T, T, T);
using unsafe C<T> = T* where T : unmanaged;

System.Console.WriteLine(typeof(A<int>) == typeof(int[]));
System.Console.WriteLine(typeof(B<string>) == typeof(System.ValueTuple<string, string, string>);

unsafe
{
    int i = 20;
    C<int> p = &i;
    System.Console.WriteLine(p->ToString());
}

/* Console outputs:
True
True
20
*/
```