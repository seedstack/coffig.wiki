# Mapping rules

The following mapping rules apply:

* **Fields are mapped by name** from configuration nodes. 
* **When a setter is present for the field, it is used** instead of direct field access.
* **When a configuration node is missing for a field, the field is left untouched**. This can be used to specify default values. 
* If an `@Config` annotation is specified on the mapped class, it is used as the default path prefix. 

# Built-in mappers

The following types can be mapped directly from configuration nodes:
 
* Values (primitive or objects)
* Strings
* Arrays
* Lists 
* Sets
* Maps 
* Enums 
* Optionals 
* URIs/URLs
* Properties 
* Classes

Types that don't have a direct mapping (i.e. not in the list above) are mapped by recursively mapping their individual 
fields. 

# Generics mapping

The mapping takes into account the full type of the field, **including generics**. As such it is possible to properly
map complex types like:
 
* `List<URL>`,
* `Class<? extends SomeInterface>`,
* or even `Optional<Map<String, List<SomeEnum>>>`.
