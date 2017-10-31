# find `{ id }`, `{ ids }`

Basically idea is to support usecases w/o changes listener.

* always load byId, byIds, force means force deserialize?
* but anyway, always mark existing internals `{ isLoading: true }`
* `{ ids }` should reject if some of docs are not found _and_ if any of existing internals are marked deleted

```
db.find({ id, force })
db.find({ ids, force })
```

After that, proxies can come up with load id/ids based on existing models.

Proxy def can have a mixin for `byId`, `byIds` which would choose whether to load existing, loaded docs. Not sure if necessary.
