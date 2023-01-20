Use Daisy's custom button styles with support for multiple sizes, states, and more.

For styling specifics, see: https://daisyui.com/components/button/

## Props

| Name | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| `id` | `string` | Optional |  | The id of the button element |
| `className` | `string` | Optional |  | Additional class names to apply to the button |
| `size` | [Button Size](Size#button-size) | Optional | `"md"` | The size of the button, can be `"xs"`, `"sm"`, `"md"`, or `"lg"` |
| `variant`   | [Baseless Variant](Variants#baseless-variant) | optional | `"neutral"` | The color variant of the button.|
| `onClick` | `MouseEventHandler<HTMLButtonElement>` | Optional |  | Callback function that is called when the button is clicked |
| `isGhost` | `boolean` | Optional | `false` | If `true`, the button will have a ghost style |
| `isLink` | `boolean` | Optional | `false` | If `true`, the button will have a link style |
| `isOutline` | `boolean` | Optional | `false` | If `true`, the button will have an outline style |
| `isDisabled` | `boolean` | Optional | `false` | If `true`, the button will be disabled |
| `isGlass` | `boolean` | Optional | `false` | If `true`, the button will have a glass style |
| `isLoading` | `boolean` | Optional | `false` | If `true`, the button will have a loading spinner |
| `noAnimation` | `boolean` | Optional | `false` | If `true`, the button will not have any hover/active animations |
| `shape` | `"circle"` &#124; `"square"` | Optional |  | The shape of the button, can be `"circle"` or `"square"` |



## Examples

```javascript
import { Button } from 'daisy-ui-react-components';
import { IconArrowRight } from '@heroicons/react';

<Button size="large" variant="primary" className="custom-class">Click me</Button>

<Button isGhost={true} isLink isOutline isDisabled isGlass isLoading noAnimation shape="circle">Click me</Button>

<Button onClick={() => console.log('Button clicked')}>
  Next
  <IconArrowRight className="w-5 h-5"/>
</Button>
```