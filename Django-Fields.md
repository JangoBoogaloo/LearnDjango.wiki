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