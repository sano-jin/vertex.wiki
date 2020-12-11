# Language basis
## Atoms and Links
DHLMNtal program is consists of *graphs*. Graphs are consists of *Atoms* (= nodes) and *Links* (= directed hyper edges).

 
- Links
  - link are denoted by identifiers starting from capital letters.
  - Here, we mainly use `X` to denote a link name.
- Atoms
  - An atom has its *name* and *ports*. The name can be an identifier starting from small lettes.
  - Here, we shall use `p` to denotes an atom name when describing the definitions.


Here is a syntax. Notice `P` is a process (= program).

```
P (process) ::= ()                 (null)
   | X -> p(X1, ..., Xm)  (m >= 0) (atom)
   | (P, P)                        (molecule)
   | \X.P                          (link creation)
   | (P :- P)                      (rule)
```

For example, you may write like this.
```
\X.\Y.(X -> a(Y), Y -> b())
```
This denotes the graph that has two nodes, `a` and `b`, and there is a directed edge `Y` staring from the node `a`'s port pointing to the node `b`. Actually, we can forget the `X` because this never occurres on the atom's ports.

Ok, let's run this program. Write down the former code, save it as `test1.dhl` and your first attepmt on this language is the following (or maybe not :)).

```bash
stack run test1.dhl
```


You will get something like this.
```
0:
a(b).
```

- `0:` means that this is the initial (0th) state.
- `a(b)` is as same as the former `\X.\Y.(X -> a(Y), Y -> b())` since
  - you can omit the parentheses if the atom has no ports (i.e. `b()` can be written as `b`),
  - you can omit the link that never occurres on the atom's ports (i.e. `X -> a(Y)` can be written as `a(Y)`) and
  - you can embed the atom in a port and omit the link creation and the link if the *incomming link* (the link on the left side of the arrow) also occurres on the port and there is no other occurrence in the link creation (i.e. `\Y.(a(Y), Y -> b)` can be written as `a(b)`).

Confused ? Then the `dhlvis` is the best choice. Run the following and obtain the image of the graph.
```
stack run dhlvis -- test1.dhl
```
![The graphical image of the test1.dhl](https://github.com/sano-jin/vertex/blob/develop/doc/dhlvis_sample1-1.png)

Press ESC to terminate.

Released ? Ok then let's move on.


## Rules
The former output `a(b).` was ended with a period. This is used to separate graphs with (rewriting) *rules*. You can always use commmas and parentheses, technically, a period is just comma with weaker associativity, but using period make it seems simpler!

A rule `(P :- Q)` is consists of the left hand-side `P` and the right hand side `Q`. The calculation of this language proceeds with these rules matching their left hand-side with the subgraph of the graph, and rewriting it to their right hand-side.

Let's consider the following program.
```
a. a :- b.
```
This can be reduced as the following
```
b. a :- b.
```
Notice the rule remains. It tries to rewrite until it fails.

Ok, then let's run the following program.
```
a(b). X -> b :- X -> c.
```
After saving this as `test2`, run `stack run test2`. You will get the following output.
```
0:
a(b).

1: X -> b :- X -> c ~>
a(c).
```
This shows
- The initial state is the `a(b)` (and the rule),
- the reduction `~>` proceeds with a rule `X -> b :- X -> c` and
- the second and the terminal state is `a(c).` (and the rule).

Notice that the rule is hided for the simplicity but it does exist throughout the calculation process.



![The graphical image of the test1.dhl](https://github.com/sano-jin/vertex/blob/develop/doc/dhlvis_sample1-2.png)

Press SPACE to reduce (rewrite) 1 step.

## Non-detereminisity
DHLMNtal has non-detereminisity.
Rules can rewrite graph as long as they matches, they are not ordered. 

For example, the resulting graph of `a. a :- b. a :- c` can be `b` or `c`.

You can use `--nd` (non-deterministic) option to construct the state space (all possible states and reduction).

This can be applied to the not-terminating program.

For example, `example/Nd/cycle.dhl` is a following program.
```
a.

a :- b.
b :- c.
c :- d.
d :- e.
e :- f.
f :- a.
```

You can run this with the `--nd` option.
```bash
stack run  -- example/nd/cycle.dhl --nd
```

The result should be the following.
```
Terminal state(s):

'# of States'(stored)  = 6.
'# of States'(end)     = 0.
'# of Transitions'     = 6.
```

You can get more detailed information with `--show-all` option.

```
stack run  -- example/nd/cycle.dhl --nd --show-all
```
will result
```
State(s):
0: a. 
1: b. 
2: c. 
3: d. 
4: e. 
5: f. 

Terminal state(s):

Transiton(s):
0 ~> 1 with a rule "a :- b".
1 ~> 2 with a rule "b :- c".
2 ~> 3 with a rule "c :- d".
3 ~> 4 with a rule "d :- e".
4 ~> 5 with a rule "e :- f".
5 ~> 0 with a rule "f :- a".

'# of States'(stored)  = 6.
'# of States'(end)     = 0.
'# of Transitions'     = 6.
```


Also, you can visualize the state space.

Run `stateViewer` as below.

```bash
stack run stateViewer  -- example/Nd/cycle.dhl
```

![stateViewer_nd1](https://github.com/sano-jin/vertex/blob/develop/doc/stateViewer_nd1.png)

You can easily see that the transitions are forming a cycle and there is no terminal state.


## More information a about this language

See [here](https://github.com/sano-jin/vertex/blob/master/semantics.md) to get more description about semantics.
[This pdf](https://github.com/sano-jin/vertex/blob/master/doc/Directed_HyperFlatLMNtal.pdf) also describes the semantics.

Also, feel free to take a look at the [Slide](https://github.com/sano-jin/vertex/blob/master/doc/DHLMNtal.pdf) (its written in Japanese though).

