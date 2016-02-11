# Module Storage

> Global Functions (Procedures)
* `Storage::IsSupported()` Returns #True or #False (as integer .i)

### Session storage functions
>  Session item/values will be deleted once the browser/window/tab is closed.
* `Storage::SetSessionItem(item.s, value.s)` Sets the item/value combination 
* `Storage::GetSessionValue(item.s)` Returns the value of the item as string (.s)

### Local storage function
> Local storage item/value combinations will be remembered even if the browser/window/tab is closed.
* `Storage::SetLocalItem(item.s, value.s)` 
* `Storage::GetLocalValue(item.s)` Returns the value as string (.s)

