## Where is `getExtraMenuOptions` called?
From `litegraph.core` it seems this can be called in two places, on `LGraphCanvas.prototype.getCanvasMenuOptions()` and `LGraphCanvas.prototype.getNodeMenuOptions(node)`

### Canvas Menu Options Call
The following code block comes from `litegraph.core.LGraphCanvas.prototype.getCanvasMenuOptions = function()` and defines the `options` variable passed to `node.getExtraMenuOptions(node, options)`.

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