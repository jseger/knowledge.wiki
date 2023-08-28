### What is it
The ServiceModel Metadata Utility tool is used to generate service model code from metadata documents, and metadata documents from service model code.

[Documentation](https://learn.microsoft.com/en-us/dotnet/framework/wcf/servicemodel-metadata-utility-tool-svcutil-exe)

### Example
```
scvutil.exe someservice.svc /l:cs /syncOnly
```

### Notes
The svcutil will create both sync and async methods by default.  The method name will appened 'Async', but the operation contract will not give it a new name, thus causing the service to fail to start.


/syncOnly                          - Generate only synchronous method
                                  signature. Default: generate synchronous
                                  and task-based asynchronous method
                                  signatures.
