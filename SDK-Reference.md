### SDK Classes
[<b>Payment →</b>](#Payment)<br>
[<b>Refund →</b>](#Refund)<br>
[<b>Settlement →</b>](#Settlement)<br>
[<b>VoidPayment →</b>](#VoidPayment)<br>
[<b>ResultObject us →</b>](#ResultObject)<br>
<a name="headers"/>

## Payment

class Payment
extends [ResultObject](#ResultObject)<br>

Payment object contains all relevant information about a single payment. API method for Payment\Create will generate a Payment obj.

#### Properties
| Name          | Modifier & Type | Description   |
| ------------- | --------------- | ------------- |
| id  | private string | Unique ID of payment |
| amount | private float | Amount charged |
| currency | private string | Three letter ISO currency code |
| created | private string | Payment creation time as defined in RFC 3339 Section 5.6. UTC timezone. |
| type | private string | Can be either "authorization" or "purchase" |
| live | private boolean | True if payment made in live mode. False if test mode. |
| type | private string | Can be either "authorization" or "purchase" |
| type | private string | Can be either "authorization" or "purchase" |
| type | private string | Can be either "authorization" or "purchase" |

#### Methods
| Name          | Return Type   | Description   |
| ------------- | ------------- | ------------- |
| getId() | public string | Returns payment ID |
| setId(string $id) | public void | Sets ID of payment |
