# Toggle
This is the main toggle wrapper component. It creates a checkbox with the appropriate styling for a toggle switch. For styling specifics, please see https://daisyui.com/components/toggle/

## Props
|Name|Type|Required|Default|Description|
|----|----|-------|-------|-----------|
|`className`|string|false||Custom classes to apply to the toggle element.|
|`scale`| [Size](Size#size) | Optional | "md" | The size of the checkbox.|
|`variant`| [NoBaseNoNeutralVariant](Variants#no-base-no-neutral-variant) |false| "primary" | The color variant of the checkbox.|

## Examples

```Javascript
import {FormControl, FormLabel, Toggle} from 'daisy-ui-react-components';

const SomeComponent = ()=>{
    return (
        <>
            <FormControl>
                <FormLabel title="Here's a label">
                    <Toggle id="my-checkbox" variant="secondary" />
                </FormLabel>
            </FormControl>

            <Toggle className="my-2 mx-4" id="my-checkbox" defaultChecked />
        </>
    )
}
```
