Custom Ticket Query Filters
--------------------------

A query string can be added to define a query based filter for GetTicketList endpoint (https://www.3drepo.io/docs/#/Tickets/GetTicketList). 

The string is the value part of a param named 'query' that is provided using the query part of the endpoint.

`ie. /teamspaces/{teamspace}/projects/{project}/{type}/{model}/tickets?query="query string value"`


The query string should be wrapped around single quotes and consists of a list of query params separated by `&&`. Each query param consists of three parts: the property name, the operator and the value. The parts are separated by `::`.

## Property Name

The property name defies which property the filter is refering to. It can refer to a normal ticket property, a property that is inside a module or a special property. 

* **Normal Property:** A ticket property that is not included in any module. Query example: `query='description::eq::Safety'`

* **Module Property:** A ticket property that is included in a module. To include a module property you have to provide the module name and then the property name separated by `:`. Query example: `query='safetibase:LevelOfRisk::eq::high'`

* **Special Property:** One of the following: `ticketTitle`, `ticketCode` (template code and ticket number separated by `:`), `template` (template code). A special property should always start with `$` to distinguish it from a normal property. Query example: `query='$ticketCode::eq::ABC:1'`

## Operator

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
