**Projects**

```ID : INTEGER PRIMARY KEY AUTOINCREMENT```

```Title : TEXT```

```Release_Date : TEXT``` _Formatted as MM/dd/YYYY_

***

**Scenes**

```ID : INTEGER PRIMARY KEY AUTOINCREMENT```

```Project_Id : TEXT```

```Number : TEXT```

```Location : TEXT```

```Time : TEXT```

```Status : TEXT``` _Formatted as an array of boolean values mapping to each step of the corresponding workflow_

```Workflow_Id : TEXT```

***

**Workflows**

```ID : INTEGER PRIMARY KEY AUTOINCREMENT```

```Name : TEXT```

```Steps : TEXT```_Formatted as an array of Workflow Steps IDs_

***

**Workflow Steps**

```ID : INTEGER PRIMARY KEY AUTOINCREMENT```

```Name : TEXT```

```Abbreviation : TEXT```_Short 2-3 characters to represent each step_