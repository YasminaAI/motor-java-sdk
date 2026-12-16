# Reference
## VehicleLookups
<details><summary><code>client.vehicleLookups.listVehicleMakers() -> List&amp;lt;VehicleLookupItem&amp;gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns vehicle makers that have at least one model. Use the returned code when requesting a quote with a customs number.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vehicleLookups().listVehicleMakers(
    GetVehicleMakersRequest
        .builder()
        .q("Toyota")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**q:** `Optional<String>` — Case-insensitive English or Arabic name search. An exact numeric code is also accepted.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vehicleLookups.listVehicleModels() -> List&amp;lt;VehicleLookupItem&amp;gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns models belonging to the selected maker. The model code submitted in a customs-number quote must belong to its maker code.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vehicleLookups().listVehicleModels(
    GetVehicleModelsRequest
        .builder()
        .makerCode(101)
        .q("Toyota")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**makerCode:** `Integer` — Maker code returned by GET /vehicle-makers.
    
</dd>
</dl>

<dl>
<dd>

**q:** `Optional<String>` — Case-insensitive English or Arabic name search. An exact numeric code is also accepted.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vehicleLookups.listVehicleBodyTypes() -> List&amp;lt;VehicleLookupItem&amp;gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns body types accepted when requesting a quote with a customs number.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vehicleLookups().listVehicleBodyTypes(
    GetVehicleBodyTypesRequest
        .builder()
        .q("Toyota")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**q:** `Optional<String>` — Case-insensitive English or Arabic name search. An exact numeric code is also accepted.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Quotes
<details><summary><code>client.quotes.showQuote(id) -> QuoteResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.quotes().showQuote(
    1,
    GetQuoteRequestsIdRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `Integer` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.quotes.deleteQuote(id) -> DeleteQuoteRequestsIdResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.quotes().deleteQuote(
    1,
    DeleteQuoteRequestsIdRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `Integer` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.quotes.listQuotes() -> PaginatedQuoteResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.quotes().listQuotes(
    GetQuoteRequestsRequest
        .builder()
        .ownerId("1234567890")
        .dateFrom("2026-06-01")
        .dateTo("2026-06-30")
        .perPage(10)
        .includeAggregates(true)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**ownerId:** `Optional<String>` — Returns only the quote requests of this owner: the `owner_id` you sent when you requested the quotes.
    
</dd>
</dl>

<dl>
<dd>

**dateFrom:** `Optional<String>` — Inclusive lower bound for quote request creation date.
    
</dd>
</dl>

<dl>
<dd>

**dateTo:** `Optional<String>` — Inclusive upper bound for quote request creation date.
    
</dd>
</dl>

<dl>
<dd>

**perPage:** `Optional<Integer>` — Number of quote requests to return per page.
    
</dd>
</dl>

<dl>
<dd>

**includeAggregates:** `Optional<Boolean>` — When true, includes quote request totals and monthly buckets for the filtered result set.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.quotes.requestQuotes(request) -> QuoteResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

For getting prices with benefits. 
The Quote IDs can be used later to issue a policy
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.quotes().requestQuotes(
    PostQuoteRequestsRequest
        .builder()
        .otp("1234")
        .ownerId("7001234567")
        .email("fleet@example.com")
        .phone("0500000000")
        .carEstimatedCost(45000.0)
        .authorizedPersonId("1012345678")
        .carSequenceNumber("123456789")
        .isOwnershipTransfer(false)
        .carModelYear(2024)
        .drivers(
            Optional.of(
                Arrays.asList(
                    PostQuoteRequestsRequestDriversItem
                        .builder()
                        .ownerId("2345678901")
                        .birthdate("1990-03-15")
                        .drivingPercentage(100)
                        .build()
                )
            )
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**acceptLanguage:** `Optional<PostQuoteRequestsRequestAcceptLanguage>` — Set to ar to receive Arabic-localized quote content.
    
</dd>
</dl>

<dl>
<dd>

**otp:** `String` — The OTP received by the customer from the Request OTP API
    
</dd>
</dl>

<dl>
<dd>

**ownerId:** `String` — The buyer's ID, 10 digits. For a person: a national ID (starts with 1 for Saudi nationals) or an Iqama ID (starts with 2 for residents). For a company (SME Motor): its Commercial Registration number (starts with 7), together with authorized_person_id and drivers.
    
</dd>
</dl>

<dl>
<dd>

**authorizedPersonId:** `Optional<String>` — Company buyer only (owner_id starts with 7), and required then: the national ID or Iqama ID of the person authorized to act for the company, who verifies by OTP and signs. Not accepted for an individual buyer.
    
</dd>
</dl>

<dl>
<dd>

**email:** `String` — Email address must be valid and belongs to the customer
    
</dd>
</dl>

<dl>
<dd>

**phone:** `String` — Phone number must start with 05 and be 10 digits
    
</dd>
</dl>

<dl>
<dd>

**birthdate:** `Optional<String>` — Individual buyer only, and required then: the owner's birthdate in YYYY-MM-DD format. For a Saudi national ID (starts with 1) give the Hijri (Umm al-Qura) date printed on the ID, for example 1409-09-14; for an Iqama ID (starts with 2) give a Gregorian date. The owner must be between 18 and 110 years old. A company buyer (owner_id starts with 7) has no birthdate: each of its drivers carries their own, and one sent for a company is ignored.
    
</dd>
</dl>

<dl>
<dd>

**carSequenceNumber:** `Optional<String>` — Car sequence number must be 5 to 10 digits
    
</dd>
</dl>

<dl>
<dd>

**customNumber:** `Optional<String>` — Customs card number between 100000 and 9999999999 for an imported vehicle. When provided, maker_code, model_code, and body_type_code are required, and car_sequence_number must be omitted.
    
</dd>
</dl>

<dl>
<dd>

**makerCode:** `Optional<Integer>` — Required with custom_number. Use a code returned by GET /vehicle-makers.
    
</dd>
</dl>

<dl>
<dd>

**modelCode:** `Optional<Integer>` — Required with custom_number. Use a code returned by GET /vehicle-models for the selected maker_code.
    
</dd>
</dl>

<dl>
<dd>

**bodyTypeCode:** `Optional<Integer>` — Required with custom_number. Use a code returned by GET /vehicle-body-types.
    
</dd>
</dl>

<dl>
<dd>

**isOwnershipTransfer:** `Optional<Boolean>` — Indicates if the ownership is being transferred
    
</dd>
</dl>

<dl>
<dd>

**currentCarOwnerId:** `Optional<String>` — Required if is_ownership_transfer is true; the current owner's national ID (starts with 1) or Iqama ID (starts with 2). Must be exactly 10 digits.
    
</dd>
</dl>

<dl>
<dd>

**carEstimatedCost:** `Double` — Estimated cost of the car
    
</dd>
</dl>

<dl>
<dd>

**carModelYear:** `Optional<Integer>` — Car model year between 1950 and next year
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `Optional<String>` — Desired policy start date in YYYY-MM-DD. Must be between tomorrow and 28 days from today (inclusive). The platform validates this range server-side.
    
</dd>
</dl>

<dl>
<dd>

**drivers:** `Optional<List<PostQuoteRequestsRequestDriversItem>>` — List of drivers for the vehicle, up to four. Optional for an individual buyer: when provided, the owner must be among the drivers with at least 25%; when omitted, the owner is the sole driver at 100%. Required for a company buyer (owner_id starts with 7), with at least one driver: a company cannot drive, and its authorized person is not assumed to drive, so list exactly who does. In both cases the driving_percentage values must add up to 100.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.quotes.uploadVehiclePhotos(id, request) -> PostQuoteRequestsIdAttachmentsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Uploads the five vehicle photos required for comprehensive cover and registers them with the insurance provider against the selected quote. Call it before requesting the payment OTP: the provider downloads and checks every image during this call, so a photo it cannot read is rejected while the customer can still retake it, rather than after they have paid. All five are required together — a partial set is rejected. The provider keeps the first set of photos it accepts for a vehicle, so a later upload for the same vehicle still returns 200 with `already_registered: true` and leaves the registered photos as they are. The quote_price_id must belong to a comprehensive quote. In the embedded flow, photos stored with Store vehicle photos for an embed session are registered by the embed itself; you do not call this endpoint.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.quotes().uploadVehiclePhotos(
    11,
    null,
    null,
    null,
    null,
    null,
    PostQuoteRequestsIdAttachmentsRequest
        .builder()
        .quotePriceId("quote_price_id")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `Integer` — ID of the quote request the photos belong to
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## EmbedSessions
<details><summary><code>client.embedSessions.createEmbedSession(request) -> EmbedSession</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Requests quotes and opens an embeddable session on them in one call, and returns a URL to put in an iframe or a WebView. Takes everything Request Quotes takes, plus where the session will run.

The customer compares quotes, chooses add-ons, gives a payout account, uploads vehicle photos and verifies by OTP inside the embed. The issued policy and its payment link are handed back to your page or your app.

To show the quotes again after the hour is up, call this again with the same payload. The quote OTP stays valid for hours, so the customer is not asked to verify twice.

Register the sites and app links a session may be opened for in API Management first.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.embedSessions().createEmbedSession(
    PostEmbedSessionsRequest
        .builder()
        .otp("1234")
        .ownerId("7001234567")
        .email("fleet@example.com")
        .phone("0500000000")
        .carEstimatedCost(45000.0)
        .platform(PostEmbedSessionsRequestPlatform.WEB)
        .authorizedPersonId("1012345678")
        .carSequenceNumber("123456789")
        .isOwnershipTransfer(false)
        .carModelYear(2024)
        .drivers(
            Optional.of(
                Arrays.asList(
                    PostEmbedSessionsRequestDriversItem
                        .builder()
                        .ownerId("2345678901")
                        .birthdate("1990-03-15")
                        .drivingPercentage(100)
                        .build()
                )
            )
        )
        .parentOrigin("https://www.example.com")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**otp:** `String` — The OTP received by the customer from the Request OTP API
    
</dd>
</dl>

<dl>
<dd>

**ownerId:** `String` — The buyer's ID, 10 digits. For a person: a national ID (starts with 1 for Saudi nationals) or an Iqama ID (starts with 2 for residents). For a company (SME Motor): its Commercial Registration number (starts with 7), together with authorized_person_id and drivers.
    
</dd>
</dl>

<dl>
<dd>

**authorizedPersonId:** `Optional<String>` — Company buyer only (owner_id starts with 7), and required then: the national ID or Iqama ID of the person authorized to act for the company, who verifies by OTP and signs. Not accepted for an individual buyer.
    
</dd>
</dl>

<dl>
<dd>

**email:** `String` — Email address must be valid and belongs to the customer
    
</dd>
</dl>

<dl>
<dd>

**phone:** `String` — Phone number must start with 05 and be 10 digits
    
</dd>
</dl>

<dl>
<dd>

**birthdate:** `Optional<String>` — Individual buyer only, and required then: the owner's birthdate in YYYY-MM-DD format. For a Saudi national ID (starts with 1) give the Hijri (Umm al-Qura) date printed on the ID, for example 1409-09-14; for an Iqama ID (starts with 2) give a Gregorian date. The owner must be between 18 and 110 years old. A company buyer (owner_id starts with 7) has no birthdate: each of its drivers carries their own, and one sent for a company is ignored.
    
</dd>
</dl>

<dl>
<dd>

**carSequenceNumber:** `Optional<String>` — Car sequence number must be 5 to 10 digits
    
</dd>
</dl>

<dl>
<dd>

**customNumber:** `Optional<String>` — Customs card number between 100000 and 9999999999 for an imported vehicle. When provided, maker_code, model_code, and body_type_code are required, and car_sequence_number must be omitted.
    
</dd>
</dl>

<dl>
<dd>

**makerCode:** `Optional<Integer>` — Required with custom_number. Use a code returned by GET /vehicle-makers.
    
</dd>
</dl>

<dl>
<dd>

**modelCode:** `Optional<Integer>` — Required with custom_number. Use a code returned by GET /vehicle-models for the selected maker_code.
    
</dd>
</dl>

<dl>
<dd>

**bodyTypeCode:** `Optional<Integer>` — Required with custom_number. Use a code returned by GET /vehicle-body-types.
    
</dd>
</dl>

<dl>
<dd>

**isOwnershipTransfer:** `Optional<Boolean>` — Indicates if the ownership is being transferred
    
</dd>
</dl>

<dl>
<dd>

**currentCarOwnerId:** `Optional<String>` — Required if is_ownership_transfer is true; the current owner's national ID (starts with 1) or Iqama ID (starts with 2). Must be exactly 10 digits.
    
</dd>
</dl>

<dl>
<dd>

**carEstimatedCost:** `Double` — Estimated cost of the car
    
</dd>
</dl>

<dl>
<dd>

**carModelYear:** `Optional<Integer>` — Car model year between 1950 and next year
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `Optional<String>` — Desired policy start date in YYYY-MM-DD. Must be between tomorrow and 28 days from today (inclusive). The platform validates this range server-side.
    
</dd>
</dl>

<dl>
<dd>

**drivers:** `Optional<List<PostEmbedSessionsRequestDriversItem>>` — List of drivers for the vehicle, up to four. Optional for an individual buyer: when provided, the owner must be among the drivers with at least 25%; when omitted, the owner is the sole driver at 100%. Required for a company buyer (owner_id starts with 7), with at least one driver: a company cannot drive, and its authorized person is not assumed to drive, so list exactly who does. In both cases the driving_percentage values must add up to 100.
    
</dd>
</dl>

<dl>
<dd>

**platform:** `PostEmbedSessionsRequestPlatform` — Where the session will run. `web` for an iframe, `webview` for a mobile app. There is no default: each one requires a different field below.
    
</dd>
</dl>

<dl>
<dd>

**parentOrigin:** `Optional<String>` — Web only, and required there. The site the iframe will sit on: scheme and domain with nothing after it. Must be one of the iframe hosts registered in API Management. Prohibited for a webview, which has no origin.
    
</dd>
</dl>

<dl>
<dd>

**deepLink:** `Optional<String>` — WebView only, and required there. Where your app is reopened once the policy is issued, with `?yasmina_policy_id=` added. Must be one of the deep links registered in API Management. Prohibited for the web, which is handed the policy by postMessage instead.
    
</dd>
</dl>

<dl>
<dd>

**redirectUrl:** `Optional<String>` — Optional. Where the customer gets redirected once a successful purchase is made. Include policyID in a query string and it is replaced with the policy's id. Must be on one of your iframe hosts, or one of your deep links for a WebView. Left out, the customer is redirected to the Yasmina confirmation page.
    
</dd>
</dl>

<dl>
<dd>

**locale:** `Optional<PostEmbedSessionsRequestLocale>` — The language the embed opens in. Defaults to the customer's browser.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.embedSessions.showEmbedSession(id) -> GetEmbedSessionsIdResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a session you created earlier, including its URL and whether it has expired.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.embedSessions().showEmbedSession(
    1,
    GetEmbedSessionsIdRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `Integer` — The session id returned when it was created.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.embedSessions.storeVehiclePhotosForAnEmbedSession(id, request) -> PostEmbedSessionsIdPhotosResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

**Embedded flow only.** If your site or app already holds the five vehicle photos comprehensive cover needs, hand them over here after opening the session and before the customer opens the embed. The customer is then not asked to upload photos inside the frame: Yasmina registers this set with the insurance provider itself, against whichever quotation the customer picks.

Same files and limits as Upload vehicle photos, without a `quote_price_id`. The photos are checked and stored only; nothing is sent to the provider by this call. All five are required together, and calling it again replaces the stored set.

Do not use this from a server-to-server integration: there, upload the photos against the selected quote with Upload vehicle photos.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.embedSessions().storeVehiclePhotosForAnEmbedSession(
    1,
    null,
    null,
    null,
    null,
    null,
    PostEmbedSessionsIdPhotosRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `Integer` — The session id returned when it was created.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Policies
<details><summary><code>client.policies.showPolicy(carPolicy) -> Policy</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Show a specific policy
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.policies().showPolicy(
    1,
    GetPoliciesCarPolicyRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**carPolicy:** `Integer` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.policies.listPolicies() -> PaginatedPolicyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Listing requested policies
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.policies().listPolicies(
    GetPoliciesRequest
        .builder()
        .dateFrom("2026-06-01")
        .dateTo("2026-06-30")
        .includeAggregates(true)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**quoteRequestId:** `Optional<Integer>` 
    
</dd>
</dl>

<dl>
<dd>

**quotePriceId:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**providerPolicyId:** `Optional<Integer>` 
    
</dd>
</dl>

<dl>
<dd>

**carSequenceNumber:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**newOwnerId:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**previousOwnerId:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**status:** `Optional<Integer>` 
    
</dd>
</dl>

<dl>
<dd>

**minPrice:** `Optional<Double>` 
    
</dd>
</dl>

<dl>
<dd>

**maxPrice:** `Optional<Double>` 
    
</dd>
</dl>

<dl>
<dd>

**perPage:** `Optional<Integer>` 
    
</dd>
</dl>

<dl>
<dd>

**dateFrom:** `Optional<String>` — Inclusive lower bound for the policy date. For issued policies (`status=1`), this filters by `uploaded_at` (the provider policy issue timestamp) and falls back to `created_at` when `uploaded_at` is unavailable. For other statuses, this filters by `created_at`.
    
</dd>
</dl>

<dl>
<dd>

**dateTo:** `Optional<String>` — Inclusive upper bound for the policy date. For issued policies (`status=1`), this filters by `uploaded_at` (the provider policy issue timestamp) and falls back to `created_at` when `uploaded_at` is unavailable. For other statuses, this filters by `created_at`.
    
</dd>
</dl>

<dl>
<dd>

**includeAggregates:** `Optional<Boolean>` — When true, includes policy totals, total price, and monthly buckets for the filtered result set.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.policies.issuePolicy(request) -> Policy</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

For issuing a new policy
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.policies().issuePolicy(
    PostPoliciesRequest
        .builder()
        .otp("1234")
        .quoteRequestId(123)
        .quoteReferenceId("550e8400-e29b-41d4-a716-446655440000")
        .quotePriceId("550e8400-e29b-41d4-a716-446655440001")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**otp:** `String` — The OTP received by the customer from the Issue OTP API
    
</dd>
</dl>

<dl>
<dd>

**quoteRequestId:** `Integer` — ID of the car quote request
    
</dd>
</dl>

<dl>
<dd>

**quoteReferenceId:** `String` — Unique identifier for the quote reference ID (coming from POST /quote-requests)
    
</dd>
</dl>

<dl>
<dd>

**quotePriceId:** `String` — Unique identifier for the quote price ID that exists inside a quote item (coming from POST /quote-requests)
    
</dd>
</dl>

<dl>
<dd>

**benefits:** `Optional<List<String>>` — List of benefit UUIDs
    
</dd>
</dl>

<dl>
<dd>

**extraFields:** `Optional<Map<String, Object>>` — Optional free-form object with additional fields. Total JSON-encoded size must not exceed 255 characters.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## OtPs
<details><summary><code>client.otPs.requestOtpForQuoteVerification(request)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sends a quote verification OTP to the provided email and phone number. The OTP remains valid for 8 hours and can be reused for multiple quote requests during that period. Requesting a new quote OTP invalidates the previous one.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.otPs().requestOtpForQuoteVerification(
    PostQuoteOtpRequest
        .builder()
        .email("someone@example.com")
        .phone("0501234567")
        .ownerId("1012345678")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**email:** `String` — Email address of the car owner
    
</dd>
</dl>

<dl>
<dd>

**phone:** `String` — Phone number starting with 05 and containing 10 digits
    
</dd>
</dl>

<dl>
<dd>

**ownerId:** `String` — National ID or Iqama ID of the car owner (10 digits). For a company buyer, the authorized person's ID: they receive and enter the code.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.otPs.requestOtpForIssuingPolicy(request)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sends a separate policy issuance OTP. This OTP is valid for 15 minutes and must be submitted to POST /policies before it expires. The 8-hour quote OTP validity does not apply to policy issuance.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.otPs().requestOtpForIssuingPolicy(
    PostIssueOtpRequest
        .builder()
        .email("someone@example.com")
        .phone("0501234567")
        .ownerId("1012345678")
        .quoteRequestId(123)
        .quoteReferenceId("550e8400-e29b-41d4-a716-446655440000")
        .quotePriceId("550e8400-e29b-41d4-a716-446655440001")
        .iban("SA0380000000608010167519")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**email:** `String` — Email address of the car owner
    
</dd>
</dl>

<dl>
<dd>

**phone:** `String` — Phone number starting with 05 and containing 10 digits
    
</dd>
</dl>

<dl>
<dd>

**ownerId:** `String` — National ID or Iqama ID of the car owner (10 digits)
    
</dd>
</dl>

<dl>
<dd>

**quoteRequestId:** `Integer` — ID of the car quote request
    
</dd>
</dl>

<dl>
<dd>

**quoteReferenceId:** `String` — Unique identifier for the quote reference ID (coming from POST /quote-requests)
    
</dd>
</dl>

<dl>
<dd>

**quotePriceId:** `String` — Unique identifier for the quote price ID that exists inside a quote item (coming from POST /quote-requests)
    
</dd>
</dl>

<dl>
<dd>

**iban:** `String` — The customer's Saudi IBAN: SA followed by 22 alphanumeric characters, no spaces. It must be a valid Saudi IBAN (correct check digits), so made-up values are rejected. It is sent to the insurance provider with the payment OTP request and used to transfer claim settlements and refunds to the customer; the account is never charged.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

