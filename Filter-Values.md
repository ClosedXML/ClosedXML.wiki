> [!IMPORTANT]  
> This page is obsolete and no longer being actively maintained. Please refer to page [AutoFilter](https://docs.closedxml.io/en/latest/features/autofilter.html)  at [docs.closedxml.io](https://docs.closedxml.io) for the latest information.

![RegularAutoFilter1.jpg](images/Filter-Values_RegularAutoFilter1.jpg "RegularAutoFilter1.jpg")  

![RegularAutoFilter2.jpg](images/Filter-Values_RegularAutoFilter2.jpg "RegularAutoFilter2.jpg")  

![RegularAutoFilter3.jpg](images/Filter-Values_RegularAutoFilter3.jpg "RegularAutoFilter3.jpg")  

```c#
var wb = new XLWorkbook();
var ws = wb.Worksheets.Add("AutoFilter");

// Add a bunch of strings to filter
ws.Cell("A1").SetValue("Numbers")
  .CellBelow().SetValue(2)
  .CellBelow().SetValue(3)
  .CellBelow().SetValue(3)
  .CellBelow().SetValue(5)
  .CellBelow().SetValue(1)
  .CellBelow().SetValue(4);

// Add filters
ws.RangeUsed().SetAutoFilter().Column(1).AddFilter(3)
  .AddFilter(1)
  .AddFilter(5);

// Sort the filtered list
ws.AutoFilter.Sort(1);

wb.SaveAs("AutoFilter.xlsx");
```
