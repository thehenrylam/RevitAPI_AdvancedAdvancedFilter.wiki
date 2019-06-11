# Function #
* Contains the Event Handlers for the form's interactables and prompts.
* Contains the API functions to make the ModelessForm work 
  ```C#
  IdlingEventHandler(object sender, IdlingEventArgs args) { ... }

  DocChangedEventHandler(object sender DocumentChangedEventArgs args) { ... }
  ```

# Pseudo-Code #
```C#
public void UIAppEvent_IdlingEventHandler(object sender, IdlingEventArgs args)
{
  if (this.haldIdlingHandler) return;
  
  if (this.firstStartup) {
    // Disable first startup
    this.firstStartup = false;
    // Get all elementIds and put CACHE it into dataController
    <ListElementId> AllElementIds = revitController.GetAllElementIds(FilterMode.Project);
    dataController.SetAllElements(AllElementIds);
  }
  
  if (viewChanged)
    request = Request.UpdateTreeView;
  else
    request = requestHandler.GetRequest();

  request = requestHandler.ProcessRequest(request);

  switch (request)
  {
    case UpdateTreeView:

  }
}
```




