A component for creating select-esque dropdown menus.

For styling specifics, please see https://daisyui.com/components/dropdown/

## Props

|Name|Type|Required|Default|Description|
|----|----|-------|-------|-----------|
|`id`|string|false||The id of the dropdown element.|
|`className`|string|false||Custom classes to apply to the dropdown element.|
|`menuClassName`|string|false||Custom classes to apply to the menu element inside the dropdown.|
|`variant`| [Variant](Variants#variant) | optional | `"neutral"` | The color variant of the dropdown menu.|
|`button`|React.ReactNode|true| |The button element that triggers the dropdown.|
|`onClick`|MouseEventHandler|false||Function to be executed when the menu element inside the dropdown is clicked.|
|`position`|"left" \| "right" \| "bottom" \| "top"|false||The position of the menu element inside the dropdown.|
|`isEnd`|boolean|false|false|If true, the menu element will be aligned to the end of the button.|
|`isOpen`|boolean|false|false|If true, the dropdown will be open.|
|`hover`|boolean|false|false|If true, the dropdown will open on hover.|

## Examples

```Javascript
import { Button, Dropdown, MenuItem} from 'daisy-ui-react-components';

const SomeComponent = ()=>{
    return (
        <Dropdown
            menuClassName="shadow w-52"
            variant="base-200"
            button={<Button className="m-2">Test Dropdown</Button>}
        >
            <MenuItem isTitle>Test Title</MenuItem>
            <MenuItem isActive><a href="#">Selected item</a></MenuItem>
            <MenuItem isDisabled>Disabled item</MenuItem>
            <MenuItem isBordered>Bordered item</MenuItem>
            <MenuItem hover>hover me</MenuItem>
        </Dropdown>

    )
}
```
