## DropDownGallery, SplitButtonGallery and InRibbonGallery
In this post I’ll show you how to use the different galleries available with the Windows Ribbon Framework.

The result of this post is a new sample named “09-Galleries” that you can find on the [Windows Ribbon for WinForms](https://github.com/harborsiem/WindowsRibbon) project page. It looks like this:

  ![Gallery1](./Images/Gallery1.png)
<br/>
<br/>
  ![Gallery2](./Images/Gallery2.png)



**Item Galleries vs. Command Galleries**
The galleries that we will soon review comes in two flavors: item galleries and command galleries. In this section will see what’s the difference between these two.

  <u>Item Galleries</u>

- Gallery items are “simple” items, just text and image, similar to items in a ComboBox.

- Items have an index and there is a concept of "Selected Item”.

- Item galleries support preview. This means you get a “preview” notification (event) when you move over an item and also a “cancel preview” notification when you cancel the selection.

- A single item in an item gallery has the following properties: Label, Image and Category ID.

> !Note:  
> A ComboBox ribbon control is also an item gallery.



  <u>Command Galleries</u>

- Gallery items are actually commands.

- The Commands are not indexed and thus doesn’t have the concept of “Selected Item”.

- Command galleries doesn’t support preview.

- A single item in a command gallery has the following properties: Command ID, Command Type and Category ID.

> !Note:  
> Both gallery types have the concept of categories, see [ComboBox post](ComboBox) for more details.



**Gallery Types**
Now we will review the 3 gallery types we have; each one can be an item gallery or command gallery.
Note that according to [MSDN](https://docs.microsoft.com/en-us/windows/win32/windowsribbon/ribbon-controls-galleries) a ComboBox is also considered to be a gallery which is always an item gallery. Since we already review the ComboBox in a previous post, I won’t mention it here.

  -  *DropDownGallery*
    Just a button that a click on it displays a list of items. The button itself has no action.
    In the first image above, the leftmost control is a *DropDownGallery*.

  -  *SplitButtonGallery*
    Two buttons, one that is used as a default action and another one that opens a list of items.
    In the second image above, the middle control is a *SplitButtonGallery*.

> !Note:
> We already saw in a [previous post](SplitButton-and-DropDownButton) that the main difference between a *DropDownButton* and a *SplitButton* is that a *SplitButton* has a default item.

  -  *InRibbonGallery*
    The items are displayed inside the ribbon; no button is needed.
    In the images above, the rightmost control is an *InRibbonGallery*.

**Command Space**
One additional feature you should know about, in the sake of completeness, is that all 3 galleries have a command space. This is a section on the bottom of the control that contains statically defined commands. 
In the first image above, the *DropDownGallery* has a button defined in its command space.

**Using Galleries**
In the next sections I’ll show you how to define galleries in ribbon markup and use the new helper classes for easily operate on them. Note that since galleries have many options. I will demonstrate only a representative subset.

**Using DropDownGallery – Ribbon Markup**

Here I’ll show you how to use the *DropDownGallery* as an item gallery with a command space.

Commands section:

```xml

<Application.Commands>
  <Command Name='cmdTabMain' Id='1000' LabelTitle='Main' />
  <Command Name='cmdGroupDropDownGallery' Id='1001' LabelTitle='Drop Down' />
  <Command Name='cmdDropDownGallery' Id='1002' LabelTitle='Size' >
    <Command.LargeImages>
      <Image>Res/Open32.bmp</Image>
    </Command.LargeImages>
    <Command.SmallImages>
      <Image>Res/Open16.bmp</Image>
    </Command.SmallImages>
  </Command>
  <Command Name='cmdCommandSpace' Id='1003' LabelTitle='Command Space' >
    <Command.LargeImages>
      <Image>Res/Save32.bmp</Image>
    </Command.LargeImages>
    <Command.SmallImages>
      <Image>Res/Save16.bmp</Image>
    </Command.SmallImages>
  </Command>
  …
</Application.Commands>
```

Views section:

```xml

<Application.Views>
  <Ribbon>
    <Ribbon.Tabs>
      <Tab CommandName='cmdTabMain'>
        <Group CommandName='cmdGroupDropDownGallery' SizeDefinition='OneButton'>
          <DropDownGallery CommandName='cmdDropDownGallery'
                           TextPosition='Hide'
                           Type='Items'>
            <DropDownGallery.MenuLayout>
              <FlowMenuLayout Columns='1' Rows='5' Gripper='None' />
            </DropDownGallery.MenuLayout>
            <DropDownGallery.MenuGroups>
              <MenuGroup>
                <Button CommandName='cmdCommandSpace' />
              </MenuGroup>
            </DropDownGallery.MenuGroups>
          </DropDownGallery>
        </Group>
        …
      </Tab>
    </Ribbon.Tabs>
  </Ribbon>
</Application.Views>
```

In the view part you define the use of a *DropDownGallery* along with its layout (how many columns and rows you want) and command space.
What makes this gallery an item gallery is setting the *Type* attribute to ‘*Items*’.
More details about *DropDownGallery* attributes can be found on [MSDN](https://docs.microsoft.com/en-us/windows/win32/windowsribbon/windowsribbon-element-dropdowngallery).

**Using DropDownGallery – Code Behind**

Create an instance of *RibbonLib.Controls.DropDownGallery* helper class and register some of its events:

```cs

private Ribbon _ribbon = new Ribbon();
private RibbonDropDownGallery _dropDownGallery;
public Form1()
{
    InitializeComponent();
    _dropDownGallery = new RibbonDropDownGallery(_ribbon, (uint)RibbonMarkupCommands.cmdDropDownGallery);
    _dropDownGallery.ExecuteEvent += new EventHandler<ExecuteEventArgs>(_dropDownGallery_ExecuteEvent);
    _dropDownGallery.PreviewEvent += new EventHandler<ExecuteEventArgs>(_dropDownGallery_OnPreview);
    _dropDownGallery.CancelPreviewEvent += new EventHandler<ExecuteEventArgs>(_dropDownGallery_OnCancelPreview);

    _dropDownGallery.ItemsSourceReady += DropDownGallery_ItemsSourceReady;
}
void _dropDownGallery_OnCancelPreview(object sender, ExecuteEventArgs e)
{
    Console.WriteLine("DropDownGallery::OnCancelPreview");
}
void _dropDownGallery_OnPreview(object sender, ExecuteEventArgs e)
{
    Console.WriteLine("DropDownGallery::OnPreview");
}
void _dropDownGallery_ExecuteEvent(object sender, ExecuteEventArgs e)
{
    Console.WriteLine("DropDownGallery::ExecuteEvent");
}
```


Add items to the *DropDownGallery*:

```cs

private void DropDownGallery_ItemsSourceReady(object sender, EventArgs e)
{
    FillDropDownGallery();
}
private void FillDropDownGallery()
{
    // set label
    _dropDownGallery.Label = "Size";
    // set _dropDownGallery items
    UICollection<GalleryItemPropertySet> itemsSource = _dropDownGallery.GalleryItemItemsSource;
    itemsSource.Clear();
    foreach (Image image in imageListLines.Images)
    {
        itemsSource.Add(new GalleryItemPropertySet() 
                        {
                            ItemImage = _ribbon.ConvertToUIImage((Bitmap)image)
                        });
    
    }
}
```

Older code:

```cs

private void DropDownGallery_ItemsSourceReady(object sender, EventArgs e)
{
    FillDropDownGallery();
}
private void FillDropDownGallery()
{
    // set label
    _dropDownGallery.Label = "Size";
    // set _dropDownGallery items
    IUICollection itemsSource = _dropDownGallery.ItemsSource;
    itemsSource.Clear();
    foreach (Image image in imageListLines.Images)
    {
        itemsSource.Add(new GalleryItemPropertySet() 
                        {
                            ItemImage = _ribbon.ConvertToUIImage((Bitmap)image)
                        });
    
    }
}
```

Note that I’m using here a standard *ImageList* control to supply the bitmaps for the *DropDownGallery*.
*GalleryItemPropertySet* is a helper class that represents a single item in an item gallery.



**Using SplitButtonGallery – Ribbon Markup**

Here I’ll show you how to use the *SplitButtonGallery* as a command gallery.

Commands section:

```xml

<Command Name='cmdGroupSplitButtonGallery' Id='1004' LabelTitle='Split Button' />
<Command Name='cmdSplitButtonGallery' Id='1005' LabelTitle='Brushes' >
  <Command.LargeImages>
    <Image>Res/Brush1.bmp</Image>
  </Command.LargeImages>
</Command>
```

Views section:

```xml
…
<Group CommandName="cmdGroupSplitButtonGallery" SizeDefinition="OneButton">
  <SplitButtonGallery CommandName="cmdSplitButtonGallery"
                      TextPosition="Hide" Type="Commands" HasLargeItems="true">
    <SplitButtonGallery.MenuLayout>
      <FlowMenuLayout Columns="4" Rows="3" Gripper="None"/>
    </SplitButtonGallery.MenuLayout>
  </SplitButtonGallery>
</Group>
…
```

In the view part you define the use of a *SplitButtonGallery* along with its layout (how many columns and rows you want), and optionally, a command space.
What makes this gallery a command gallery is setting the *Type* attribute to ‘*Commands*’.
More details about *SplitButtonGallery* attributes can be found on [MSDN](https://docs.microsoft.com/en-us/windows/win32/windowsribbon/windowsribbon-element-splitbuttongallery).

**Using SplitButtonGallery – Code Behind**

Create an instance of *RibbonLib.Controls.SplitButtonGallery* helper class.

```cs

private Ribbon _ribbon = new Ribbon();
private RibbonSplitButtonGallery _splitButtonGallery;
private RibbonButton[] _buttons;
public Form1()
{
    InitializeComponent();
    _splitButtonGallery = new RibbonSplitButtonGallery(_ribbon, (uint)RibbonMarkupCommands.cmdSplitButtonGallery);

    _splitButtonGallery.ItemsSourceReady += SplitButtonGallery_ItemsSourceReady;
    _splitButtonGallery.CategoriesReady += SplitButtonGallery_CategoriesReady;
}
```

Add items to the *SplitButtonGallery*:

```cs

    // set _splitButtonGallery categories
private void SplitButtonGallery_CategoriesReady(object sender, EventArgs e)
{
    UICollection<GalleryItemPropertySet> categories = _splitButtonGallery.GalleryCategories;
    categories.Clear();
    categories.Add(new GalleryItemPropertySet() { Label = "Category 1", CategoryID = 1 });
}

private void SplitButtonGallery_ItemsSourceReady(object sender, EventArgs e)
{
    FillSplitButtonGallery();
}
private void FillSplitButtonGallery()
{
    // set label
    _splitButtonGallery.Label = "Brushes";
    // prepare helper classes for commands
    _buttons = new RibbonButton[imageListBrushes.Images.Count];
    uint i;
    for (i = 0; i < _buttons.Length; ++i)
    {
        _buttons[i] = new RibbonButton(_ribbon, 2000 + i)
                          {
                              Label = "Label " + i.ToString(),
                              LargeImage = _ribbon.ConvertToUIImage((Bitmap) imageListBrushes.Images[(int) i])
                          };
    }

    // set _splitButtonGallery items
    UICollection<GalleryCommandPropertySet> itemsSource = _splitButtonGallery.GalleryCommandItemsSource;
    itemsSource.Clear();
    i = 0;
    foreach (Image image in imageListBrushes.Images)
    {
        itemsSource.Add(new GalleryCommandPropertySet()
                        {
                            CommandID = 2000 + i++,
                            CommandType = CommandType.Action,
                            CategoryID = 1
                        });
    }
    // add default item to items collection
    itemsSource.Add(new GalleryCommandPropertySet()
                    {
                        CommandID = (uint)RibbonMarkupCommands.cmdSplitButtonGallery,
                        CommandType = CommandType.Action,
                        CategoryID = 1
                    });
}
```

Older code:

```cs

    // set _splitButtonGallery categories
private void SplitButtonGallery_CategoriesReady(object sender, EventArgs e)
{
    IUICollection categories = _splitButtonGallery.Categories;
    categories.Clear();
    categories.Add(new GalleryItemPropertySet() { Label = "Category 1", CategoryID = 1 });
}

private void SplitButtonGallery_ItemsSourceReady(object sender, EventArgs e)
{
    FillSplitButtonGallery();
}
private void FillSplitButtonGallery()
{
    // set label
    _splitButtonGallery.Label = "Brushes";
    // prepare helper classes for commands
    _buttons = new RibbonButton[imageListBrushes.Images.Count];
    uint i;
    for (i = 0; i < _buttons.Length; ++i)
    {
        _buttons[i] = new RibbonButton(_ribbon, 2000 + i)
                          {
                              Label = "Label " + i.ToString(),
                              LargeImage = _ribbon.ConvertToUIImage((Bitmap) imageListBrushes.Images[(int) i])
                          };
    }

    // set _splitButtonGallery items
    IUICollection itemsSource = _splitButtonGallery.ItemsSource;
    itemsSource.Clear();
    i = 0;
    foreach (Image image in imageListBrushes.Images)
    {
        itemsSource.Add(new GalleryCommandPropertySet()
                        {
                            CommandID = 2000 + i++,
                            CommandType = CommandType.Action,
                            CategoryID = 1
                        });
    }
    // add default item to items collection
    itemsSource.Add(new GalleryCommandPropertySet()
                    {
                        CommandID = (uint)RibbonMarkupCommands.cmdSplitButtonGallery,
                        CommandType = CommandType.Action,
                        CategoryID = 1
                    });
}
```

*GalleryCommandPropertySet* is a helper class that represents a single item in a command gallery.

<u>Important</u>: If you don’t add the default item to the items list of a *SplitButtonGallery*, the items will appear twice! This is probably a bug.

Update (18.11.2009): The updated version of the Ribbon class provides an implementation for *IUICommandHandler*, so the user doesn’t need to implement Execute and UpdateProperty methods anymore.

**Using *InRibbonGallery* – Ribbon Markup**
Here I’ll show you how to use the *InRibbonGallery* as an item gallery.
Commands section:

```xml

<Command Name='cmdGroupInRibbonGallery' Id='1006' LabelTitle='In Ribbon' />
<Command Name='cmdInRibbonGallery' Id='1007' />
```

Views section:

```xml
…
<Group CommandName="cmdGroupInRibbonGallery" SizeDefinition="OneInRibbonGallery">
  <InRibbonGallery CommandName="cmdInRibbonGallery" Type="Items"
                   MaxRows="3" MaxColumns="7">
  </InRibbonGallery>
</Group>
…
```

In the view part you define the use of an *InRibbonGallery* along with its layout. Note that *InRibbonGallery* has more control on how to layout its items.
More details about *InRibbonGallery* attributes can be found on [MSDN](https://docs.microsoft.com/en-us/windows/win32/windowsribbon/windowsribbon-element-inribbongallery).

**Using InRibbonGallery – Code Behind**
Similar to *DropDownGallery* code. This post is long enough.
