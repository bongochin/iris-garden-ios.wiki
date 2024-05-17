## Series
__Series__ is a collection of clothes and accessories.

<u>Administrators</u> can:
- Create a new series
- Update series' details
  - `Series name`
  - `Series image`
- Archive existing series

> _Series cannot be deleted if there is an item categorized to the series_

</br>

## Items
__Item__ refers to a collection of all sizes of a single product with the same color/pattern

<u>Users</u> can:
- View a list of all items (a.k.a the Inventory)
- Update the item's details:
  - `Series name`
  - `Item type`
  - `Color`
  - `Zone`
  - `Shelf`
  - `Size scale`
  - `Item image`
- Create new dropdown options:
  - `Series name`
  - `Item type`
  - `Color`
- Recount items in the inventory (checklist)

<u>Administrators</u> can:
- Create new items
- Archive items


> _Items without any batch/history can be removed._

</br>

## Batches
__Batch__ is used to make any changes to the item counts in the inventory.

<u>Users</u> can:
- Create new batches:
  - `Incoming batch` will create a workflow to stock new and/or existing items
  - `Outgoing batch` will create a workflow to remove items. Additional steps will be available for the returning items
  - `Checklist` will create a workflow to recount items, which can increase or decrease the inventory
- View a list of all batches
- Update details of open batches:
  - `Batch type`: Incoming, or outgoing
  - `Note`
  - `Batch items`
  - _\*** Only the batches with "Created" status:_
    - Items in a batch
    - Item counts in a batch

<u>Administrators</u> can:
- Change the details of closed batches

> _Batches cannot be archived or deleted_
