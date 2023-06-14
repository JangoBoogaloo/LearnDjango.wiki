```python
class Project(models.Model):
    course = models.ForeignKeyField(Instructor, on_delete=models.CASCADE, null = True)
```

## CASCADE

also delete all referencing projects

## PROTECT

prevent course delete if it contains projects

## SET_NULL

project remains, but with null foreign key for course

## SET_DEFAULT

projects refer to a default project

## SET()
assign reference projects to a specific course passed in SET()