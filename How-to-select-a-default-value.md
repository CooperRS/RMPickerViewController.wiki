Selecting a default value is rather easy. After any show method has been called, the UIPickerView is available through the `picker` property and can be used to select a default row. The following code gives an example on how to implement this.

### Example

```
RMPickerViewController *pickerVC = [RMPickerViewController pickerController];
pickerVC.delegate = self;
[pickerVC show];

[pickerVC.picker selectRow:<#some index#> inComponent:<#some component#> animated:NO];
```

After `[pickerVC show]` has been called (line 3), the underlying UIPickerView can be used to manipulate the initially selected row (line 5).