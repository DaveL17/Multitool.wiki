The bundle identifier for the Matplotlib plugin is:  
`com.fogbert.indigoplugin.multitool`

### Modify Numeric Variable
  You can invoke the Indigo Action item <kbd>Modify Numeric 
  Variable</kbd> through a simple Python script:

```python
plugin=indigo.server.getPlugin("com.fogbert.indigoplugin.multitool")
plugin.executeAction("modify_numeric_variable", 0, {'list_of_variables': 1249311912, 'modifier': '* 2 + 1'})
```
  where

  <kbd>modify_numeric_variable</kbd> (action ID - str - required)  
  <kbd>0</kbd> (Indigo Device ID - int - must be zero)  
  <kbd>{'list_of_variables': 1249311912, 'modifier': '* 2 + 1'}</kbd>  Variable ID (required), Formula (required)

  The "Modify Numeric Value" action does not require any other 
  props, and (if provided) will either be ignored or Indigo will 
  throw an error.

  If you receive a `ValueError`, it is likely due to an invalid 
  device ID (must be zero). If you receive a `InvalidParameter` error or an 
  `ArgumentError` error, it is likely because you did not include 
  a valid props dictionary.