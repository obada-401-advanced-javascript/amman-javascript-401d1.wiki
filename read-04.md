# Data Modeling

## Why “Model Data?”

From a coding (and cognitive) standpoint, it’s crucial that you can consistently describe “things” both physically (what properties do they have) and behaviorally (what can they do). Once defined, you can then create logic, workflows, and applications that use this information to get work done. Creating reusable models means not having to be explicit about this every time you need to modify/use data.

## Modeling behaviors

### CRUD - Basic Data Operations:
1. CREATE - Add a record to a data store
1. READ - Retrieve a record from a data store
1. UPDATE - Update a record within a data store
1. DELETE - Remove a record from a data store

### Interfaces & Services – The “Repository” design pattern
“A modeling technique providing common access points in an API (i.e. the CRUD methods) that is agnostic to the storage medium and techniques.”

This is a layer of abstraction that sits between the code and the actual data source.