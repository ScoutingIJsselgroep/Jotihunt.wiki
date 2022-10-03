## Docker is timing out when deploying
```log
ERROR: for jotihunt-prod_jotihunt_1  UnixHTTPConnectionPool(host='localhost', port=None): Read timed out. (read timeout=60)
ERROR: for jotihunt  UnixHTTPConnectionPool(host='localhost', port=None): Read timed out. (read timeout=60)
ERROR: An HTTP request took too long to complete. Retry with --verbose to obtain debug information.
```

**Solution**: restart Docker, using `systemctl restart docker`. 