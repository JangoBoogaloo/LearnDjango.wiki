# Example
`url.py`
```Python
path('getuser/<name>/<id>', views.pathview, name='pathview'), 
```

`views.py`
```Python
from django.http import HttpResponse 
def pathview(request, name, id): 
    return HttpResponse("Name:{} UserID:{}".format(name, id)) 
```