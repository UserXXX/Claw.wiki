The member node represents one member (=one device) of a controller group.

### Example
    [member=ad4560db-1749-405c-a571-b09790fd7fc4 name='Cyborg R.A.T.9' shortname='Cyborg R.A.T.9']

### Tag
Required. A [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) identifying this device. The identifiers are unique and the same if they refer the same device. Some devices seem to have two identifiers (could be color dependent). Known values are (ordered by device name):

| Identifier                           | Device                                  | Type     |
| ------------------------------------ | --------------------------------------- | -------- |
| ebd1eff2-e21c-4e06-b8ae-b1b96e38bbcb | Albino                                  | Mouse    |
| cdafc361-948a-4973-989a-29affdef280f | Call Of Duty: Black Ops - Stealth Mouse | Mouse    |
| 2f5bfa24-2ef9-4cb1-becb-3fbdc054962b | Contagion                               | Mouse    |
| 7748f4b5-3f39-48b0-aaa0-cd862ac8a98f | Cyborg R.A.T. 5                         | Mouse    |
| 9089e681-30ab-4a7f-901b-20e9634ce580 | Cyborg R.A.T. 5                         | Mouse    |
| ecf12411-4c28-47ce-9cc1-e3c29d0ed825 | Cyborg R.A.T.7                          | Mouse    |
| fa5bd368-039f-4360-882d-6aae5d56557e | Cyborg R.A.T.7                          | Mouse    |
| 81ccb64c-cf54-431c-886d-d101762fdc62 | Cyborg R.A.T.9                          | Mouse    |
| ad4560db-1749-405c-a571-b09790fd7fc4 | Cyborg R.A.T.9                          | Mouse    |
| da3647e1-282e-443e-9c36-bdcf4f2d2424 | Cyborg Strike 7                         | Keyboard |
| 02a0db55-b1eb-4b83-b5bd-3050fa2eca54 | Mad Catz R.A.T. 5                       | Mouse    |
| eb42c7f6-6dbf-4697-a334-ddd114ef50f5 | Mad Catz R.A.T.7                        | Mouse    |
| 0839b3fa-e3ae-40b3-ba24-2df2e2c9c9f5 | Mad Catz R.A.T.9                        | Mouse    |
| 92dd6d76-858b-4408-a8ae-89376599e0b7 | Mad Catz Strike 5                       | Keyboard |
| ed4547f0-f3ac-468c-8e4a-49c4b100c167 | Mad Catz Strike 7                       | Keyboard |
| b60f3a95-ef44-4224-9d97-3440ad83c852 | M.O.U.S.9                               | Mouse    |
| ecb41b6a-b28c-4e82-b10f-8d99a8b85a25 | R.A.T.M                                 | Mouse    |

### Attributes
#### name
Required. The full name of the device represented by this member.

#### shortname
Required. A (if possible) shortened version of the devices name.

### Child nodes
None allowed.