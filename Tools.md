# Tools

## dhli (interpreter)
### Ordinary execution
the ordinary (one-way) execution if you put no option.

E.g. `stack exec dhli -- example/sample.dhl`

If the `example/sample.dhl` is the following,
```
a(b).
X -> b :- X -> c.
```

the output will be the following
```
0: 
a(b). 

1: X -> b :- X -> c ~> 
a(c). 
```

### Non-deterministic execution

put `--nd` for the non-deterministic execution 

E.g. `stack exec dhli -- example/nd/cycle.dhl --nd`

If the `example/nd/cycle.dhl` is the following,

```
a.
a :- b.
b :- c.
c :- d.
d :- e.
e :- f.
f :- a.
```

the output will be the following

```
0: a. 
1: b. 
2: c. 
3: d. 
4: e. 
5: f. 

'# of States'(stored)  = 6.
'# of States'(end)     = 0.
'# of Transitions'     = 6.

Termianl state(s):

```

## dhlvis (visualizer)

visualizes the graph rewriting process in the ordinary execution.

E.g. `stack exec dhlvis -- example/vis/cube.dhl`

If the `example/vis/cube.dhl` is the following,

```
\X Y Z W U V S T.(
   X -> a(Z, W),
   Y -> a(W),
   Z -> a(U, V),
   W -> a(V),
   U -> a(S, T),
   V -> a(T),
   S -> a(X, Y),
   T -> a(Y)
)
```

the output will be the following

![Cube](https://github.com/sano-jin/vertex/blob/develop/doc/dhlvis_cube.png)

## stateViewer (state transition space visualizer)

Visualizes the state space (all possible states and the transitions).

E.g. `stack exec stateViewer -- example/nd/cycle.dhl`

If the `example/nd/cycle.dhl` is the following,

```
a.
a :- b.
b :- c.
c :- d.
d :- e.
e :- f.
f :- a.
```

the output will be the following

![stateViewer_nd1](https://github.com/sano-jin/vertex/blob/develop/doc/stateViewer_nd1.png)

