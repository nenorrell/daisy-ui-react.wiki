The Collapse component allows you to build collapse elements. Complete with expand toggle functionality built right in!

For styling specifics please see https://daisyui.com/components/collapse/

# Collapse
The main wrapper for collapse components. Collapse expects exactly 2 children: a collapse title & a collapse body

## Props
|Name|Type|Required|Default|Description|
|--- |--- |--- |--- |--- |
| `className` | string | Optional | | Additional classes to apply to the collapse |
| `defaultExpand ` | boolean | Optional | false | If true, it will expand the collapse by default |
| `parentCollapse ` | boolean | Optional | | This is for when you're using nested collapses. Unfortunately, the expand animation does not currently work great for nested collapses. Marking this as true will mark this collapse as a parent & will disable the smooth expand for it (the parent) but will still allow for smooth expand for the children collapses |
| `onClick` | MouseEventHandler | Optional | | A callback that fires when either the body or title are clicked |

&nbsp;

> ![badge-info][badge-info]<br>
> Children for `Collapse` work a little different 
> Collapse _**requires exactly two**_ root children that are [ReactNodes](https://react-typescript-cheatsheet.netlify.app/docs/advanced/types_react_api/#typesreact). This component will throw an error if more or less than two root children are passed to it.
> This is due to the assumptions the Collapse component makes about children:
>
> **Child #1** - The first child passed into `Collapse` is the collapse title component.
>
> **Child #2** - The first child passed into `Collapse` is the collapse body component.
>
> _**YOU DO NOT HAVE TO USE THE PROVIDED `CollapseTitle` or `CollapseBody` COMPONENTS**_
> 
> **NOTE:** If you decide to not use these components, you will however need to make sure that their replacements have at least the same props (they can still have additional props, just need to meet the minimum requirements) as the provided components

&nbsp;

# Collapse Title
The wrapper for `collapse-title`. It's expected that this is used as the first child of `Collapse`

## Props
|Name|Type|Required|Default|Description|
|--- |--- |--- |--- |--- |
| `className` | string | Optional | | Additional classes to apply to the collapse |
| `isExpanded` | boolean | Optional | false | If true, it will display the expanded state of the collapse title |
| `RightIcon` | ReactNode | Optional | [ChevronDown](https://heroicons.com/) | Allows you to pass in an override for the right icon |
| `onClick` | MouseEventHandler | Optional | | A callback that fires when either the body or title are clicked |

&nbsp;

# Collapse Body
The wrapper for `collapse-body`. It's expected that this is used as the second child of `Collapse`

## Props
|Name|Type|Required|Default|Description|
|--- |--- |--- |--- |--- |
| `className` | string | Optional | | Additional classes to apply to the collapse |
| `isExpanded` | boolean | Optional | false | If true, it will display the expanded state of the collapse body |

&nbsp;


## Examples

```Javascript
import { Collapse, CollapseTitle, CollapseBody } from 'daisy-ui-react-components';
import { ArrowDownIcon, Cog6ToothIcon } from "@heroicons/react/24/solid";

const SomeComponent = ()=>{
    return (
        <>
            <Collapse className="w-1/2 m-5" defaultExpand>
                <CollapseTitle
                    className="bg-base-300 rounded-t-md"
                    RightIcon={<ArrowDownIcon className="h-5 w-5"/>}
                >
                    <div className="mr-4">
                        <Cog6ToothIcon className="h-5 w-5" />
                    </div>
                    <h2 className="w-full text-2xl">Settings</h2>
                </CollapseTitle>

                <CollapseBody className="bg-base-200">
                    <p className="p-4">My settings content</p>
                </CollapseBody>
            </Collapse>
        </>
    )
}
```

[badge-info]: https://raw.githubusercontent.com/nenorrell/GitHub-Markdown-badges/main/blockquotes/badge/light-theme/info.svg 'Info'
[badge-issue]: https://raw.githubusercontent.com/nenorrell/GitHub-Markdown-badges/main/blockquotes/badge/light-theme/issue.svg 'Issue'
[badge-check]: https://raw.githubusercontent.com/nenorrell/GitHub-Markdown-badges/main/blockquotes/badge/light-theme/success.svg 'Success'
[badge-warning]: https://raw.githubusercontent.com/nenorrell/GitHub-Markdown-badges/main/blockquotes/badge/light-theme/warning.svg 'Warning'
[badge-error]: https://raw.githubusercontent.com/nenorrell/GitHub-Markdown-badges/main/blockquotes/badge/light-theme/error.svg 'Error'