Use the alert component to give users feedback on their actions in context with a variety of options.

For styling specifics, please see: https://daisyui.com/components/alert/

## Props

| Name | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| `className` | string | optional |  | Custom classes to apply to the alert |
| `variant` | [Status Variant](Variants#status-variant)| optional | "neutral"  | The color variant of the alert |
| `onClick` | `MouseEventHandler` | optional | | Function to be executed when the alert is clicked.|


## Examples
```javascript
import { Alert } from 'daisy-ui-react-components';

<Alert className="custom-class" onClick={() => console.log('Alert clicked')}>
    This is a warning message
</Alert>