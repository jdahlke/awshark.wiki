Welcome to the awshark wiki!



### S3

1. List buckets
```
awshark s3 list --profile=bima
```

2. List objects in a specific bucket
```
awshark s3 objects static.bundesimmobilien.de fonts/ --profile=bima
```

3. Update cache control for S3 object
```
awshark s3 update_metadata static.bundesimmobilien.de fonts/ --meta=cache_control:"public, max-age=2592000, s-maxage=2592000" acl:public-read --profile=bima
```
