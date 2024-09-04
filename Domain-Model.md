## KU Polls Domain model
### Iteration 1
![Iterarion 1 Domain model](https://github.com/user-attachments/assets/776a6110-82fd-4727-b80a-d4d050b534a3)

There are 2 classes, `Question` and `Choice`.
* `Question` represents a poll question. It has question_text and pub_date as attributes.
* `Choice` represents a choice for visitors to choose. It has choice_text and votes as attributes.

A `Question` can have multiple `Choice` associated but `Choice` is related to only one `Question`.

### Iteration 3
![Iteration 3 Domain model](https://github.com/user-attachments/assets/82d89d2b-e7d9-4706-b561-a1d4f9b11943)

2 classes are added to ensure each user gets one vote on a question, and the chosen choice is stored.
* `User` represents an authenticated visitor.
* `Vote` represents a vote made by the user.

`Vote` is related to `Choice` in a many-to-one relationship. The relation between `Vote` and `User` is also many-to-one.

We can count the number of votes for each choice using the `votes` method in the `Vote` class.
```
def votes(choice: Choice) -> int:
    """Return the total number of votes for a choice."""
    return Vote.objects.filter(choice=choice).count()
```