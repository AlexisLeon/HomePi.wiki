Devices allow you to trigger actions on physical devices connected to your board.

## The device object

| Property      | Type     | Description                                   | Required |
|---------------|----------|-----------------------------------------------|----------|
| name          | `string` | Device name                                   | required |
| description   | `string` | Device description                            | optional |
| type          | `string` | Device type [[Types|Device-Types]]            | required |
| category      | `string` | [[Accessory Category|Accessory-Categories]] | required |
| pin           | `string` | Connected pin, Analog ("A0") or Digital (10)  | required |
| plugin        | `string` | Only for [[Custom plugin|Custom-Plugins]]     | optional |
| props         | `object` | [Device props](http://johnny-five.io/api/)    | optional |

## Create a device

To use electronic components you create a `Device` object.

**Definition**

```
POST http://localhost:8080/devices
```

**Example Request**

```
curl http://localhost:8080/devices \
   -d name="Lights" \
   -d description="Livingroom lights" \
   -d type="relay" \
   -d category="LIGHTBULB" \
   -d pin="10"
```

**Example Response**

```
{
    "name": "Lights",
    "description": "Livingroom lights",
    "type": "relay",
    "category": "LIGHTBULB",
    "pin": "10",
    "props": {},
    "_id": "5955dca65104904e7e2a70c8"
}
```