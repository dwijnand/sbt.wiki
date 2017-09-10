For older discussion see [XArchived: Client server discovery lifecycle](./XArchived:-Client-server-discovery-lifecycle)

### ref.json

This file will be placed under `$cwd/project/target/`.

```
{
   "portfile": "file:///Users/xxx/.sbt/server/$hash_of_cwd/active.json",
   "url": "tcp://127.0.0.0:xxxx"
}
```

### active.json

```
{
   "url": "tcp://127.0.0.0:xxxx"
}
```

