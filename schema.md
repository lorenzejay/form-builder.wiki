## Users
| Syntax      | Data Type   | Details    |
| ----------- | ----------- | ------------
| id          | uuid        | not null, PK |
| username    | string      | not null, unique           |
| email       | string      | not null           |
| password    | string      | not null           |

## Forms
| Syntax      | Data Type   | Details    |
| ----------- | ----------- | ------------
| id          | uuid        | not null, PK|
| title       | string      | not null|
| description | string      | not null |
| created_by  | uuid        | not null, FK|
| created_at  | datetime    | not null  |
| updated_at  | string      |           |
| shared_with | []          |           |
| confirmation_options| string | |
| title_alignment | string  | |
| label_placement | string  | |
| description_alignment | string  | |



* created_by references users

## Form Inputs 
| Syntax      | Data Type   | Details    |
| ----------- | ----------- | ------------
| id          | uuid        | not null, PK|
| form        | uuid        | not null, FK|
| field_type  | string      | not null|
| field_label | string        | not null, PK|
| predefined_value | string |   |
| placeholder text | string      |           |
| field size | string | not null, PK|
| required | boolean          | not null, default = false |
| min_range      |  integer       | not null, PK|

