# Relationship fields

```Python
class Customer(models.Model): 
    name = models.CharField(max_length=255) 

class Vehicle(models.Model): 
    name = models.CharField(max_length=255) 
    customer = models.ForeignKey( 
        Customer, 
        on_delete=models.CASCADE, 
        related_name='Vehicle' 
    ) 
```

## CASCADE
If the on_delete parameter is set to CASCADE, deleting the reference object will also delete the referred object. Suppose a vehicle belongs to a customer. `When the Customer is deleted, all the vehicles that reference the customer will be automatically deleted.`

## PROTECT
The effect of the PROTECT option is the opposite of CASCADE. It prevents the deletion of a referenced objectif it has an object referencing it in the database. Suppose a vehicle belongs to a customer. 

`If a customer has vehicles, it cannot be deleted.` It’s important to know that if you `forcefully delete the customer, Django raises the ProtectedError`.