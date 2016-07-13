##12.07.2016

### Global project objectives:
* Automatize digitalization of MODS for diagnostics
* Develop an algorithm to recognise early growth patterns

### remove various elements from a list 'a', if present in list 'b':  
`>>> a = [1, 2, 3, 4, 5, 6, 7, 8]`  
`>>> b = [2, 4, 6, 7]`  
`>>> **a = [i for i in a if i not in b]**`  
`>>> a`  
`[1, 3, 5, 8]`  
This works to remove various elements that are common to two lists. Removing various elements by index is done differently.