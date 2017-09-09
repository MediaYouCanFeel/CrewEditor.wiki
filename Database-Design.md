**Projects**

```ID : INTEGER PRIMARY KEY AUTOINCREMENT```

```Title : TEXT```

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

**Workflow**

```ID : INTEGER PRIMARY KEY AUTOINCREMENT```

```Name : TEXT```

```Steps : TEXT```