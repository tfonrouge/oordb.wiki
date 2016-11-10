TField Class

The base class for all OORDB field classes

***
Method's

[[keyIndex|keyIndex]]

***
**keyIndex** : returns the [[TIndex|TIndex Class]] associated to the field object, it's automatically assigned on TIndex definition.
>In the following sample, the field 'CustomerId' has the index 'Customer' assigned as his **keyIndex**

`DEFINE INDEX "Customer" KEYFIELD "CustomerId"`
>Sample usage:

`index := ::Field_CustomerId:keyIndex`

`IF index:seek("001")`

`::Field_CustomerId:keyIndex:seek("001")`

***

***