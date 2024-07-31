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
If the on_delete parameter is set to CASCADE, deleting the reference object will also delete the referred object. 

Suppose a vehicle belongs to a customer. 

`When the Customer is deleted, all the vehicles that reference the customer will be automatically deleted.`

## PROTECT
The effect of the PROTECT option is the opposite of CASCADE. It prevents the deletion of a referenced objectif it has an object referencing it in the database. 

Suppose a vehicle belongs to a customer. 

`If a customer has vehicles, it cannot be deleted.` It’s important to know that if you `forcefully delete the customer, Django raises the ProtectedError`.

## RESTRICT
The difference between PROTECT and RESTRICT is that `when you delete the referenced object, the on_delete option raises the RestrictedError`. 

The deletion of the referenced object is allowed if it also references a different object that is being deleted in the same operation, but via a CASCADE relationship.

### Example 

Let’s use the example of an Artist model – a CASCADE relationship with an Album and Song model. The Artist model, in turn, has a RESTRICT relationship with the song model.

```Python
class Artist(models.Model): 
    name = models.CharField(max_length=10) 

class Album(models.Model): 
    artist = models.ForeignKey(Artist, on_delete=models.CASCADE) 

class Song(models.Model): 
    artist = models.ForeignKey(Artist, on_delete=models.CASCADE) 
    album = models.ForeignKey(Album, on_delete=models.RESTRICT) 
```

* artist: Ar1, Ar1
* album: Al1, Al2
* Song: S1, S2

Al1 => Ar1

Al2 => Ar2

S1 => Ar1, Al1

S2 => Ar1, Al2

`delete Ar1 => Success`

`delete Ar2 => Restrict Error`

### [Explain](https://stackoverflow.com/a/72786412)
* S1 and S2 are from same Artist and different Albums from different Artists.
* One song can be sung/written/shared by one or more Artists as well.
* One Song can be in many Albums sung/written by one or more Artists.
* One Album contains many Songs sung/written by different Artists.

⭐For `Ar2`, you have `S2` also belong (link) to `Ar1`, you can't delete `S2`, thus you can't delete `Ar2`
