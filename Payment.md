## Payment

class Payment
extends [ResultObject](ResultObject)<br>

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
| settle | private boolean optional |  |
| status | private string | Can be either "pending" , "approved" or "declined" |
| error | private string | Returned only if status is declined. Provide human readable information on cause of fail. |
| orderId | private string | Must be between 2 and 50 character. Provided by merchant. |
| description | private string | Maximum 255 characters |
| country | private string | Country of customer. ISO 3166-2 alpha-2 country code. |
| paymentMethod | private string | Can be either "card" or "recurring" |
| paymentInstrument | private [PaymentInstrumentInterface](PaymentInstrumentInterface) | Instrument describing payment method |
| authorizeData | private string | Used to provide authenticate on older versions. This parameter is deprecated. |
| authorizationInformation | private [AuthorizationInformation](AuthorizationInformation) | authorization object returned in case additional payment authorization is needed (i.e. payment status is pending) |
| threeDS2AuthorizationInformation | private [ThreeDS2AuthorizationInformation](ThreeDS2AuthorizationInformation) | Will contain authorization information in case payment pending under 3ds v2 authorization |


#### Methods
| Name          | Return Type   | Description   |
| ------------- | ------------- | ------------- |
| getId() | public string | Returns payment ID |
| setId(string $id) | public void | Sets ID of payment |
