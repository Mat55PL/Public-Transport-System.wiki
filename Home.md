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



