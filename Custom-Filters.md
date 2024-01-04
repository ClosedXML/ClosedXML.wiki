> [!IMPORTANT]  
> This page is obsolete and no longer being actively maintained. Please refer to page [AutoFilter](https://docs.closedxml.io/en/latest/features/autofilter.html)  at [docs.closedxml.io](https://docs.closedxml.io) for the latest information.

![CustomAutoFilter1.jpg](images/Custom-Filters_CustomAutoFilter1.jpg "CustomAutoFilter1.jpg")  

![CustomAutoFilter2.jpg](images/Custom-Filters_CustomAutoFilter2.jpg "CustomAutoFilter2.jpg")  

![CustomAutoFilter3.jpg](images/Custom-Filters_CustomAutoFilter3.jpg "CustomAutoFilter3.jpg")  

![CustomAutoFilter4.jpg](images/Custom-Filters_CustomAutoFilter4.jpg "CustomAutoFilter4.jpg")  

```c#
var wb = new XLWorkbook();
var ws = wb.Worksheets.Add("AutoFilter");

// Add a bunch of strings to filter
ws.Cell("A1").SetValue("Strings")
  .CellBelow().SetValue("B")
  .CellBelow().SetValue("C")
  .CellBelow().SetValue("C")
  .CellBelow().SetValue("E")
  .CellBelow().SetValue("A")
  .CellBelow().SetValue("D");

// Add filters
ws.RangeUsed().SetAutoFilter().Column(1).Between("B", "D");

// Sort the filtered list
ws.AutoFilter.Sort(1, XLSortOrder.Descending);

wb.SaveAs("AutoFilter.xlsx");
```
