### Remove corrupted index:

#### Store the password in a variable first so it stays out of your shell history:
```
read -p 'Graylog user: ' GU; read -sp 'Password: ' GP; echo G='http://localhost:9000/api/datanodes/any/opensearch'
```

#### Find the unassigned shard
```
curl -s -u "$GU:$GP" -H 'X-Requested-By: cli' "$G/_cat/shards?v&h=index,shard,prirep,state,unassigned.reason" | grep -E 'index|UNASSIGNED'
```

#### See why it's unassigned
```
curl -s -u "$GU:$GP" -H 'X-Requested-By: cli' "$G/_cluster/allocation/explain?pretty" | grep -E '"reason"|"explanation"|"details"|failed_allocation_attempts|disk'
```

#### (Optional) Retry the allocation, if the index is not corrupted:
```
curl -s -X POST -u "$GU:$GP" -H 'X-Requested-By: cli' "$G/_cluster/reroute?retry_failed=true" -o /dev/null -w '%{http_code}\n'
```

#### Check whether it's the active write index:
```
curl -s -u "$GU:$GP" -H 'X-Requested-By: cli' "$G/_cat/aliases/graylog_deflector?v"
```

#### Delete the broken index
```
curl -s -X DELETE -u "$GU:$GP" -H 'X-Requested-By: cli' 'http://localhost:9000/api/system/indexer/indices/graylog_334' -w '%{http_code}\n'
```
