The following algorithm is a simple way to transform an use case from an use case diagram to an Entity Control Boundary diagram.

```
for each Author connected to the selected use case:
    create a Boundary with the Author's name as sufix
    connect the Author to the just created Boundary

create a Controller with the selected use case's name as sufix

for each Boundary:
    connect it to the just created Controller

if there isn't any Entity:
    create a general Entity

connect the created Controller to the Entity
```

Although, there are some limitations:
- It assumes that there is a selected use case and there are author connected to it.
- It's not adapted to support updates on the use case diagram, like create more authors, delete authors, change the use case's name or even delete it.
- It's doesn't updates as the user requests to be generated the ECB diagram for other use cases using the previous generated ECB diagram.

In this sense, it's only for the first execution for an exclusive use case from an use case diagram.
