The `source-modification` feature provides the capability to modify/remove existing syntax trees from compilation as free as we add additional sources to it.

# New API
### SyntaxTreesProvider
**Definition**: `Microsoft.CodeAnalysis.IncrementalGeneratorInitializationContext.SyntaxTreesProvider`
```CSharp
public IncrementalValuesProvider<SyntaxTree> SyntaxTreesProvider { get; } // C#
```
```VB
Public Readonly Property SyntaxTreesProvider As IncrementalValuesProvider(Of SyntaxTree) ' Visual Basic
```
### InsertText
Insert a new text into the file at the specified position.

**Definition**: `Microsoft.CodeAnalysis.GeneratorExecutionContext.InsertText` and `Microsoft.CodeAnalysis.SourceProductionContext.InsertText`
```CSharp
public void InsertText(SyntaxTree tree, int position, string newText) // C#
```
```VB
Public Sub InsertText(tree As SyntaxTree, position As Position, newText As String) ' Visual Basic
```
* `tree`: An existing `SyntaxTree` in `Compilation`.
* `position`: Character position to insert the text.
* `newText`: Text to insert.
### ReplaceText
Replace the text in the file in the specified span.

**Definition**: `Microsoft.CodeAnalysis.GeneratorExecutionContext.ReplaceText` and `Microsoft.CodeAnalysis.SourceProductionContext.ReplaceText`
```CSharp
public void ReplaceText(SyntaxTree tree, TextSpan span, string newText) // C#
```
```VB
Public Sub ReplaceText(tree As SyntaxTree, span As TextSpan, newText As String) ' Visual Basic
```
* `tree`: An existing `SyntaxTree` in `Compilation`.
* `span`: Character position span of the original text to be replaced.
* `newText`: Text to insert.
### RemoveText
Remove the text in the file in the specified span.

**Definition**: `Microsoft.CodeAnalysis.GeneratorExecutionContext.RemoveText` and `Microsoft.CodeAnalysis.SourceProductionContext.RemoveText`
```CSharp
public void RemoveText(SyntaxTree tree, TextSpan span) // C#
```
```VB
Public Sub RemoveText(tree As SyntaxTree, span As TextSpan) ' Visual Basic
```
* `tree`: An existing `SyntaxTree` in `Compilation`.
* `span`: Character position span of the original text to be removed.
### ReplaceSource
Replace the syntax tree of the file with a new syntax tree.

**Definition**: `Microsoft.CodeAnalysis.GeneratorExecutionContext.ReplaceSource` and `Microsoft.CodeAnalysis.SourceProductionContext.ReplaceSource`
```CSharp
public void ReplaceSource(SyntaxTree oldTree, SyntaxTree newTree) // C#
```
```VB
Public Sub ReplaceSource(oldTree As SyntaxTree, newTree As SyntaxTree) ' Visual Basic
```
* `oldTree`: An existing `SyntaxTree` in `Compilation` to be replaced with.
* `newTree`: The new `SyntaxTree` to replace `oldTree`.
### RemoveSource
Removes a source from the compilation.

**Definition**: `Microsoft.CodeAnalysis.GeneratorExecutionContext.RemoveSource` and `Microsoft.CodeAnalysis.SourceProductionContext.RemoveSource`
```CSharp
public void RemoveSource(SyntaxTree tree) // C#
```
```VB
Public Sub RemoveSource(tree As SyntaxTree) ' Visual Basic
```
* `tree`: An existing `SyntaxTree` in `Compilation`.

# Sample
```CSharp
using Microsoft.CodeAnalysis;
using Microsoft.CodeAnalysis.CSharp;
using Microsoft.CodeAnalysis.CSharp.Syntax;

[Generator(LanguageNames.CSharp)]
public class ModificativeSourceGenerator : IIncrementalGenerator
{
    public void Initialize(IncrementalGeneratorInitializationContext context) => context.RegisterSourceOutput(context.SyntaxTreesProvider, ModifySource);

    private static ModifySource(SourceProductionContext context, SyntaxTree tree)
    {
        var root = tree.GetCompilationUnitRoot(context.CancellationToken);
        var typeDecls = root.DescendantNodes().OfType<TypeDeclarationSyntax>();
        foreach (var decl in typeDecls)
        {
            switch (decl)
            {
                case ClassDeclarationSyntax classDecl
                    when classDecl.Modifiers.All(static token => token.Kind() != SyntaxKind.PartialKeyword):
                    context.InsertText(tree, classDecl.Keyword.Position, SyntaxFacts.GetText(SyntaxKind.PartialKeyword) + " ");
                    break;
                case StructDeclarationSyntax structDecl:
                    context.ReplaceText(tree, structDecl.Keyword.Span, SyntaxFacts.GetText(SyntaxKind.ClassKeyword));
                    break;
                case EnumDeclarationSyntax enumDecl
                    when enumDecl.BaseList is not null:
                    context.RemoveText(tree, enumDecl.BaseList.Span);
                    break;
            }
        }
    }
}
```
This example demonstrate how to use `InsertText`, `ReplaceText` and `RemoveText`.

We find all C# class declaration syntaxes and insert `partial` keyword if the declaration is not partial.

We find all C# struct declaration syntaxes and replace `struct` keyword with `class` keyword.

We find all C# enum declaration syntaxes and remove their underlying type declaration if present.

However, be careful when using this feature. Exception will be thrown if `TextChange` spans overlap with each other, which means user not only should keep all `TextChange` spans exclusive in every single source generator, but also should do it among all source generators.