There is an additional constraint we have to handle because of the parallel nature of our algorithm.

## In Scikit-Learn, with random splits

### In Depth First fashion

The splitter keeps an ordered list of features, with the first ones being constant. This works because the descendants of a node are all evaluated right after it.

### In Best First fashion

The splitter simply forgets about n_constant_features. 

## For us

We will forget about constant features, like in best first fashion. Otherwise we would need to store an array of constant features for every exposed node of the tree under construction.