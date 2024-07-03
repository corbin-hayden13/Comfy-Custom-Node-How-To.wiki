## Where is `getExtraMenuOptions` called?
From `litegraph.core` it seems this can be called in two places, on `LGraphCanvas.prototype.getCanvasMenuOptions()` and `LGraphCanvas.prototype.getNodeMenuOptions(node)`

### Canvas Menu Options Call
The following code block comes from `litegraph.core.LGraphCanvas.prototype.getCanvasMenuOptions = function()` and defines the `options` variable passed to `node.getExtraMenuOptions(node, options)`.  The context for `this` is the node.

```javascript
if (this.getMenuOptions) {
    options = this.getMenuOptions();
} else {
    options = [
        {
            content: "Add Node",
            has_submenu: true,
            callback: LGraphCanvas.onMenuAdd
        },
        {
            content: "Add Group", callback: LGraphCanvas.onGroupAdd
        },
	//{ content: "Arrange", callback: that.graph.arrange },
        //{content:"Collapse All", callback: LGraphCanvas.onMenuCollapseAll }
    ];
    ...
}
```

### Node Menu Options Call
The following code block comes from `litegraph.core.LGraphCanvas.prototype.getNodeMenuOptions = function(node)` and defines the `options` variable passed to `node.getExtraMenuOptions(node, options)`.  I do not know what the context for `this` is.

```javascript
if (node.getMenuOptions) {
  options = node.getMenuOptions(this);
} else {
  options = [
      {
          content: "Inputs",
          has_submenu: true,
          disabled: true,
          callback: LGraphCanvas.showMenuNodeOptionalInputs
      },
      {
          content: "Outputs",
          has_submenu: true,
          disabled: true,
          callback: LGraphCanvas.showMenuNodeOptionalOutputs
      },
      null,
      {
          content: "Properties",
          has_submenu: true,
          callback: LGraphCanvas.onShowMenuNodeProperties
      },
      {
          content: "Properties Panel",
          callback: function(item, options, e, menu, node) { LGraphCanvas.active_canvas.showShowNodePanel(node) }
      },
      null,
      {
          content: "Title",
          callback: LGraphCanvas.onShowPropertyEditor
      },
      {
          content: "Mode",
          has_submenu: true,
          callback: LGraphCanvas.onMenuNodeMode
      }];
  if(node.resizable !== false){
      options.push({
          content: "Resize", callback: LGraphCanvas.onMenuResizeNode
      });
  }
  options.push(
      {
          content: "Collapse",
          callback: LGraphCanvas.onMenuNodeCollapse
      },
      { content: "Pin", callback: LGraphCanvas.onMenuNodePin },
      {
          content: "Colors",
          has_submenu: true,
          callback: LGraphCanvas.onMenuNodeColors
      },
      {
          content: "Shapes",
          has_submenu: true,
          callback: LGraphCanvas.onMenuNodeShapes
      },
      null
  );
}
```