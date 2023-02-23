# Toggle
This is the main toggle wrapper component. It creates a checkbox with the appropriate styling for a toggle switch. For styling specifics, please see https://daisyui.com/components/toggle/

## Props
|Name|Type|Required|Default|Description|
|----|----|-------|-------|-----------|
|`className`|string|false||Custom classes to apply to the toggle element.|
|`scale`|[Size](Sizes#size)|false|"md"|The size of the toggle element.|
|`variant`|[NoBaseOrNeutralVariant](Colors#nobaseorneutralvariant)|false||The color variant of the toggle element.|

## Examples

```Javascript
import { Toggle } from 'daisy-ui-react-components';

const SomeComponent = ()=>{
    return (
        <Toggle className="m-2" />
    )
}

```
