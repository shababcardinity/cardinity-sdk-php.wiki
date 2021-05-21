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




#### Getter Methods
| Name          | Return Type   | Description   |
| ------------- | ------------- | ------------- |
| getId() | public string | Returns payment ID |
| getAmount() | public double | Returns Amount |
| getCurrency() | public double | Returns currency of payment |
| getCreated() | public string | Gets created date of payment |
| getType() | public string | Gets type of payment |
| getLive() | public boolean | Return true if payment is live. False if test |
| getSettle() | public boolean | True purchase, False authorization |
| getStatus() | public string | Return status of payment. (Can be either "pending" , "approved" or "declined" ) |
| getError() | public string | Human readable error if any |
| getOrderId() | public string |  |
| getDescription() | public string |  |
| getCountry() | public string |  |
| getPaymentMethod() | public string |  |
| getPaymentInstrument() | public [PaymentInstrumentInterface](PaymentInstrumentInterface) |  |
| getAuthorizeData() | public string | Deprecated. shound not be used. Use getAuthorizationInformation instead  |
| getAuthorizationInformation() | public [AuthorizationInformation](AuthorizationInformation) | Gets AuthorizationInformation |
| getThreeds2Data() | public ThreeDS2AuthorizationInformation | Gets [ThreeDS2AuthorizationInformation](ThreeDS2AuthorizationInformation) |
| isThreedsV1() | public boolean | Return true if the payment is 3D secure v1 authorization |
| isThreedsV2() | public boolean | Return true if the payment is 3D secure v2 authorization |
| isPending() | public boolean | Return true if payment is pending and authorization is needed |
| isApproved() | public boolean | Return true if payment approved |
| isDeclined() | public boolean | Return true if payment rejected |



| setId(string $id) | public void | Sets ID of payment |
| setAmount(string $id) | public void | Sets amount value of payment |
| setCurrency(string $id) | public void | Sets currency of payment |
| setCreated(string $id) | public void | Sets created date of payment |
| setType(string $id) | public void | Sets type of payment |
| setLive(boolean $id) | public void | Sets live status of payment |
| setSettle(boolean $id) | public void |  |
| setStatus(string $id) | public void | Can be either "pending" , "approved" or "declined" |
| setSettle(boolean $id) | public void |  |
