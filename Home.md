# Welcome to the Public-Transport-System wiki!

**Poszczególne zakładki dokumentacji znajdują się po prawej stronie w sidebarze**


## API Reference
### BUS
#### Get all/specific buses

```http
  https://localhost:7166/GetBuses?id=<your_bus_id>
```

| Parameter | Type     | Required | Description                |
| :-------- | :------- |  :------- |:------------------------- |
| `your_bus_id` | `int` | **NOT Required** |  ID of the vehicle you want to search for if the field is left blank API will return all vehicles from the table |

#### Add Bus

```http
  https://localhost:7166/AddBus?Brand=<brand>Model=<mode>&Number=<number>&Year=<year>
```

| Parameter | Type     | Required | Description                |
| :-------- | :------- |  :------- |:------------------------- |
| `brand` | `string` | **Required** | Vehicle brand |
| `model` | `string` | **Required** | Vehicle model |
| `number` | `int` | **Required** | Vehicle number |
| `year` | `int` | **Required** | Vehicle production year |

#### Delete Bus

```http
  https://localhost:7166/DeleteBus?id=<your_bus_id>
```

| Parameter | Type     | Required | Description                |
| :-------- | :------- |  :------- |:------------------------- |
| `your_bus_id` | `int` | **Required** | id of the vehicle you want to remove |

#### Update Bus

```http
  https://localhost:7166/UpdateBus?ID=<your_bus_id>&Brand=<brand>&Model=<model>&Number=<number>&Year=<year>
```

| Parameter | Type     | Required | Description                |
| :-------- | :------- |  :------- |:------------------------- |
| `your_bus_id` | `id` | **Required** | id of the vehicle you want to update |
| `brand` | `string` | **NOT Required** | Vehicle brand |
| `model` | `string` | **NOT Required** | Vehicle model |
| `number` | `int` | **NOT Required** | Vehicle number |
| `year` | `int` | **NOT Required** | Vehicle production year |

### Stop

#### Get all/specific stop

```http
  https://localhost:7166/GetStop?id=<your_stop_id>
```

| Parameter | Type     | Required | Description                |
| :-------- | :------- |  :------- |:------------------------- |
| `your_stop_id` | `int` | **NOT Required** |  ID of the stop you want to search for if the field is left blank API will return all vehicles from the table |

#### Add Stop

```http
  https://localhost:7166/AddStop?StopName=<your_stopName>?City=<your_stopCity>
```

| Parameter | Type     | Required | Description                |
| :-------- | :------- |  :------- |:------------------------- |
| `your_stopName` | `string` | **Required** | Stop name |
| `your_stopCity` | `string` | **Required** | Stop city |

#### Delete Stop

```http
  https://localhost:7166/DeleteStop?id=<your_stop_id>
```

| Parameter | Type     | Required | Description                |
| :-------- | :------- |  :------- |:------------------------- |
| `your_stop_id` | `int` | **Required** | id of the stop you want to remove |

#### Update Bus

```http
  https://localhost:7166/UpdateStop?ID=<your_stop_id>&StopName=<your_stopName>&City=<your_stopCity>
```

| Parameter | Type     | Required | Description                |
| :-------- | :------- |  :------- |:------------------------- |
| `your_bus_id` | `id` | **Required** | id of the stop you want to update |
| `your_stopName` | `string` | **NOT Required** | Stop name |
| `your_stopCity` | `string` | **NOT Required** | Stop city |

### Line

#### Get all/specific Line

```http
  https://localhost:7166/GetLine?id=<your_line_id>
```

| Parameter | Type     | Required | Description                |
| :-------- | :------- |  :------- |:------------------------- |
| `your_line_id` | `int` | **NOT Required** |  ID of the line you want to search for if the field is left blank API will return all vehicles from the table |

#### Add Line

```http
  https://localhost:7166/AddLine?LineNumber=<your_LineNumber>?StopAid=<your_stopAid>?StopBid=<your_stopBid>
```

| Parameter | Type     | Required | Description                |
| :-------- | :------- |  :------- |:------------------------- |
| `your_LineNumber` | `string` | **Required** | Line number |
| `your_stopAid` | `int` | **Required** | StopA id |
| `your_stopBid` | `int` | **Required** | StopB id |

#### Delete Line

```http
  https://localhost:7166/DeleteLine?id=<your_line_id>
```

| Parameter | Type     | Required | Description                |
| :-------- | :------- |  :------- |:------------------------- |
| `your_line_id` | `int` | **Required** | id of the line you want to remove |

#### Update Line

```http
  https://localhost:7166/UpdateLine?ID=<your_line_id>?LineNumber=<your_LineNumber>?StopAid=<your_stopAid>?StopBid=<your_stopBid>
```

| Parameter | Type     | Required | Description                |
| :-------- | :------- |  :------- |:------------------------- |
| `your_line_id` | `int` | **NOT Required** | Line id |
| `your_LineNumber` | `string` | **NOT Required** | Line number |
| `your_stopAid` | `int` | **NOT Required** | StopA id |
| `your_stopBid` | `int` | **NOT Required** | StopB id |