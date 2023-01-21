Badge component is a simple component used to provide a visual representation of a status or label. For specific styling details, please see https://daisyui.com/components/badge/

## Props

| Name | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| `size` | [Size](Size#size) | Optional | `"md"` | The size of the badge |
| `variant`   | [Baseless Variant](Variants#baseless-variant) | optional | `"neutral"` | The color variant of the badge.|
| `className` | `string` | Optional |  | Additional class names to apply to the badge|
| `onClick` | `MouseEventHandler<HTMLButtonElement>` | Optional |  | Callback function that is called when the badge is clicked |
| `isGhost` | `boolean` | Optional | `false` | If `true`, the badge will have a ghost style |
| `isOutline` | `boolean` | Optional | `false` | If `true`, the badge will have an outline style |


## Example

```Javascript
import { Badge } from 'daisy-ui-react-components';

const SomeComponent = ()=>{
    return (
        <>
            <Badge>Default</Badge>
            <Badge variant="danger">Danger</Badge>
            <Badge variant="warning" size="sm" className="mx-2">Warning</Badge>
            <Badge onClick={() => console.log("Badge Clicked!")}>Click me</Badge>
            <Badge variant="warning" isOutline>Outline Warning Badge</Badge>
        </>
    )
}
```