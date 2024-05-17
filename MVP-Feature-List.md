## Series
__Series__ is a collection of clothes and accessories.

<u>Administrators</u> can:
- Create new series
- Update series' details
  - `title`
  - `series_image`
- Archive existing series

> _Series cannot be deleted if there is an item categoriezed to the series_

</br>

## Items
__Item__ Item refers to a collection of all sizes of a single product with the same color/pattern

<u>Users</u> can:
- View a list of all items (a.k.a the Inventory)
- Update the item's details:
  - `series_name`
  - `item_type`
  - `color`
  - `color_description`
  - `sku_number`
  - `availability`
  - `zone`
  - `shelf`
  - `size_type`
  - `item_image`
  - `price`
- Create new dropdown options:
  - `series_name`
  - `item_type`
  - `color_description`

<u>Administrators</u> can:
- Create new items
- Archive items


> _Items cannot be deleted once it is created_

</br>

## Batches
__Batchs__ are used to make any changes to the item counts in the inventory.

<u>Users</u> can:
- Create new batchs:
  - `Incoming batch` will create a workflow to stock new and/or existing items
  - `Outgoing batch` will create a workflow to remove items. Depending on the `occasion`, additional steps will be available for the returning items
  - `Checklist` will create a workflow to recount items, which can increase or decrease the inventory
- View a list of all batches
- Update details of open batchs:
  - `batch_type`
  - `batch_status`
  - `occasion`
  - `note`
  - Items in a batch
  - Item counts in a batch

<u>Administrators</u> can:
- Change the details of closed batchs

> _Batches cannot be archived or deleted_
