# Documentation

## Add your own customizations

### Add a menu item to an existing menu section
1.  Create a method (something.m) that outputs a Simulink customization schema in the @Customizer folder of the section:
    
    ```
    function schema = something(callbackInfo)
    
    schema          = sl_action_schema();   % Initialize schema
    schema.tag      = 'Your:Unique:Tag';    % Set menu item tag
    schema.label    = 'Do something';       % Set menu item label
    schema.callback = @somethingCb;         % Set callback function
    
    end
    
    function somethingCb(callbackInfo)
    
    % Perform the functionality of the menu item here
    
    end
    ```
    
1.  Specify the method in the class definition (Customizer.m):
    
    ```
    ...
        methods (Static)
            % Customizing Methods
            schema = something(callbackInfo)
    ...
    ```
    
### Add a new menu section to an existing menu
1.  Create a new subclass of Customizer:

    ```
    classdef MyCustomizer < sl_menu.Customizer
    
    % Specify customizer methods here
    
    end
    ```

1.  Add the new class to the list of customizers in:
    *   private/customMenu.m - the Utils menu in the Simulink editor menu bar
    *   private/customContext.m - the Utils menu in the Simulink editor context menu
    *   private/customSFMenu.m - the Utils menus in the Statflow editor menu bar and context menu

        ```
        % Initialize Customizers to add
        customizers = {
            sl_menu.blocks.Customizer()
            sl_menu.signals.Customizer()
            MyCustomizer()
            }';
        ```

### Add a new menu
1.  Create a new function that returns a schema with:
    1.  a unique tag to identify the menu later
    1.  a label to show in the parent menu
    1.  a list of Customizer subclasses that produce the content of the menu
    
    ```
    function schema = myCustomMenu(callbackInfo) %#ok<INUSD>
    % Schema function: defines the custom menu
    
    schema          = sl_container_schema();    % Initialize schema
    schema.tag      = 'SimulinkUtils:MyMenu';   % Set menu tag
    schema.label    = 'Utils';                  % Set menu label
    
    % Initialize Customizers to add
    customizers = {
        MyCustomizer()
        }';
    
    % Generate childrenFcns for schema
    schema.childrenFcns = sl_menu.Customizer.getCustomizeMethods(customizers);
    
    end
    ```
    
1.  Create a new getter function that returns a cell array of function handles that, in this example, contains the new custom menu:
    
    ```
    function schemaFcns = getMyCustomSimulinkMenu(callbackInfo) %#ok<INUSD>
    % Custom menu function: returns schema functions
    
    schemaFcns = {@myCustomMenu};
    
    end
    ```
    
1.  In sl_customizations.m, call addCustomMenuFcn() to attach the new menu to an existing one by specifying its tag:
    
    ```
    % Register custom menu in the Simulink Editor's menu bar.
    cm.addCustomMenuFcn('Simulink:MenuBar', @getMyCustomSimulinkMenu);
    ```

### Disable or hide menu items
To disable or hide menu items, implement the setFilters method of the Customizer subclass to which the menu item belongs.

For each menu item to which you want to apply a filter, add a call to addCustomFilterFcn() and specify the unique tag of the menu item and a function handle:
```
cm.addCustomFilterFcn('SimulinkUtils:MyMenu', @myFilter);
```
The filter function is provided a callbackInfo object as input and must return a state that has either of the following values:
*   `'Enabled'` - the menu item is visible and enabled
*   `'Disabled'` - the menu item is visible but disabled
*   `'Hidden'` - the menu item is not shown

```
function state = checkBlocks(callbackInfo)
% Check if one or more blocks are selected.

partH = SLStudio.Utils.partitionSelectionHandles(callbackInfo);

if numel(partH.blocks) < 1
    state = 'Disabled';
else
    state = 'Enabled';
end

end
```

The filter functions are evaluated each time their parent menu is expanded.

## Features

### Simulink blocks

#### Create bus object from BusCreator block
When a BusCreator block is selected that does not specify a Simulink.Bus object as its data type, such a Simulink.Bus object is generated in the base workspace and specified as the BusCreator's data type. (Do not forget to save your bus definition for future usage!)

#### Inherit subsystem port names
When creating new subsystems, it often happens that the default in and out ports are named 'In1', 'Out1', etc. This menu item attempts to inherit the names in parent or child subsystems or signal names.

#### Match Size
This menu item is the same as the Match Size of the Simulink editor. However, this menu item has a shortcut key defined for easy access.

#### Show/hide block name
This menu item toggles the Show Block Name of the Simulink editor. However, this menu item has a shortcut key defined for easy access.

### Simulink signals

#### Convert signal to Goto-From
This menu item replaces the selected signal with a Goto block on its source and matching From blocks on each destination.

#### Propagate signal names
This menu item selects the Show propagated signals property for all signals.

### Stateflow blocks (states, junctions)

#### Auto connect
This menu item adds a transition between two selected Stateflow blocks.

### Styleguide

#### Fix persistent highlights
It often occurs that Simulink's highlight colors (red/yellow or blue/cyan) are not cleaned up correctly, and may even be saved in the model. This menu item checks if the selected blocks meet this color criterion and resets the colors to the default (black/white).

#### Reset block colors
This menu item resets all selected blocks to the default black/white colors.

### Generation

#### Generate MATLAB Function block
Generates a template MATLAB Function block based on a selection of unconnected signals, with the appropriate number of input and output ports. If the selected signals are labeled, these names are inherited.