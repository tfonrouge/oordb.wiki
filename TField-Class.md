TField Class

The base class for all OORDB field classes

***
Method's

[[keyIndex|TField:keyIndex]]

***
**keyIndex** : returns the [[TIndex|TIndex Class]] associated to the field object, it's automatically assigned on TIndex definition.
>In the following sample, the field 'CustomerId' has the index 'Customer' assigned as his **keyIndex**

```xbase

// declaring the index
DEFINE INDEX "Customer" KEYFIELD "CustomerId"

...

// obtaining the index value and using it to seek a customer id
index := ::Field_CustomerId:keyIndex
IF index:seek("001")

...

// using the index value directly from a field message to seek a customer id
IF ::Field_CustomerId:keyIndex:seek("001")
```
***