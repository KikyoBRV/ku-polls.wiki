## Iteration 1 Domain Model
![Iteration 1 Domain Model](https://github.com/KikyoBRV/ku-polls/blob/main/Picture/ku-polls%20Domain%20Class%20Diagram_Iteraiton1.png)

## Iteration 3 Domain Model
![Iteration 3 Domain Model](https://github.com/KikyoBRV/ku-polls/blob/main/Picture/ku-polls%20Domain%20Class%20Diagram_Iteration3.png)
```
def votes(choice: Choice) -> int:
        """Return the total number of votes for a choice."""
        return Vote.objects.filter(choice=self).count()
```
This new domain model have new class name "User". Each user gets only 1 vote per poll question and the application remembers which choice a user voted for. 