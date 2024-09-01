## KU Polls Domain model
### Iteration 1
![Iterarion 1 Domain model](https://github.com/user-attachments/assets/776a6110-82fd-4727-b80a-d4d050b534a3)

There are 2 classes, `Question` and `Choice`.
* `Question` represents a poll question. It has question_text and pub_date as attributes.
* `Choice` represents a choice for visitors to choose. It has choice_text and votes as attributes.

A `Question` can have multiple `Choice` associated but `Choice` is related to only one `Question`.