The Display Package is a data display and query tool. It helps you define a display definition, and is then able to serve it too with a state token (typically received via AJAX). It supports filters, paging and sorting.

The process is as follows:
1. Create a query. It might be an `Eloquent Builder` object or a `Query Builder` object in `Laravel`.
2. Define the display model with `DisplayDefinition`.
3. Serve the definition for front-end handling.
4. Receive `DisplayState` with filters, paging and sorting. You can use `DisplayState::hydrate`
5. Handle the Query and serve the results through the `QueryHandler`.