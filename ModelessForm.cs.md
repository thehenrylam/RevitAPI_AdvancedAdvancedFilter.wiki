# Function #
* Contains the Event Handlers for the form's interactables and prompts.
* Contains the API functions to make the ModelessForm work 
  ```C#
  IdlingEventHandler(object sender, IdlingEventArgs args) { ... }

  DocChangedEventHandler(object sender DocumentChangedEventArgs args) { ... }
  ```

# Pseudo-Code #

### Select EventHandler ###
```C#

private void ElementSelectionTreeView_BeforeCollapse(object sender, TreeViewCancelEventArgs e)
{
	// Won't be anything (yet)	
}

private void ElementSelectionTreeView_AfterCheck(object sender, TreeViewArgs e)
{
	if (e.Action == TreeViewAction.Unknown) return;
	
	this.haltIdlingHandler = true;
	
	// Step 1: Get the check applied to the TreeNodes on dataController
	List<ElementId> newSelected = dataController.AddSelected(e.Node);
 	// Step 2: Apply the new check to the node and the tree itself
	selectionController.AddCheck( newSelected, e.Node.Check );
	// Step 3: Get and show the new total for selectionController
	selectionController.UpdateTotals();

	requestHandler.AddRequest(Request.SelectElementIds);	

	this.haltIdlingHandler = false;
}

... Somewhere else ...

class dataController
{
	public HashSet<ElementId> AddSelected(TreeNode node)
	{
		HashSet<ElementId> newlySelected = new HashSet<ElementId>();

		List<string> path = node.Path;
		string nodeName = node.Name;
		bool checked = node.Checked;

		// Function don't have to be called by elementTree, might need to use elementTree though
		HashSet<ElementId> pathElementIds = elementTree.GetNodesFromPath(path);
		HashSet<ElementId> subSetElementIds = elementTree.GetSubSet();

		selectedElementIds = IntersectOf(pathElementIds, subSetElementIds);

		foreach (ElementId id in selectedElementIds)
		{
			newlySelected.Add(id);
		}

		this.SelElementIds.UnionWith(newlySelected);

		return newlySelected;
	}
}

class selectionController
{
	public void AddCheckChanged(List<ElementId> newSelected, bool check)
	{
		Dictionary<ElementId, TreeNode> nodeDict = this.leafNodes;

		HashSet<TreeNode> treeNodes = new HashSet<TreeNode>();

		foreach (ElementId id in newSelected)
		{
			treeNodes.Add( nodeDict[id] );
		}

		CheckElementIds(treeNodes, check);
	}

	private void CheckElementIds(HashSet<TreeNode> treeNodes, bool check)
	{
		HashSet<TreeNode> nextNodes = new HashSet<TreeNode>();
		bool continueRecursion = true;

		if (nextNodes[0].Parent == null) continueRecursion = false;

		foreach (TreeNode node in treeNodes)
		{
			if ( ShouldBeChecked(node, check) )
			{
				node.Check = true;
			}
			else
			{
				node.Check = false;
			}

			if (continueRecursion) nextNodes.Add(node.Parent);
		}

		if (continueRecursion)
			CheckElementIds(nextNodes);

		return;
	}

}

... Somewhere else ...


```

### ActionShift EventHandler ###
```C#

private void ActionShiftButton_Click(object sender, EventArgs e)
{
	this.haltIdlingHandler = true;

	// Step 1: Get all needed information from actionController
	bool success = this.actionController.TryGetAllInputs(
		out List<int> coords, out bool copyAndShift);

	// Step 2: 
	if (success)
	{
		// Step 2.1a: Disable actionController's error prompt
		this.actionController.DisablePrompt();
		// Step 2.2a: Set dataController data
		dataController.SetMovElements(); // Automatic without args?
		dataController.Coords = coords;
		dataController.CopyAndShift = copyAndShift;
		// Step 2.3a: Request ShiftSelected
		requestHandler.AddRequest(Request.ShiftSelected);
	}
	else
	{
		// Step 2.1b: Enable 'not valid' error prompts
		this.actionController.PromptNotValidShifts();	
	}

	this.haltIdlingHandler = false;
}

private void ActionResetButton_Click(object sender, EventArgs e)
{
	this.actionController.Reset();
}

ActionShiftTextBox999_TextChanged(object sender, EventArgs e)
{
	ActionShiftTextBox_HandleTextChanged(ActionShiftTextBox999);
}

private void ActionTextBox_HandleTextChanged(
	System.Windows.Forms.TextBox textBox
	)
{
	// Step 1: Try to get textBox's contents parsed to an integer
	bool success = Int32.TryParse(textBox.Text, out int value);

	// Step 2: Change the textBox's color depending on its success
	if (success)
		textBox.ForeColor = System.Drawing.Color.Black;
	else
		textBox.ForeColor = Sytem.Drawing.Color.Red;

	// Step 3: Update the actionController's button state
	this.actionController.UpdateState();
}

```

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

