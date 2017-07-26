The algorithm is contained within several files across the application. But from a top-down perspective you can find them in the following order:
- `server/interface/routes.py` - request handling & controls the algorithm, modifier fiddling can be done here
- `server/logic/routing/routing.py` - has useful calls to `graph.py`
- `server/logic/graph/graph.py` - `CFFI` layer above the Rust shared object file
- `lib/interface/src/lib.rs` - interface for the rust code, has some lower level algorithm tweaking capabilities
- `lib/graph/src/graph/graph.rs` - actual implementation of the algorithm
- `lib/graph/src/graph/dijkstra.rs` - actual implementation of the algorithm
- `lib/graph/src/graph/graphtrait.rs` - actual implementation of the algorithm
- and a couple of others which are less likely to be useful to you

