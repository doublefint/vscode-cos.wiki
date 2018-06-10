```ForeignKey StateFKey(State) References StateTable(StateKey) [ Internal, NoCheck, OnDelete = cascade ];```

Where: 

```ForeignKey``` keyword,required

```StateFKey``` name, required

```State``` properties, required

```References``` keyword

```StateTable``` referenced class, required

```StateKey``` referenced key, optional


