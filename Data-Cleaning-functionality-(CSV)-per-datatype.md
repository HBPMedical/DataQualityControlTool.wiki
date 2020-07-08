# Data Cleaning functionality per datatype

## Numerical Type column
### Constraint Violation
|  Constraint    | Suggested replacement |
| :------------- |  -------------------: |
|  Minimum       |    -> Null            |
|  Maximum       |    -> Null            |

### Datatype Violation
|  Datatype        |   Suggested replacement |
| :--------------- |  ---------------------: |
|  date            |    -> Null              |
|  text            |    -> Null              |

## Integer Type column
### Constraint Violation
|  Constraint    | Suggested replacement |
| :------------- |  -------------------: |
|  Minimum       |    -> Null            |
|  Maximum       |    -> Null            |

### Datatype Violation
|  Datatype        |   Suggested replacement |
| :--------------- |  ------------__-------: |
|  numerical(float)|    -> integer(numerical)|            |
|  date            |    -> Null              |
|  text            |    -> Null              |