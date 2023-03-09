Use the RadialProgress component to display a progress indicator that shows the completion percentage of a task.

For styling specifics, see: https://daisyui.com/components/radial-progress/

## Props

| Name | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| `value` | `number` | Yes |  | The value of the progress. |
| `thickness` | `string` | No | `4px` | The thickness of the progress bar. Can be any valid CSS length value (e.g. `"2px"`, `"0.5rem"`, `"1em"`). |
| `size` | `string` | No | `100px` | The size of the progress element. Can be any valid CSS length value (e.g. `"50px"`, `"2rem"`, `"10%"`). |
|`variant`| [Variant](Variants#variant) |false| | The color variant of the radial progress.|
| `fill` | `boolean` | No | `false` | If `true`, the progress bar will be filled. If `false`, only the border will be displayed. |
| `id` | `string` | No |  | The id of the progress element. |
| `className` | `string` | No |  | Additional class names to apply to the progress element. |
| `children` | `ReactNode` | No | `value + '%'` | The content of the progress element. If not provided, it will default to the progress value followed by a percent sign. |


## Examples

```javascript
import { RadialProgress } from 'daisy-ui-react-components';

const SomeComponent = ()=>{
    return (
        <>
            <RadialProgress value={50} variant="warning" />
            <RadialProgress value={75} thickness="6px" size="150px" fill={false} />
        </>
    )
}
```