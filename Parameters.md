## Path Parameter
http://example.com/customer/5

### Code
`url.py`
```Python
path('getuser/<name>/<id>', views.pathview, name='pathview')
```

`views.py`
```Python
from django.http import HttpResponse 
def pathview(request, name, id): 
    return HttpResponse("Name:{} UserID:{}".format(name, id)) 
```

### Path converters

The URL pattern treats the identifiers in angular brackets (<..>) as the path parameters. By default, it parses the received value to the string type. Other path converters available are:

* `str` - Matches any non-empty string and **excludes** the path separator, '/'. This is the default if a converter isn’t included in the expression.
* `int` - Matches zero or any positive integer and returns an int. For example:/customer/<int:id>
* `slug` - Matches any slug string consisting of ASCII letters or numbers, including the hyphen and underscore characters.
* `uuid` - Matches a formatted UUID.  For example: 075194d3-6885-417e-a8a8-6c931e272f00 and returns a UUID instance.
* `path` - Matches any non-empty string and **includes** the path separator, '/'. 

## Query Parameter
http://localhost:8000/getuser/?name=John&id=1

### Code
`url.py`
```Python
path('getuser/', views.qryview, name='qryview')
```

`views.py`
```Python
def qryview(request): 
    name = request.GET['name'] 
    id = request.GET['id'] 
    return HttpResponse("Name:{} UserID:{}".format(name, id))
```