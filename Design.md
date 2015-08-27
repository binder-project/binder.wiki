# Design 

## API specification

## Building a binder image

This is used at the API endpoint (e.g. api.mybinder.org) to work with binder image resources.

### Creating a new binder

```
POST /binders/CodeNeuro/notebooks/ HTTP 1.1
Content-Type: application/json

{
  "name": "codeneuro-notebooks",
  "repo": "https://github.com/CodeNeuro/notebooks",
  "requirements": "repo/requirements.txt",
  "notebooks": "repo/notebooks",
  "services": [
    {
      "name": "spark",
      "version": "1.4.1",
      "params": {
        "heap_mem": "4g",
        "stack_mem": "512m"
      }
    }
  ]
}
```

### Detail on a binder

```
GET /binders/CodeNeuro/notebooks/ HTTP 1.1
```

would then return

```
{
  "name": "codeneuro-notebooks",
  "repo": "https://github.com/CodeNeuro/notebooks",
  "requirements": "repo/requirements.txt",
  "notebooks": "repo/notebooks",
  "services": [
    {
      "name": "spark",
      "version": "1.4.1",
      "params": {
        "heap_mem": "4g",
        "stack_mem": "512m"
      }
    }
  ]
}
```

That could include the build and queue status as well.

Beyond that, I think a `HEAD` request makes sense here for checking to see if a binder exists.