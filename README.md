# Final-Project---Struct-Prog-Lang

## What did I do?
I fixed a bug that I found in the struct-prog-lang project.

## On which topic of the struct-prog-lang project project, the bug fixed?
topic-09-complex-assignments

## What is the bug that need to be fixed?
On the above topic, we can assign a different type of a value to an identifier that has been already assigned to a value. This seems good. But what if the developer do that mistakently. So, that's why the programming languages not allowed for that and given a feature called type casting. With type casting we can assign a different type of a value to the left side identifier.

So, this has been fixed in this project and I expect to work on adding the type casting feature in to this project in the future.

## How that was fixed?
- It's done in the evaluate function if we are doing a assignment.
- Before to the necessary validation, we complete the right side evaluation if that need to be done to have the final right value.
- We compare the type of the existing value of the identifier againt to the new value that going to be assigned to that identifier.
- We raise an Exception if the type of both values are not equal.
- We just assign the new value if the identifier does not having a value or both the above types are same.

## What can we do to as an improve related to this in the future?
Still, our programming language does not support for type casting. Because of that we are unable to use the value of an identifier to assign to another identifier as a value if the type of the identifiers are different. But there are situations that we have to have that capability.

## Configuration or deployment scripts:
Using the terminal of Codespaces we can execute the below commands,
1. python ./runner.py
2. then do the assignments line by line. You will receive the message of Exception if we do a different value type assignment.

## Presentation materials:
You can find the screenshots of the terminal with and without the fix.

- existing error.png: Before the bug fix
- after the fix.png: After the bug fix
