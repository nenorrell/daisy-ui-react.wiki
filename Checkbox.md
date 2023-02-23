# Checkbox
This is the main Checkbox wrapper component. For styling specifics, please see https://daisyui.com/components/checkbox/

## Props
|Name|Type|Required|Default|Description|
|----|----|-------|-------|-----------|
|`id`|string|false||The id of the checkbox element.|
|`className`|string|false||Custom classes to apply to the checkbox element.|
|`scale`| [Size](Size#size) | Optional | "md" | The size of the checkbox.|
|`variant`| [NoBaseNoNeutralVariant](Variants#no-base-no-neutral-variant) |false| "primary" | The color variant of the checkbox.|

## Examples

```Javascript
import { Checkbox } from 'daisy-ui-react-components';

const SomeComponent = ()=>{
    return (
        <>
            <FormControl>
                <FormLabel title="Here's a label">
                    <Checkbox id="my-checkbox" variant="secondary" />
                </FormLabel>
            </FormControl>

            <Checkbox className="my-2 mx-4" id="my-checkbox" defaultChecked>
                <span className="ml-2">Checkbox label</span>
            </Checkbox>
        </>
    )
}
```