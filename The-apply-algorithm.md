**This page is currently under revision**

Let us first assume that we are only concerned with the Monoid defined over
`int` with `std::plus<int>` as its operation, i.e. the type of edge weights of the evmdd is
int and we evaluate the evmdd by summing up the edge weights along the given path.
In other words, we assume the type of an evmdd is `EVMDD<int, std::plus>`.
So, for the [template](http://www.cplusplus.com/doc/oldtutorial/templates/) parameters `<M,F>` we will in the following insert
`<int, std::plus<int>>` and the neutral element will be 0.

Recall that an evmdd E consists of an input value (of type int) and a root node
(called `source_node` in evmdd.h).

Now, given some function $`f`$, there are 3 cases relevant to generate the EVMDD
representing $`f`$:
 - $`f`$ represents a constant, e.g. $`f = 5`$
 - $`f`$ represents a variable, e.g. $`f = x`$
 - $`f`$ is the result of an operator applied to two functions, e.g. $`f = 2+x`$
  (here, the operator + is applied to the function $`2`$ and $`x`$)

For each case there is a corresponding method in evmdd.h:
- `make_const_evmdd(int const& weight)`: returns the evmdd representing the
  constant function $`f = weight`$. This is pretty simple, as the evmdd representing
  weight consists of weight as input value and the terminal node as root node.
- `make_var_evmdd(string const& var, vector<int> const& domain)`: returns the
  evmdd representing function $`f = var`$, where domain specifies what
  $`var(d)`$ should be, $`d \in \mathbb{N}`$. Usually, this is just
  $`var(d) = d`$, i.e. for domain
  value $`d`$ the function $`f(d)`$ returns $`d`$. This operation is also pretty
  easy to   understand, as it just returns an EVMDD with 0 as input value and for each
  domain value d there is an edge with $`var(d)`$ as weight and
  the terminal node as successor node.
- `apply(EVMDD const& left, EVMDD const& right, OP oper)`: let's say evmdds
  `left` and `right` represent functions $`f`$, $`g`$, respectively, and `OP` is a
  function $`\circ`$. Then `apply` returns the EVMDD representing function
  $`f \circ g`$. 

The `apply` operation is basically the backbone of every decision diagram
library, as most functions often consist of a chain of operators. Let's first
take a look at its pseudocode and then associate different parts of it with the
corresponding code in evmdd.h

```
apply(EVMDD left, EVMDD right, OP oper):
    if terminal_case(left, right, oper):
        return make_terminal_evmdd(left, right, oper)
    if (cached(left, right, oper)):
        return cache(left, right, oper)

    vector<EVMDD>{left_1, ..., left_n} = sub_evmdds(left, right)
    vector<EVMDD>{right_1, ..., right_n} = sub_evmdds(right, left)
    root_level = max(level(left.source, right.source))
    var = var_at(root_level)

    vector<EVMDD> new_children;
    for (i = 1...n):
        new_children.push_back(apply(left_i, right_i, oper))
    
    EVMDD result = create_evmdd(root_level, var, new_children)
    cache(left, right, oper) = result
    return result
```

I've included caching of evmdds in the pseudocode for the sake of completeness,
but this is not really relevant to understand how apply works, so we will just
assume that works. Then, we can subdivide the algorithm in 4 parts: 
 - handle the base case (`terminal_case`)
 - generate sub_evmdds for the children of `left` and `right`
 - recursively call `apply` for each pair of children, thus generating a new
   evmdd for each pair
 - return a new evmdd where the children correspond to the recursive call of
 `apply` before

First, let us talk about the base case: currently, the base case only applies if
both evmdds `left` and `right` are constant evmdds, i.e. both have some input
value `left.input`, `right.input` respectively, and the root node is the
terminal node. In this case, `apply` just returns a new evmdd with
`(left.input oper right.input)` as input value and the terminal node as root node.
So, for example if `left.input` is 2 and `right.input` is 3 and `oper` is +,
then `apply` returns the evmdd (5, terminal_node).
The corresponding methods are `bool terminal_case()` and `EVMDD make_terminal_evmdd()`.
This also means that `make_terminal_evmdd` is a promising candidate for a place
where division by zero can happen, since this is the only place where the
division operator `/` is applied.

As a side note, issue #23 is concerned with a more intelligent `terminal_case`
check, since we can also immediately compute the resulting evmdd for more cases
than when both evmdds represent constants.

That being said, what's left is to handle the recursive case. For this, we
call `sub_evmdds` for both evmdds `left` and `right` which returns two list of
evmdds: one evmdd for each child. The `sub_evmdd(f, g)` function basically
consists of two cases: 
 1. the level of `f` is lower than the level of `g`: In this case,
    we just copy `f` k times, where k is the number of children of `g`
 2. otherwise (level of `f` is equal or higher than of `g`): for each edge (w,c)
    of `f`, where w is the edge weight and c the child node, we generate an
    EVMDD (w+f.input,c), i.e. we 'push down' the input value to the edge weight.

Note that '2.' corresponds to the if check of `sub_evmdds` and '1.' to the else
case. This else case is basically just to align both EVMDDs in the case that
the level of their root node does not match. If we assume that both levels
always match, then sub_evmdds basically 'pushes down' the input value to the
edge weights (via +). After that, we recursively call `apply` on each pair of
cihldren, so the idea is basically that we push down the edge weights until we
have reached the terminal node. Then, the base case applies, we apply operator
`oper` to the pushed down weights of each evmdd and return it as a single evmdd.
As a result, after the recursive call we have a single evmdd for each previous
pair of children, and we have to combine these to our final result.

This is the purpose of `create_evmdd`, which has as its input a level, a
variable and a list of evmdds (`children`). The level and the variable basically
determine on which level and for which variable the root node of the resulting evmdd is.
The resulting evmdd has as its input value the minimum input value of all
children, which is computed with `M min_weight_value = std::accumulate(...)`.
Note that this looks more complicated because for arbitrary monoids we have to
compute the so called greatest lower bound over all input values, but for `int`
this is equivalent to $`min(child_1.input, ..., child_n.input)`. 
Finally, we are able
to specify the edges of the source node. For each child in children we create an
edge, with `child.input - min_weight_value` as edge weight, and with
`child.source_node` as successor node. This is necessary to have a normalized
form of our evmdds, e.g. for `EVMDD<int>` the requirement is that one of the
edge weights is 0, which will naturally be a result of the subtraction call.
The idea is basically to push the minimum weight upward along the edges.

***

Overall, the basic idea of the `apply` operation is to push down the edge
weights along the edges to the terminal node for both evmdds. On the last level,
we have for both EVMDDs summed up edge weights on each edge to the terminal
node. Then, for each pair of edge weights we call `oper` on both weights and
compute the result, i.e. we combine the pair of edges to a single edge.
Finally, we normalize the evmdd by computing the minimum over all edges, and
pushing this minimum upward.