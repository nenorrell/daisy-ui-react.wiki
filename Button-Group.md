Button group shows buttons next to each other. Typically used with [Button](Button)

For styling specifics, please see: https://daisyui.com/components/button-group/

## Props

| Name | Type | Default | Required | Description |
|------|------|---------|----------|-------------|
| `id` | string |  | Optional | The HTML id attribute for the Button Group |
| `className` | string |  | Optional | Additional class names to be added to the button group |
| `isVertical` | boolean | false | Optional | Displays the button group vertically rather than horizontally |

## example

```Javascript
import { ButtonGroup, Button} from 'daisy-ui-react-components';

const SomeComponent = ()=>{
    return (
        <ButtonGroup>
            <Button>Button 1</Button>
            <Button isActive>Button 2</Button>
            <Button>Button 3</Button>
        </ButtonGroup>
    )
}
```
