# Function #
* Contains the Event Handlers for the form's interactables and prompts.
* Contains the API functions to make the ModelessForm work 
  ```C#
  IdlingEventHandler(object sender, IdlingEventArgs args) { ... }

  DocChangedEventHandler(object sender DocumentChangedEventArgs args) { ... }
  ```

# Pseudo-Code #

### IdlingEventHandler ###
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
    // See... Idling Switch Request
  }

}
```

### Idling Switch Request ###
```C#

...

/// Updates the individual nodes of the treeView
case UpdateTreeView:		
	// Step 1: Update all viewable elements for the current view on dataController
	dataController.SetMode(filter);
        // Step 2: Update the treeView element outside of the API context
	Invoke ({
		selectionController.UpdateTreeViewStructure(
			dataController.AllElements,
			dataController.ElementTree);
	});
	break;	

/// Applies the selection from Revit itself onto the treeView
case UpdateTreeViewSelection: 	
	// Step 1: Get the current selected elements
	ICollection<ElementId> currentSelected = revitController.GetSelectedElementIds();
	// Step 2: Update the selected elements for dataController
	dataController.SetSelectElements( currentSelected );
	// Step 3: Apply the selection to selectionController out of the API context
	Invoke ({
		selectionController.UpdateSelection(
			dataController.SelElements);
	});
	break;

/// Applies the selection from the treeView to Revit
case SelectElementIds: 		
	// Step 1: Update dataController's select element list
	dataController.UpdateSelection();  // ???
	// Step 2: Select ElementIds
	revitController.SelectElementIds( dataController.SelElements );
	// Step 3: (OPTIONAL) Hide the remaining elementIds
	if (hide)
	{
		dataController.SetHiddenElements(); // Have an auto-function? hidden = (all - selected)
		revitController.HideElementIds(dataController.HiddenElementIds);
	}
	break;

/// Shifts the movable elements from one point to another in Revit
case ShiftSelection:  		
	// Step 1: Get movable elementIds
	List<ElementId> movableIds = dataController.MovElementIds;
	// Step 1.1: Quit if nothing to move
	if (movableIds.Count == 0) return;
	// Step 2: Get all inputs
	List<int> coords = dataController.GetCoords;
	bool copyAndShift = dataController.CopyAndShift;
	// Step 3: Copy and move elements with revitController
	revitController.CopyAndMoveElements(movableElementIds, coords, copyAndShift);
	break;

/// Checks if Revit & TreeView are the same or not and reacts accordingly
case Nothing:  			
	// Step 1: Get selected elementIds from revitController
	List<ElementId> selElementIdList = revitController.GetSelectedElementIds();
	// Step 2: Get selected elementIds from dataController
	HashSet<ElementId> selElementIdSet = dataController.SelElement();
	// Step 3: Compare the two together (In an efficient manner)
	different = CompareListAndSet(selElementIdList, selElementIdSet);
	// Step 3.1: If different, then get request UpdateTreeViewSelection
	if (different) requestHandler.AddRequest( UpdateTreeViewSelection );
	break;

/// Reports an error to the user
defaut:  			
	TaskDialog.Show( "Warning: Handler given invalid request" );
	break;

...

```

