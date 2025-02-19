## Summary

SourceLoupe rules are written in TypeScript and leverage tree-sitter in order to parse and analyze a given codebase. The current rules apply to the Apex language, but the library is designed to work with any tree-sitter grammar.


Configuring a SourceLoup rule is done via the various annotations that apply to the rule's class. The meaning and function of these attributes can be found in the in-line documentation for the base rule class, ScanRule.

The most important annotation is  `query`. This contains the tree-sitter query that is run against the target source code before anything else. It populates the 'working set' to be analyzed. Within the rule's implementation, you can traverse outside of the bounds of this structure but it's not recommended. Leverage the query as much as  possible, and use it for regular expressions. Logic in the rule's code will probably be than anything in the query.


```TypeScript
import {....}

@name("UnusedLocalVariable")
@category("bestpractices")
@context("scan")
@message("Unused variable detected.")
@suggestion("If a variable is no longer used, remove it from the source to minimize clutter and avoid confusion.")
@priority(1)
@query("(parser_output)@p")
@regex("")
export class UnusedLocalVariable extends ScanRule {
    validateNodes(nodes: Parser.SyntaxNode[]): ScanResult[] {
         // Rule code here
    }
}
```

