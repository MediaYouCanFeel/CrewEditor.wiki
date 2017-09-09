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

```Status : TEXT```

***

**Workflow**

```ID : INTEGER PRIMARY KEY AUTOINCREMENT```

```Name : TEXT```

```Steps : TEXT[]```