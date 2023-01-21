Components for creating select-esque dropdown menus.

For styling specifics, please see https://daisyui.com/components/dropdown/

# Dropdown
This is the main dropdown wrapper component. It is generally used alongside the [Button Component](Button), The DropdownMenu component (see below), and the [Menu Item Component](MenuItem).

## Props
|Name|Type|Required|Default|Description|
|----|----|-------|-------|-----------|
|`id`|string|false||The id of the dropdown element.|
|`className`|string|false||Custom classes to apply to the dropdown element.|
|`position`| "left" \| "right" \| "bottom" \| "top"| false | "bottom" | The position of the menu element inside the dropdown.|
|`isEnd`|boolean|false|false|If true, the menu element will be aligned to the end of the button.|
|`isOpen`|boolean|false|false|If true, the dropdown will be open.|
|`hover`|boolean|false|false|If true, the dropdown will open on hover.|

# Dropdown Menu
This component handles wrapping the menu items supplied to.

## Props
|Name|Type|Required|Default|Description|
|----|----|-------|-------|-----------|
|`id`|string|false||The id of the dropdown menu element.|
|`className`|string|false||Custom classes to apply to the dropdown menu element.|
|`variant`| [Variant](Variants#variant) | optional | `"neutral"` | The color variant of the dropdown menu.|
|`onClick`|MouseEventHandler|false||Function to be executed when the dropdown menu element is clicked.|

## Examples

```Javascript
import { Button, Dropdown, DropdownMenu, MenuItem} from 'daisy-ui-react-components';

const SomeComponent = ()=>{
    return (
        <Dropdown hover>
            <Button className="m-2">Hover me</Button>
            <DropdownMenu className="shadow w-52" variant="base-200">
                <MenuItem isTitle>Test Title</MenuItem>
                <MenuItem isActive><a href="#">Selected item</a></MenuItem>
                <MenuItem isDisabled>Disabled item</MenuItem>
                <MenuItem isBordered>Bordered item</MenuItem>
                <MenuItem hover>hover me</MenuItem>
            </DropdownMenu>
        </Dropdown>

    )
}
```
