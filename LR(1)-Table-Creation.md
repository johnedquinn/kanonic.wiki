## LR(0) Automaton

After parsing the Kanonic file, the Kanonic tool creates an LR(0) automaton using the collected tokens and rules.
According to the "Introduction to Compilers and Language Design" by Douglas Thain:

> The LR(0) automaton is also variously known as the canonical collection or the compact finite state
> machine of the grammar.
>
> **Introduction to Compilers and Language Design**, *Douglas Thain*

To create the LR(0) automaton, the following approach is taken:

> The automaton is constructed as follows. State 0 is created by taking the production for the start symbol (P → E)
> and adding a dot at the begin- ning of the right hand side. This indicates that we expect to see a complete program,
> but have not yet consumed any symbols. This is known as the kernel of the state.
>
> Then, we compute the closure of the state as follows. For each item in the state with a non-terminal X immediately to
> the right of the dot, we add all rules in the grammar that have X as the left hand side. The newly added items have a
> dot at the beginning of the right hand side.
>
> The procedure continues until no new items can be added
>
> **Introduction to Compilers and Language Design**, *Douglas Thain*

## LR(0) to LR(1)

During generation, the states of the machine are merged to create the LR(1) automaton.

## LR(1) Parse Table

Given the LR(1) automaton, the Kanonic tool creates an LR(1) Parse Table using the following algorithm:

> Push S0 onto S.
> Let a be the first input token.
>
> Loop:
>   - Let s be the top of the stack.
>   - If ACTION[s, a] is accept:
>     - Parse complete.
>   - Else if ACTION[s, a] is shift t:
>     - Push state t on the stack.
>     - Let a be the next input token.
>   - Else if ACTION[s, a] is reduce A → β:
>     - Pop states corresponding to β from the stack.
>     - Let t be the top of stack.
>     - Push GOTO[t, A] onto the stack.
>   - Otherwise:
>     - Halt with a parse error.
>
> **Introduction to Compilers and Language Design**, *Douglas Thain*