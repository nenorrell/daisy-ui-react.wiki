Avatars are used to show a thumbnail representation of an individual or business in the interface.

For styling specifics, please see: https://daisyui.com/components/avatar/

## Props

| Name | Type | Default | Required | Description |
|------|------|---------|----------|-------------|
| `isPlaceholder` | boolean | false | Optional | Determines whether the avatar should be a placeholder or not. |
| `className` | string |  | Optional | Additional class names to be added to the Avatar |
| `status` | `"online"` &#124; `"offline"` | | Optional | The status of the avatar. `"online"` or `"offline"`|
| `contentClasses` | string | | Optional | Additional classes to apply to the content warapper of the avatar. This is typically where you would add sizing & spacing for the avatar |
| `onClick` | `MouseEventHandler<HTMLButtonElement>` | | Optional | Callback function that is called when the avatar is clicked |


## Examples

```javascript
import { Avatar } from 'daisy-ui-react-components';

<Avatar
    className="m-5"
    contentClasses="w-24 rounded-full text-3xl"
    variant="base-300"
    status="offline"
>
    <span>DU</span>
</Avatar>

<Avatar variant="primary">
    <span></span>
</Avatar>

<Avatar status="online" className="custom-class" onClick={() => console.log('Avatar clicked')}>
    <img src="https://i.pravatar.cc/200" alt="avatar" />
</Avatar>