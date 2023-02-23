# File Input
This is the main File Input wrapper component. For styling specifics, please see https://daisyui.com/components/file-input/

## Props
|Name|Type|Required|Default|Description|
|----|----|-------|-------|-----------|
|`id`|string|true||The id of the file input element.|
|`className`|string|false||Custom classes to apply to the file input element.|
| `scale`     | [Size](Size#size) | false    | 'md'| The size of the input element. |
| `variant`   | [NoBaseNoNeutralVariant](Variants#no-base-no-neutral-variant) | false | | The color variant. |

## Examples

```Javascript
import {FileInput} from 'daisy-ui-react-components';

const SomeComponent = ()=>{
    return (
        <div className="col-span-3 m-2 text-center">
            <FileInput variant="primary" />
            <FileInput variant="accent" />
            <FileInput variant="secondary" scale="lg" />
            <FileInput variant="info" isGhost/>
            <FileInput variant="info" isBordered/>
            <FileInput variant="info" isBordered isGhost/>
        </div>
    )
}
