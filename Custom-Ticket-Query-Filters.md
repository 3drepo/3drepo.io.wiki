# Custom Ticket Query Filters

A query string,`query`, can be added to define a query based filter for GetTicketList endpoint (https://www.3drepo.io/docs/#/Tickets/GetTicketList). 

i.e.:
````
/teamspaces/{teamspace}/projects/{project}/{type}/{model}/tickets?query='query string value'
````

The query string should be wrapped around single quotes and consists of a list of query params separated by `&&`. Each query param consists of at least 2 parts: 

1. Property
2. The operator
3. (If required by the operator) the values

Thses parts should be delimited by `::`

## Properties

The property name specifies which property the filter is refering to. They can be any one of the following:

- **A member of the base property**: A property that can be found within the `properties` field within a ticket (e.g. `Description`, `status`)
- **A member of a module property**: A property that resides within a module. The module and its property should be delimited by a `:` (e.g. `safetibase::Location`)
- **Special field**: Additional fields that are not part of the standard ticket properties are denoted by a prefix `$`. The following fields are supported:
  1. `$ticketTitle` - The title of the ticket
  2. `$ticketCode` - The ticket code (e.g. `CSH:1`)
  3. `$template` - The template the ticket is based on, represented by its ticket code.

### Unsupported property type
The following property types cannot be filtered:
- `view`
- `image`
- `imageList`
- `position`

## Operators

A list of operators can be included in the query string. The operators are displayed below:

| Operator | Description | Supported Types | Symbol | allow multiple values | Example |
|--------|--------|--------|--------|--------|--------|
| Exists | The property has a value | all | `ex` | N/A | `assignees::ex` |
| Not Exists | The property does not have a value | all | `nex` | N/A | `assignees::nex` |
| Equals | The property value matches the provided value(s) | all | `eq` | yes | `assignees::eq::janeDoe` |
| Not equals | The property value does not match the provided value(s) | all | `neq` | yes | `assignees::neq::janeDoe` |
| Contains | The property value contains the provided value(s) | text, longText | `ss` | yes | `description::ss::safety` |
| Not Contains | The property value does not contain the provided value(s) | text, longText | `nss` | yes | `description::nss::safety` |
| Range | The property value is within the range | number, date | `rng` | yes | `cost::rng:[0,100]` |
| Not in Range | The property value is not within the range | number, date | `nrng` | yes | `cost::rng:[0,100]` |
| Greater or equal to | The property value is greater or equal to the provided number | number, date | `gte` | no |  `cost::gte:10` |
| Lesser or equal to | The property value is less than or equal to the provided number | number, date | `lte` | no | `cost::lte:10` |

## Property Value
The property value defies what is the expected value for each filter.

As shown in the table above some operators allow multiple values. Multiple values they should be delimited by a comma without any spaces before or after. In the event of a value containing a comma, it should be wrapped around by double quotes, for e.g.

`description::ss::"one, two, three",safety,rails`

Denotes that the description should contain `one, two, tree` or`safety` or `rails`

## Query examples

`/v5/teamspaces/ts1/projects/9ce5ef67-5b8a-47e7-9e09-42b67c3f6191/containers/cf69174e-3816-4f06-bc7d-cc435058224a/tickets?query='Status::eq::Open,Closed&&Custom Clash template:txtProp::ss::one'`

`/v5/teamspaces/ts1/projects/9ce5ef67-5b8a-47e7-9e09-42b67c3f6191/containers/cf69174e-3816-4f06-bc7d-cc435058224a/tickets?query='height::rng::[1,10],[20,30]`

`/v5/teamspaces/ts1/projects/9ce5ef67-5b8a-47e7-9e09-42b67c3f6191/containers/cf69174e-3816-4f06-bc7d-cc435058224a/tickets?query='$ticketTitle::ss::A,1&&txtProp::ex`
