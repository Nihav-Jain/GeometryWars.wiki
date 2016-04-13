An Action is a loose equivalent of a "Game Component", can be used to execute specialized functions on Entities. When implementing a specialized Action take care of the following - 
- Since Action is an RTTI, make sure you add the RTTI declarations and definitions

.h file
```cpp
RTTI_DECLARATIONS(SpecializedClassName, ParentName);
```

.cpp file
```cpp
RTTI_DEFINITIONS(SpecializedClassName);
```

- Declare the concrete factory for your specialized Action

.h file
```cpp
CONCRETE_ACTION_FACTORY(SpecializedClassName);
```

- Define prescribed attributes for this Action in its constructor
```cpp
 AddInternalAttribute("switchValue", "");
 AddNestedScope("actions");
 AddExternalAttribute("name", 1, &mName);
```

- Override the `PostParsingProcess()` function if you have something to compute after the end tag of the action is encountered in the XML i.e. the Action parse helper invokes this function from its `EndElementHandler()`. e.g. In ActionSwitchCase the PostParsingProcess() method is used to check the data type of the switch value, go through all the cases and populate a hashmap for quick comparison during Update().
```cpp
virtual void PostParsingProcess() override;
```

### Custom Parse Helper for Actions

- Create a new C++ class and inherit from `XmlParseHelperAction`
- In the constructor, define:
  - special XML element name you want for this Action
  - class name of this Action (to be used to create the object from Factory)
  - specify any attributes which are _required_ to be present in the XML declaration for this element. e.g. For the grammar -
```xml
<event name="mouseDownEvent" subtype="mousedown">
```
The corresponding code in the derived Parse Helper's constructor would be -
```cpp
 mElementName = "event";
 mDerivedActionClassName = "ActionEvent";

 mRequiredAttributes.Clear();
 mRequiredAttributes.PushBack("name");
 mRequiredAttributes.PushBack("subtype");
```
- Override `virtual void ParseActionAttributes(Action& currentAction, const Hashmap<std::string, std::string>& attributes);` to populate your Action's prescribed / auxiliary attributes with any custom XML attributes. e.g. The code for `XmlParseHelperActionEvent` look like this: 
```cpp
void XmlParseHelperActionEvent::ParseActionAttributes(Action& currentAction, const Hashmap<std::string, std::string>& attributes)
{
	currentAction["subtype"] = attributes["subtype"];
	if (attributes.ContainsKey("delay"))
	{
		currentAction["delay"] = attributes["delay"];
	}
} 
```
_For full code sample checkout XmlParseHelperActionEntity and XmlParseHelperActionSwitch_

