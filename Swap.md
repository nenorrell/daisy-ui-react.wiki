The Swap component allows you to toggle the visibility of two elements using a checkbox or a class name.

For styling specifics please see https://daisyui.com/components/swap/

## Props
|Name|Type|Required|Default|Description|
|--- |--- |--- |--- |--- |
| `id` | string | Optional | | The HTML id attribute of the swap. |
| `className` | string | Optional | | Additional classes to apply to the swap. |
| `isActive` | boolean | Optional | false | If true, it will activate the swap and inverse the swap toggle |
| `transition` | `"flip"` &#124; `"rotate"` | Optional | | Will change the transition animation of the swap accordingly |
| `onClick` | MouseEventHandler | Optional | | A callback that fires off when the swap is clicked |

&nbsp;

> ![badge-info][badge-info]<br>
> Children for `Swap` work a little different 
> Swap _**requires exactly two**_ root children that are [ReactNodes](https://react-typescript-cheatsheet.netlify.app/docs/advanced/types_react_api/#typesreact). This component will throw an error if more than two root children are passed to it. 
> This is due to the assumptions the Swap component makes about children:
>
> **Child #1** - The first child passed into `Swap` is the `swap-off` component. This means that child 1 will be the element that is displayed when the swap _**is not**_ toggled
>
> **Child #2** - The second child passed into `Swap` is the `swap-on` component. This means that child 2 will be the element that is displayed when the swap _**is**_ toggled

&nbsp;

## Examples

```Javascript
import { Swap } from 'daisy-ui-react-components';

const SomeComponent = ()=>{
    return (
        <>
            <Swap transition="flip" className="text-5xl">
                <div>🥵</div>
                <div>🥶</div>
            </Swap>

            <Swap isActive className="text-5xl">
                <div>🥵</div>
                <div>🥶</div>
            </Swap>
        </>
    )
}
```

[badge-info]: https://raw.githubusercontent.com/nenorrell/GitHub-Markdown-badges/main/blockquotes/badge/light-theme/info.svg 'Info'
[badge-issue]: https://raw.githubusercontent.com/nenorrell/GitHub-Markdown-badges/main/blockquotes/badge/light-theme/issue.svg 'Issue'
[badge-check]: https://raw.githubusercontent.com/nenorrell/GitHub-Markdown-badges/main/blockquotes/badge/light-theme/success.svg 'Success'
[badge-warning]: https://raw.githubusercontent.com/nenorrell/GitHub-Markdown-badges/main/blockquotes/badge/light-theme/warning.svg 'Warning'
[badge-error]: https://raw.githubusercontent.com/nenorrell/GitHub-Markdown-badges/main/blockquotes/badge/light-theme/error.svg 'Error'