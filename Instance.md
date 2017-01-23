The most basic class. This is used to instantiate most classes.

> Inheritance: None

> Update: Yes

> Draw: Yes

## Properties
> None

## Functions

**Function** _Instance_:class(**String** name, **Number** security = 3)(**Table** properties)
* _name_ - Name of the class.
* _security_ - Security level of the class.
* _properties_ - Properties, functions and events of the class.

> Creates a new class and inherits the preceding classes. Calling this function on a descendant class will copy all of its properties. Returns a function that needs to be executed to successfully create the class.

**Table** _Instance_:api(**Table** meta, Variant<**Table, nil**> func, Variant<**Function, nil**> const)
* _meta_ - The metatable of the API.
* _func_ - Functions of the API.
* _const_ - The constructor of the API.

> Creates a new API. _meta_ is returned but with a constructor `API:new(...)`. The _func_ table is automatically hooked to the constructor. If _const_ is nil, you cannot construct the API. _func_ is optional.

**Table** _Instance_:event()
> Creates an event handler for classes. Returns a table that can handle 'Hook' objects. Returns an event table.

>_event_:fire(**Tuple** arguments)
* _Tuple_ - Passed arguments.

>> Calls all hooks.

>_event_:connect(**Function** callback)
* _callback_ - The function to be called when `event:fire()` is called.

>> Connects a _Hook_ object.

>_event_:disconnect(**Hook** hook)
* _hook_ - The connected hook.

>> Disconnects a _Hook_ object.

>_event_:disconnectAll()
>> Disconnects all connected _Hook_ objects.

Variant<**Instance, nil**> _Instance_:new(**String** name, **Function** properties)
* _name_ - Name of the class.
* _properties_ - Direct changes before instantiating the class.

> Instantiates a class with the given name. Returns the instantiated class if it exists, otherwise nil.

Variant<**Instance, nil**> _Instance_:service(**String** name)
* _name_ - Name of the service class.

> Returns an existing service class, otherwise nil.

**String** _Instance_:name()
> Returns the class name.

**Boolean** _Instance_:is(**String** name)
* _name_ - Name of the class.

> Returns whether the class is or inherits the give class name.

**Integer** _Instance_:security()
> Returns the security level of the class.

**nil** _Instance_:destroy()
> Placeholder for the destroy function. It is encouraged to override this function when creating a new class. This function allows the class to change anything before being deleted. When wanting to get rid of an instantiated class, it is recommended to call this function.

**nil** _Instance_:update(**Number** delta)
* _delta_ - Time elapsed from the previous update.

> Placeholder for the update function. It is encouraged to override this function when creating a new class. This function allows the class to be changed dynamically.

**nil** _Instance_:draw(**Tuple** arguments)
* _arguments_ - Passed arguments.

> Placeholder for the draw function. It is encouraged to override this function when creating a new class. This function allows the class to be drawn.

**nil** _Instance_:construct()

> Placeholder for the construct function. It is encouraged to override this function when creating a new class. This allows the ability to change the instantiated class before being referenced. When referencing this callback function, the name must be 'new' instead of 'construct'.

## Events
> None

## Examples

```
-- Creates a class named Person with a security level of 3.

Instance:class("Person", 3)({
   Name = "Bob",
   Experience = 0,
   new = function(self)
      self.Experience = math.random()*100 -- Start with random experience ranging from 0 to 100.
   end,
   ExpUp = function(self,value)
      self.Experience = self.Experience+value
      if self.Experience%50 == 0 and self.Experience > 0 and value > 0 then
         self.LevelUp:fire(value) -- Fire the event, passing the incremental value.
      end
   end,
   LevelUp = Instance.event
})

-- Instantiate the class.

local guy = Instance:new("Person",function(self)
   self.Name = "Charles"
   self.Experience = 999

   self.LevelUp:connect(function(self,value)
      print("LEVEL UP!!")
   end)

   self:ExpUp(50) -- Add experience. This will still fire the event.
end)
```