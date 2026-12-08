
# Billing and GST Test Data

|Field|Value|
|---|---|
|Legal name|KEMJET HIMALOG TECHNOLOGIES PRIVATE LIMITED|
|GSTIN|`13ABCDE1234F1Z9`|
|Registered address|New Shyo Village, Kohima, Nagaland 797001|
|GST state code|`13`|
|PAN|`ABCDE1234F`|
|Contact email|[tech@kemjethimalog.com](mailto:tech@kemjethimalog.com)|
|SAC code|`998599`|
|GST rate (%)|`18`|
|Price includes GST?|No: GST added on top|
|Invoice number prefix|`KJNL`|**Arunachal (state code 12)**

Use the same values, except:
- GSTIN: `12ABCDE1234F1ZB`
- GST state code: `12`
- Invoice prefix: `KJAR`
- Address: any Itanagar address, for example "Itanagar, Arunachal Pradesh 791111"

---

# Subscript Plan Setting Test Data

|Field|Stay|Taxi|Guide|
|---|---|---|---|
|Code|`STAY_MONTHLY`|`TAXI_MONTHLY`|`GUIDE_MONTHLY`|
|Name|Stay Monthly|Taxi Monthly|Guide Monthly|
|Description|Monthly plan for hotels and homestays|Monthly plan for taxi operators|Monthly plan for tour guides|
|Business type|Stay|Taxi|Guide|
|Billing period|Monthly|Monthly|Monthly|
|Price in ₹ (without GST)|1500|500|300|
|Starts on|leave empty|leave empty|leave empty|
|Keep current subscribers on old price|No|No|No|
|Reason|Launch plan for testing|Launch plan for testing|Launch plan for testing|

---

# Free Trail Test Data 
| Field                      | Value                                  |
| -------------------------- | -------------------------------------- |
| Trial on                   | Yes                                    |
| Trial length (days)        | 30 for Stay, 14 for Taxi, 14 for Guide |
| Remind before the end      | `7, 3, 1`                              |
| Extensions allowed         | 1                                      |
| Most days per extension    | 15                                     |
| Grace days after the trial | 7                                      |
| Starts on                  | leave empty                            |
| Reason                     | Launch trial for testing               |

---

# Lapse Rules Test Data 

|Field|Value|
|---|---|
|Block new booking requests after (days)|7|
|Starts on|leave empty|
|Reason|Block after one week for testing|
