For older discussion see [XArchived: Client server discovery lifecycle](./XArchived:-Client-server-discovery-lifecycle)

### active.json

This file will be placed under `$cwd/project/target/`.

```
{
   "tokenfile": "file:///Users/xxx/.sbt/server/$hash_of_cwd/token.json",
   "url": "tcp://127.0.0.0:xxxx"
}
```

### token.json

```
{
   "url": "tcp://127.0.0.0:xxxx",
   "token": "****"
}
```

