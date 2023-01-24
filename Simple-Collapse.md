A simpler version of the Collapse component that provides an easy way to create collapsible content with a header.

The SimpleCollapse component is built on top of the `Collapse` component, only abstracts away some of the `Collapse` component complexity. It also provides things like `Variant` support, which the `Collapse` component does not have.

## Props

| Name | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| `className` | `string` | Optional |  | Additional class names to apply to the collapse |
| `headerContent` | `string` &#124; `ReactNode` | Required|  | The content for the collapse header. |
| `LeftIcon` | [ReactNode](https://react-typescript-cheatsheet.netlify.app/docs/advanced/types_react_api/#typesreact) | Optional |  | You can pass in either a functional component or JSX element that renders an icon to the left of the text  |
| `variant` | [Variant](Variants#variant) | Optional | `"neutral"` | The color variant of the collapse.|
| `rounded` | `boolean` | Optional | false | Determines whether the collapse should have rounded corners or not. |
| `defaultExpand` | `boolean` | Optional | false | Determines whether the collapse should be expanded by default. |


## Examples

```javascript
import { SimpleCollapse } from 'daisy-ui-react-components';
import { CogIcon } from "@heroicons/react/24/solid";

function Example() {
    return (
        <div>
            <SimpleCollapse headerContent="Click me to expand" leftIcon={CogIcon}>
                <p>This is the collapsible content</p>
            </SimpleCollapse>

            <SimpleCollapse headerContent="I am expanded by default" leftIcon={CogIcon} defaultExpand>
                <p>This content will be visible on page load</p>
            </SimpleCollapse>

            <SimpleCollapse headerContent="I am rounded" rounded>
                <p>This content has rounded corners</p>
            </SimpleCollapse>
        </div>
    );
}

```