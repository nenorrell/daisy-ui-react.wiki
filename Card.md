Cards are used to group and display content in a way that is easily readable.

For styling specifics, please see https://daisyui.com/components/card/

# Card
This is the main Card wrapper. Use the other card building block components below in unison with this component to build your cards in a variety of different ways & layouts. 

## Props
|Name|Type|Required|Default|Description|
|--- |--- |--- |--- |--- |
|`id`|string|Optional||The HTML id attribute of the card.|
|`className`|string|Optional||Additional classes to apply to the card.|
|`variant`| [Variant](Variants#variant) | Optional | `"neutral"` | The color variant of the card.|
|`isBordered`|boolean|Optional|false|If true, adds a border to the card element.|
|`imageFull`|boolean|Optional|false|If true, it makes the image take up the full width of the card.|
|`size`|"normal" or "compact"|Optional|"normal"|The size of the card.|
|`isSide`|boolean|Optional|false|If true, it makes the card element take up the full width of the container and adds a side class to it.|


# Card Body
The body section of the card.

## Props
|Name|Type|Required|Default|Description|
|--- |--- |--- |--- |--- |
|`id`|string|Optional| |The HTML id attribute of the card body section.|
|`className`|string|Optional| |Additional classes to apply to the card body section.|


# Card Title
The title section of the card. Typically a child of `CardBody`

## Props
|Name|Type|Required|Default|Description|
|--- |--- |--- |--- |--- |
|`id`|string|Optional| |The HTML id attribute of the card title section.|
|`className`|string|Optional| |Additional classes to apply to the card title section.|

# Card Actions
The actions section of the card. Typically a child of `CardBody`.

## Props
|Name|Type|Required|Default|Description|
|--- |--- |--- |--- |--- |
|`id`|string|Optional| |The HTML id attribute of the card actions section.|
|`className`|string|Optional| |Additional classes to apply to the card actions section.|


## Examples

```Javascript
import { Card, CardBody, CardTitle, CardActions } from 'daisy-ui-react-components';

const SomeComponent = ()=>{
    return (
        <>
            <Card>
                <CardBody>
                    <CardTitle><h2>Something about a dog</h2></CardTitle>
                    <p>If a dog chews shoes whose shoes does he choose?</p>
                </CardBody>
            </Card>

            <Card imageFull>
                <figure><img src="https://placeimg.com/400/225/arch"/></figure>
                <CardBody>
                    <CardTitle><h2>Full image card</h2></CardTitle>
                    <p>If a dog chews shoes whose shoes does he choose?</p>
                </CardBody>
            </Card>

            <Card variant="primary">
                <CardBody>
                    <CardTitle><h2>Card with actions</h2></CardTitle>
                    <p>If a dog chews shoes whose shoes does he choose?</p>
                    <CardActions className="justify-end mt-3">
                        <Button variant="secondary">Decline</Button>
                        <Button variant="secondary">Confirm</Button>
                    </CardActions>
                </CardBody>
            </Card>

            <Card variant="accent">
                <figure><img src="https://placeimg.com/400/225/arch" alt="Shoes" /></figure>
                <CardBody>
                    <CardTitle><h2>Full Card with actions</h2></CardTitle>
                    <p>If a dog chews shoes whose shoes does he choose?</p>
                    <CardActions className="justify-end mt-3">
                        <Button variant="secondary">Decline</Button>
                        <Button variant="secondary">Confirm</Button>
                    </CardActions>
                </CardBody>
            </Card>
        </>
    )
}
```