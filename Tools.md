# Tools

## dhli (interpreter)
### Ordinary execution
the ordinary (one-way) execution if you put no option.

E.g. `stack exec dhli -- example/sample.dhl`

```
0: 
a(b). 

1: X -> b :- X -> c ~> 
a(c). 
```


### Non-deterministic execution

put `--nd` for the non-deterministic execution 
E.g. `stack exec dhli -- example/nd1.dhl --nd`

## dhlvis (visualizer)

- `dhlvis`
  - visualizes the graph rewriting process in the ordinary execution.
    - E.g. `stack exec dhlvis -- example/cube.dhl`


## stateViewer (state space visualizer)
- `stateViewer`
  - visualizes the state space (all possible states and the transitions).
    - E.g. `stack exec stateViewer -- example/nd1.dhl`

![stateViewer_nd1](https://github.com/sano-jin/vertex/blob/develop/doc/stateViewer_nd1.png)

