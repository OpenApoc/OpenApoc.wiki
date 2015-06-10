## Control Class
The Control class is the root of the Forms library.

### Events
* **GotFocus**  
    GotFocus occurs when the control has become the active control on the form  
    Properties Set: Forms.RaisedBy, Forms.EventFlag
* **LostFocus**  
    LostFocus occurs when the control is no longer the active control on the form  
    Properties Set: `Forms.RaisedBy`, `Forms.EventFlag`
* **MouseEnter**  
    MouseEnter occurs when the mouse moves within the confines of the control  
    Properties Set: `Forms.RaisedBy`, `Forms.EventFlag`, `Forms.MouseInfo`
* **MouseLeave**  
    MouseLeave occurs when the mouse moves over a nested control, or outside of the control's area  
    Properties Set: `Forms.RaisedBy`, `Forms.EventFlag`, `Forms.MouseInfo`
* **MouseDown**  
    MouseDown occurs when the user depresses a mouse button whilst inside the control's area  
    Properties Set: `Forms.RaisedBy`, `Forms.EventFlag`, `Forms.MouseInfo`
* **MouseUp**  
    MouseUp occurs when the user releases a mouse button whilst inside the control's area  
    Properties Set: `Forms.RaisedBy`, `Forms.EventFlag`, `Forms.MouseInfo`
* **MouseMove**  
    MouseMove occurs when the user moves the mouse inside the control's area  
    Properties Set: `Forms.RaisedBy`, `Forms.EventFlag`, `Forms.MouseInfo`
* **MouseClick**  
    MouseClick occurs when the user clicks (depresses then releases) a mouse button whilst inside the 
control's area  
    Properties Set: `Forms.RaisedBy`, `Forms.EventFlag`, `Forms.MouseInfo`
* **KeyDown**  
    KeyDown occurs when the control has focus and the user depresses a key on the keyboard  
    Properties Set: `Forms.RaisedBy`, `Forms.EventFlag`, `Forms.KeyInfo`
* **KeyPress**  
    KeyPress occurs when the control has focus and the user depresses and releases a key on the keyboard  
    Properties Set: `Forms.RaisedBy`, `Forms.EventFlag`, `Forms.KeyInfo`
* **KeyUp**  
    KeyUp occurs when the control has focus and the user releases a key on the keyboard  
    Properties Set: `Forms.RaisedBy`, `Forms.EventFlag`, `Forms.KeyInfo`

### Properties
* **BackgroundColour** : *[Colour](LibraryColour)*  
    `BackgroundColour` is the colour of the control. This is always painted first before anything else. Alpha transparancy is supported  
* **Controls** : *std::vector\<Control*\>*  
    `Controls` is a collection of all controls nested within the current control
* **Location** : *Vec2\<int\>*  
    `Location` is a X/Y position of the control relative to the parent control or the screen (if no parent is present)  
* **Name** : *UString*  
    `Name` is a string identify for the control. It isn't required, and multiple controls can have the same name. It is only used by the developer to identify which controls are firing events  
* **Size** : *Vec2\<int\>*  
    `Size` declares the X (width) and Y (height) of the control on the screen  

### Methods
* **void EventOccured([Event](FrameworkEvent)\* e)**  
* **void FindControl(UString ID)**  
* **void Focus()**  
* **Control\* GetActiveControl()**  
* **Control\* GetParent()**  
* **[Form](FormsForm)\* GetForm()**  
* **void Render()**  
* **void UnloadResources()**  
* **void Update()**  


### Defining in XML
    <openapoc>
      <form id="CONTROL_HOST">
        <style minwidth="0" minheight="0">

          <control id="NAME">
            <backcolour r="0" g="128" b="255" a="128" />
            <position x="10" y="10" />
            <size width="64" height="64 />
          </control>

        </style>
      </form>
    </openapoc>

