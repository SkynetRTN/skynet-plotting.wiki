## Transient Ploting Tool
WIP

## Developer Documentation

### Unexpected Behavoir Using Event Hooks for the Handsontable
When writing methods to handle updates to the handsontable, I noticed that the `table.getData()` method for the Handsontable did not behave as expected. One example is using the `afterPaste` hook:

```
table.addHook('afterPaste', (_, __) => {console.log(table.getData())});
```
Since the `afterPaste` hook is triggered __after__ the data is added to the table, I would expect that the method call would return the pasted data. This is not the case. It returns the data __before__ the paste occured. For my case, this was useless. This was not the only event hook that has this issue.

However, calling `table.getData()` in the event hook `afterChange` does work as expected by returning the data __after__ the paste occured. For example:

```
table.addHook('afterChange', (_, __) => {console.log(table.getData())});
```
I had purposefully used specific event hooks such as `afterPaste`, `afterUndo`, `afterRedo`, etc., to separate the logic into their own methods. This would improve readability and make debugging simpler. Since I'm not able to get the new data using these specific event hooks, I decided to use the generic `afterChange` event hook.

### Updating After a Table Change
The logic to handle each update to the table (e.g., paste, undo, redo, create, remove, change) became increasingly lengthy. Just in the case of pasting data, I had spearate logic for if the paste overwrote a single row, multiple rows, a single cell, a single column, or multiple columns. Additionally, cases of when the paste created new rows, overwrote rows, or a combination of the two resulted in more code.

As a result, I decided to simply grab all of the data from the table on any change using the `afterChange` hook and then replace all of the data in the photometry object and redraw the chart. This is obviously not efficient when the user modifies a single cell. However, modifying the table is actually a rare occurence since the data is usually uploaded from an excel spreadsheet. Additionally, replacing the data and redrawing the table is actually very fast and the delay is not noticeable.

I consider the (non-noticeable) decrease in speed to worth the reduction of code. Since most developers that work on this tool are new to software development, keeping the code simple and easy-to-read at the cost of minor efficiency decreases is usually preferable. Of course, there are limitations to this.

## User Documentation
WIP