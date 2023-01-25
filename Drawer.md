The Drawer is a grid layout that can show/hide a sidebar on the left or right side of the page.

For styling specifics please see https://daisyui.com/components/drawer/

# Drawer
This is the main wrapper component for a drawer

## Props
|Name|Type|Required|Default|Description|
|--- |--- |--- |--- |--- |
| `id` | string | Optional | | The id of the drawer. If not supplied, it will generate a unique ID. The drawer ID will be automatically set on the overlay & toggle button in Drawer's component tree. This is so the drawer open/close functionality works. |
| `className` | string | Optional | | Additional classes to apply to the drawer. |
| `isMobile` | boolean | Optional | false | If true, the drawer will open/close on mobile but will be always visible on desktop |
| `openRight` | boolean | Optional | | When true the drawer will open from the right side |

&nbsp;

# Drawer Content
This is the wrapper component for the drawer's content section

## Props
|Name|Type|Required|Default|Description|
|--- |--- |--- |--- |--- |
| `className` | string | Optional | | Additional classes to apply to the drawer content section. |

&nbsp;

# Drawer Side
This is the wrapper component for the drawer's side content section

## Props
|Name|Type|Required|Default|Description|
|--- |--- |--- |--- |--- |
| `className` | string | Optional | | Additional classes to apply to the drawer side section. |

&nbsp;

# Drawer Toggle
Optionally add in a button to toggle the Drawer. This is generally only omitted when `isMobile` is set on the Drawer component.

## Props
|Name|Type|Required|Default|Description|
|--- |--- |--- |--- |--- |
| `className` | string | Optional | | Additional classes to apply to the drawer side section. |
| `variant`   | [Baseless Variant](Variants#baseless-variant) | optional | `"neutral"` | The color variant of the toggle button.|

&nbsp;

## Examples

```Javascript
import { Drawer, DrawerContent, DrawerToggle, DrawerSide, Menu, MenuItem } from 'daisy-ui-react-components';

const SomeComponent = ()=>{
    return (
        <>
            <Drawer>
                <DrawerContent>
                    <DrawerToggle>Toggle me</DrawerToggle>
                    <p>Test things</p>
                </DrawerContent>
                <DrawerSide>
                    <Menu variant="base-200" className="shadow w-52">
                        <MenuItem>Item 1</MenuItem>
                        <MenuItem>Item 2</MenuItem>
                        <MenuItem isDisabled>Item 3</MenuItem>
                        <MenuItem>Item 4</MenuItem>
                    </Menu>
                </DrawerSide>
            </Drawer>
        </>
    )
}
```

[badge-info]: https://github.com/Mqxx/GitHub-Markdown/blob/main/blockquotes/badge/info.svg 'Info'
[badge-issue]: https://github.com/Mqxx/GitHub-Markdown/blob/main/blockquotes/badge/issue.svg 'Issue'
[badge-check]: https://github.com/Mqxx/GitHub-Markdown/blob/main/blockquotes/badge/check.svg 'Check'
[badge-warning]: https://github.com/Mqxx/GitHub-Markdown/blob/main/blockquotes/badge/warning.svg 'Warning'
[badge-error]: https://github.com/Mqxx/GitHub-Markdown/blob/main/blockquotes/badge/error.svg 'Error'