# TextInput

This is the main TextInput wrapper component. For styling specifics, please see https://daisyui.com/components/text-input/

## Props
| Name        | Type                                          | Required | Default | Description                                                  |
| ----------- | --------------------------------------------- | -------- | ------- | ------------------------------------------------------------ |
| `id`        | string                                        | false    |         | The id of the input element.                                 |
| `name`      | string                                        | false    |         | The name of the input element.                               |
| `type`      | string                                        | false    | 'text'  | The type of the input element.                                |
| `value`     | string                                        | false    |         | The value of the input element.                               |
| `placeholder` | string                                      | false    |         | The placeholder text of the input element.                    |
| `className` | string                                        | false    |         | Custom classes to apply to the input element.                 |
| `disabled`  | boolean                                       | false    | false   | If `true`, the input element will be disabled.                |
| `readOnly`  | boolean                                       | false    | false   | If `true`, the input element will be read-only.               |
| `onChange`  | (event: React.ChangeEvent<HTMLInputElement>) => void | false    |         | Function to be executed when the value of the input element changes. |
| `scale`     | [Size](Size#size)                             | false    | 'md'    | The size of the input element.                                |
| `variant`   | [NoBaseNoNeutralVariant](Variants#no-base-no-neutral-variant)   | false    | 'primary' | The color variant of the input element.                       |

## Examples

```javascript
import { TextInput } from 'daisy-ui-react-components';

const SomeComponent = () => {
  return (
    <>
      <TextInput placeholder="Search..." />
      <TextInput variant="secondary" placeholder="Search..." />
      <TextInput scale="sm" variant="warning" placeholder="Search..." />
    </>
  );
};
