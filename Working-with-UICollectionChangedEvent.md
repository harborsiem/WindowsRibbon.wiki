## Working with UICollectionChangedEvent

**IUICollection Events** Objects that implements *IUICollection* interface usually expose an *OnChanged* event that is called when the collection has changed due to: Insert item, Remove item, Replace item, Reset collection. This event is exposed using the standard COM events mechanism, namely: *IConnectionPointContainer*, *IConnectionPoint* and *Advise()*. To help the user to avoid these issues altogether, I’ve created the *UICollectionChangedEvent* class, which attaches to a given *IUICollection* and exposes the *ChangedEvent* event as a normal .NET event.

#### UICollectionChangedEvent Class

**Constructors**

| Name     | Description                                                  |
| -------- | ------------------------------------------------------------ |
| UICollectionChangedEvent() | Initializes a new instance of the UICollectionChangedEvent class. |

**Methods**

| Name     | Description                                                  |
| -------- | ------------------------------------------------------------ |
| Attach(IUICollection) | Attach to an IUICollection object events. |
| Detach() | Detach from the previous IUICollection object events.                                       |

**Events**

| Name     | Description                                                  |
| -------- | ------------------------------------------------------------ |
| ChangedEvent | Occurs when the IUICollection was changed. |

<br/>

In your EventHandler for the *ChangedEvent* you get the *UICollectionChangedEventArgs* class. 
#### UICollectionChangedEventArgs Class
**Properties**

| Name                     | Description                                                  |
| ------------------------ | ------------------------------------------------------------ |
|                          |                                                              |
| Action                   | Collection change action (Type: enum CollectionChange).      |
| OldIndex                 | The old index (Type: UInt32).                                |
| OldItem                  | The old item (Type: Object).                                 |
| NewIndex (Int32)         | The new Index(Type: UInt32).                                 |
| NewItem (EventLocation)  | The new Item (Type: Object).                                 |
| ParentCommandID (UInt32) | The ID for the parent of the Command, which is specified in the markup resource file. |

<br/>
Example: see description of the ComboBox

