# Yubi Markets — Analytics Event Catalog

> Auto-generated: 2026-04-29T11:43:53.976Z | **133 events** across **14 domains**

## Table of Contents

- [AUTH](#auth) — 9 events
- [FIXED_DEPOSIT](#fixed-deposit) — 15 events
- [INVESTOR](#investor) — 13 events
- [TEAM_MEMBERS](#team-members) — 8 events
- [INVESTOR_COMING_SOON](#investor-coming-soon) — 2 events
- [KYC](#kyc) — 35 events
- [LOGIN](#login) — 6 events
- [LOGOUT](#logout) — 16 events
- [MUTUAL_FUNDS](#mutual-funds) — 7 events
- [PAYMENT_STATUS](#payment-status) — 4 events
- [REDIRECT](#redirect) — 11 events
- [SIGNUP](#signup) — 5 events
- [VERIFY_PHONE](#verify-phone) — 1 events
- [VERIFY_EMAIL](#verify-email) — 1 events

---

## Summary

| Domain               | Event Count |
| -------------------- | ----------- |
| AUTH                 | 9           |
| FIXED_DEPOSIT        | 15          |
| INVESTOR             | 13          |
| TEAM_MEMBERS         | 8           |
| INVESTOR_COMING_SOON | 2           |
| KYC                  | 35          |
| LOGIN                | 6           |
| LOGOUT               | 16          |
| MUTUAL_FUNDS         | 7           |
| PAYMENT_STATUS       | 4           |
| REDIRECT             | 11          |
| SIGNUP               | 5           |
| VERIFY_PHONE         | 1           |
| VERIFY_EMAIL         | 1           |
| **Total**            | **133**     |

---

## AUTH

| Event Name                  | Description                                                                      | Properties Example                                                             |
| --------------------------- | -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| `RESEND_BUTTON_CLICK`       | Fired when resend button is clicked on OTP page                                  | `{ "method": "EMAIL" }`                                                        |
| `OTP_SUBMITTED`             | Fired when OTP is submitted and further verification is needed                   | `{ "status": "email_pending", "method": "MOBILE" }`                            |
| `OTP_VERIFICATION_SUCCESS`  | Fired when OTP is verified successfully                                          | `{ "status": "success", "method": "EMAIL", "identifier": "user@example.com" }` |
| `OTP_VERIFICATION_FAILED`   | Fired when OTP verification fails across any role                                | `{ "errorCode": "INVALID_OTP", "errorMessage": "OTP expired" }`                |
| `LOGIN_SUCCESS`             | Fired when full authentication is complete (both OTP channels verified)          | `{ "method": "EMAIL" }`                                                        |
| `DISTRIBUTOR_LOGIN_SUCCESS` | Fired when a distributor successfully logs in and OTP is verified                | `{ "userId": "dist_123", "loginMethod": "EMAIL" }`                             |
| `INVESTOR_LOGIN_SUCCESS`    | Fired when an investor successfully logs in and OTP is verified                  | `{ "userId": "inv_123", "loginMethod": "EMAIL" }`                              |
| `RM_LOGIN_SUCCESS`          | Fired when an RM (Relationship Manager) successfully logs in and OTP is verified | `{ "userId": "rm_123", "loginMethod": "EMAIL" }`                               |
| `YUBI_RM_LOGIN_SUCCESS`     | Fired when a Yubi RM successfully logs in and OTP is verified                    | `{ "userId": "yubi_rm_123", "loginMethod": "EMAIL" }`                          |

---

## FIXED_DEPOSIT

| Event Name                   | Description                                                       | Properties Example                                                                                                                         |
| ---------------------------- | ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `FD_DASHBOARD_VIEWED`        | Fired when the Fixed Deposit dashboard page is viewed             | —                                                                                                                                          |
| `FD_EXPLORE_VIEWED`          | Fired when the FD explore/browse page is viewed                   | —                                                                                                                                          |
| `FD_DETAIL_VIEWED`           | Fired when an FD issuer detail page is viewed                     | `{ "issuerName": "Bajaj Finance" }`                                                                                                        |
| `FD_BOOKING_VIEWED`          | Fired when the FD booking form page is viewed                     | —                                                                                                                                          |
| `FD_ORDERS_VIEWED`           | Fired when the FD orders history page is viewed                   | —                                                                                                                                          |
| `FD_SCHEME_FILTER_APPLIED`   | Fired when user applies a filter on the FD explore page           | `{ "filterTag": "SC" }`                                                                                                                    |
| `FD_CLIENT_INVITE_INITIATED` | Fired when RM clicks Send Invite for a client on the FD dashboard | `{ "clientId": "client-uuid-123" }`                                                                                                        |
| `FD_CLIENT_INVITE_SUCCESS`   | Fired when the send-invite API call returns 200                   | `{ "clientId": "client-uuid-123" }`                                                                                                        |
| `FD_CLIENT_INVITE_FAILED`    | Fired when the send-invite API call returns an error              | `{ "clientId": "client-uuid-123", "errorCode": "404" }`                                                                                    |
| `FD_BOOKING_INITIATED`       | Fired when RM submits the FD booking form (before API calls)      | `{ "clientId": "client-uuid-123", "issuerName": "Bajaj Finance", "investmentAmount": 100000, "tenure": 365, "interestPayout": "MONTHLY" }` |
| `FD_BOOKING_SUCCESS`         | Fired when both /create and /initiate-partner-handoff succeed     | `{ "clientId": "client-uuid-123", "issuerName": "Bajaj Finance", "fdId": "fd-uuid-456", "investmentId": "inv-uuid-789" }`                  |
| `FD_BOOKING_FAILED`          | Fired when either /create or /initiate-partner-handoff fails      | `{ "clientId": "client-uuid-123", "issuerName": "Bajaj Finance", "errorCode": "500", "failedStep": "CREATE" }`                             |
| `FD_SCHEMES_LOAD_FAILED`     | Fired when the fetchSchemes background load fails                 | `{ "errorCode": "NETWORK_ERROR" }`                                                                                                         |
| `FD_DETAIL_LOAD_FAILED`      | Fired when fetchIssuerDetails or fetchTenureRates fails           | `{ "issuerName": "Bajaj Finance", "errorCode": "500", "failedStep": "ISSUER_DETAILS" }`                                                    |
| `FD_ORDERS_LOAD_FAILED`      | Fired when the fetchOrders background load fails                  | `{ "errorCode": "NETWORK_ERROR" }`                                                                                                         |

---

## INVESTOR

| Event Name                              | Description                                                                 | Properties Example                                                                 |
| --------------------------------------- | --------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `INVESTOR_DASHBOARD_PAGE_VIEWED`        | Fired when the RM views the investor dashboard (client list)                | —                                                                                  |
| `INVESTOR_ADD_PAN_STEP_VIEWED`          | Fired when the PAN verification step of the add-investor wizard is shown    | —                                                                                  |
| `INVESTOR_ADD_DETAILS_STEP_VIEWED`      | Fired when the client details form step of the add-investor wizard is shown | `{ "clientType": "INDIVIDUAL" }`                                                   |
| `INVESTOR_ADD_PRODUCT_STEP_VIEWED`      | Fired when the product selection step of the add-investor wizard is shown   | `{ "clientId": "client-uuid-123", "clientType": "INDIVIDUAL" }`                    |
| `INVESTOR_CLIENT_SUBMIT_INITIATED`      | Fired when RM submits the investor client details form (before API call)    | `{ "clientType": "INDIVIDUAL" }`                                                   |
| `INVESTOR_CLIENT_SUBMIT_SUCCESS`        | Fired when the client onboarding API returns successfully                   | `{ "clientId": "client-uuid-123", "clientType": "INDIVIDUAL" }`                    |
| `INVESTOR_CLIENT_SUBMIT_FAILED`         | Fired when the client onboarding API returns an error                       | `{ "errorCode": "409", "clientType": "INDIVIDUAL" }`                               |
| `INVESTOR_PRODUCT_PREFERENCE_INITIATED` | Fired when RM submits product preferences for a client (before API call)    | `{ "clientId": "client-uuid-123", "products": [ "FD", "MF" ], "productCount": 2 }` |
| `INVESTOR_PRODUCT_PREFERENCE_SUCCESS`   | Fired when the product preferences API returns successfully                 | `{ "clientId": "client-uuid-123", "products": [ "FD", "MF" ], "productCount": 2 }` |
| `INVESTOR_PRODUCT_PREFERENCE_FAILED`    | Fired when the product preferences API returns an error                     | `{ "errorCode": "400", "clientId": "client-uuid-123" }`                            |
| `INVESTOR_INVITE_INITIATED`             | Fired when the system begins sending an onboarding invite to the investor   | `{ "clientId": "client-uuid-123" }`                                                |
| `INVESTOR_INVITE_SUCCESS`               | Fired when the send-invite API call returns successfully                    | `{ "clientId": "client-uuid-123" }`                                                |
| `INVESTOR_INVITE_FAILED`                | Fired when the send-invite API call returns an error                        | `{ "errorCode": "404", "clientId": "client-uuid-123" }`                            |

---

## TEAM_MEMBERS

| Event Name                      | Description                                                          | Properties Example                                        |
| ------------------------------- | -------------------------------------------------------------------- | --------------------------------------------------------- |
| `TEAM_MEMBERS_PAGE_VIEW`        | Fired when the Team Members management page is viewed                | —                                                         |
| `TEAM_MEMBER_INVITE_INITIATED`  | Fired when admin submits the Add Team Member form (before API calls) | `{ "role": "RM" }`                                        |
| `TEAM_MEMBER_INVITE_SUCCESS`    | Fired when user creation and invitation email both succeed           | `{ "role": "RM" }`                                        |
| `TEAM_MEMBER_INVITE_FAILED`     | Fired when user creation or invitation email fails                   | `{ "errorCode": "CONFLICT", "role": "RM" }`               |
| `TEAM_MEMBER_UPDATE_INITIATED`  | Fired when admin submits the Edit Team Member form (before API call) | `{ "userId": "user-uuid-123" }`                           |
| `TEAM_MEMBER_UPDATE_SUCCESS`    | Fired when the team member update API call returns successfully      | `{ "userId": "user-uuid-123" }`                           |
| `TEAM_MEMBER_UPDATE_FAILED`     | Fired when the team member update API call returns an error          | `{ "errorCode": "NOT_FOUND", "userId": "user-uuid-123" }` |
| `TEAM_MEMBERS_LIST_LOAD_FAILED` | Fired when the paginated team members list fails to load             | `{ "errorCode": "NETWORK_ERROR" }`                        |

---

## INVESTOR_COMING_SOON

| Event Name                                   | Description                                                                                                 | Properties Example                  |
| -------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------- |
| `INVESTOR_COMING_SOON_PAGE_VIEWED`           | Fired when an investor lands on the coming-soon holding page                                                | `{ "variant": "with_distributor" }` |
| `INVESTOR_COMING_SOON_CONTACT_EMAIL_CLICKED` | Fired when the investor clicks the support email link on the coming-soon page (no-distributor variant only) | —                                   |

---

## KYC

| Event Name                                | Description                                                                 | Properties Example                                                                                         |
| ----------------------------------------- | --------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `KYC_PAN_PAGE_VIEW`                       | Fired when the KYC PAN verification page is viewed                          | —                                                                                                          |
| `KYC_PAN_SUBMIT_INITIATED`                | Fired when user initiates PAN verification                                  | `{ "source": "kyc_pan_step" }`                                                                             |
| `KYC_PAN_VERIFY_SUCCESS`                  | Fired when PAN verification is successful                                   | `{ "name": "RAHUL TRADERS" }`                                                                              |
| `KYC_PAN_VERIFY_FAILED`                   | Fired when PAN verification fails                                           | `{ "errorCode": "INVALID_PAN", "errorMessage": "Invalid PAN format" }`                                     |
| `KYC_ENTITY_PAGE_VIEW`                    | Fired when the KYC entity creation page is viewed                           | —                                                                                                          |
| `KYC_ENTITY_SUBMIT_INITIATED`             | Fired when user initiates entity creation                                   | `{ "source": "kyc_entity_step", "businessType": "PRIVATE_LIMITED" }`                                       |
| `KYC_ENTITY_CREATE_SUCCESS`               | Fired when entity creation is successful                                    | `{ "entityId": "ent_123456", "businessType": "PRIVATE_LIMITED" }`                                          |
| `KYC_ENTITY_CREATE_FAILED`                | Fired when entity creation fails                                            | `{ "errorCode": "ENTITY_EXISTS", "errorMessage": "Entity with PAN already exists" }`                       |
| `KYC_DOCUMENT_REMINDER_PAGE_VIEW`         | Fired when document reminder screen is viewed                               | —                                                                                                          |
| `KYC_DOCUMENT_REMINDER_AUTO_REDIRECT`     | Fired when timer expires and auto-redirects to address verification         | —                                                                                                          |
| `KYC_DOCUMENT_REMINDER_SKIP`              | Fired when user skips the document reminder screen                          | `{ "timeRemaining": 10 }`                                                                                  |
| `KYC_ADDRESS_PAGE_VIEW`                   | Fired when the KYC address verification page is viewed                      | —                                                                                                          |
| `KYC_ADDRESS_METHOD_SELECTED`             | Fired when user selects a verification method                               | `{ "method": "CIN" }`                                                                                      |
| `KYC_CIN_SUBMIT_INITIATED`                | Fired when user initiates CIN verification                                  | `{ "source": "kyc_address_cin_step" }`                                                                     |
| `KYC_CIN_VERIFY_SUCCESS`                  | Fired when CIN verification is successful                                   | `{ "kycItemId": "3fa85f64-5717-4562-b3fc-2c963f66afa6" }`                                                  |
| `KYC_CIN_VERIFY_FAILED`                   | Fired when CIN verification fails                                           | `{ "errorCode": "INVALID_CIN", "errorMessage": "Invalid CIN format" }`                                     |
| `KYC_ADDRESS_CIN_FETCH_SUCCESS`           | Fired when CIN address data is fetched successfully                         | `{ "kycItemId": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "companyName": "RAHUL TRADERS PVT LTD" }`          |
| `KYC_ADDRESS_CIN_FETCH_FAILED`            | Fired when CIN address data fetch fails                                     | `{ "errorCode": "FETCH_ERROR", "errorMessage": "Failed to fetch address data" }`                           |
| `KYC_ADDRESS_SUBMIT_INITIATED`            | Fired when user initiates address submission                                | `{ "source": "kyc_address_step", "method": "CIN" }`                                                        |
| `KYC_ADDRESS_SUBMIT_SUCCESS`              | Fired when address submission is successful                                 | `{ "kycItemId": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "method": "CIN" }`                                 |
| `KYC_ADDRESS_SUBMIT_FAILED`               | Fired when address submission fails                                         | `{ "errorCode": "VALIDATION_ERROR", "errorMessage": "Invalid address data", "method": "CIN" }`             |
| `KYC_ADDRESS_DIGILOCKER_INITIATED`        | Fired when user starts Digilocker address verification                      | —                                                                                                          |
| `KYC_ADDRESS_DIGILOCKER_FETCH_INITIATED`  | Fired when Digilocker address verification fetch is initiated               | `{ "kycItemId": "3fa85f64-5717-4562-b3fc-2c963f66afa6" }`                                                  |
| `KYC_ADDRESS_DIGILOCKER_FETCH_SUCCESS`    | Fired when Digilocker address verification fetch succeeds                   | `{ "kycItemId": "3fa85f64-5717-4562-b3fc-2c963f66afa6" }`                                                  |
| `KYC_BANK_PAGE_VIEW`                      | Fired when the KYC bank verification page is viewed                         | —                                                                                                          |
| `KYC_BANK_METHOD_SELECTED`                | Fired when user selects a bank verification method                          | `{ "method": "PENNY_DROP" }`                                                                               |
| `KYC_BANK_SUBMIT_INITIATED`               | Fired when user initiates bank verification                                 | `{ "source": "kyc_bank_penny_drop", "method": "PENNY_DROP" }`                                              |
| `KYC_BANK_VERIFY_SUCCESS`                 | Fired when bank verification is successful                                  | `{ "kycItemId": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "method": "PENNY_DROP" }`                          |
| `KYC_BANK_VERIFY_FAILED`                  | Fired when bank verification fails                                          | `{ "errorCode": "VALIDATION_ERROR", "errorMessage": "Invalid bank details", "method": "PENNY_DROP" }`      |
| `KYC_BANK_NAVIGATE_TERMS`                 | Fired when user is navigated to Terms & Conditions after bank verification  | —                                                                                                          |
| `KYC_BANK_DIGITAL_FAILED_REDIRECT_MANUAL` | Fired when digital verification fails and user is redirected to manual flow | —                                                                                                          |
| `KYC_TERMS_PAGE_VIEW`                     | Fired when the KYC terms & conditions page is viewed                        | —                                                                                                          |
| `KYC_TERMS_SUBMIT_INITIATED`              | Fired when user initiates consent submission                                | `{ "entityId": "ent_123456", "source": "kyc_terms" }`                                                      |
| `KYC_TERMS_SUBMIT_SUCCESS`                | Fired when terms consent submission succeeds                                | `{ "entityId": "ent_123456" }`                                                                             |
| `KYC_TERMS_SUBMIT_FAILED`                 | Fired when terms consent submission fails                                   | `{ "entityId": "ent_123456", "errorCode": "VALIDATION_ERROR", "errorMessage": "Invalid consent payload" }` |

---

## LOGIN

| Event Name             | Description                                                           | Properties Example                                                                                            |
| ---------------------- | --------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `LOGIN_PAGE_VIEW`      | Fired when the login page is viewed                                   | —                                                                                                             |
| `LOGIN_INPUT_START`    | Fired when the login input field is focused                           | —                                                                                                             |
| `LOGIN_INPUT_COMPLETE` | Fired when the login input field loses focus                          | —                                                                                                             |
| `LOGIN_INITIATED`      | Fired when a user initiates the login process                         | `{ "loginMethod": "EMAIL", "source": "login_page" }`                                                          |
| `LOGIN_OTP_SENT`       | Fired when login API succeeds and OTP has been dispatched to the user | `{ "userId": "user_123", "loginMethod": "EMAIL", "timestamp": "2024-01-15T10:30:00Z" }`                       |
| `LOGIN_FAILED`         | Fired when a user login attempt fails                                 | `{ "errorCode": "INVALID_CREDENTIALS", "errorMessage": "Invalid email or password", "loginMethod": "EMAIL" }` |

---

## LOGOUT

| Event Name                     | Description                                                                | Properties Example                 |
| ------------------------------ | -------------------------------------------------------------------------- | ---------------------------------- |
| `LOGOUT_INITIATED`             | Fired when the logout flow begins, before the API call is made             | —                                  |
| `LOGOUT_SUCCESS`               | Fired when the logout API call returns successfully                        | —                                  |
| `LOGOUT_FAILED`                | Fired when the logout API call returns an error (user is still redirected) | `{ "errorCode": "NETWORK_ERROR" }` |
| `DISTRIBUTOR_LOGOUT_INITIATED` | Fired when a distributor initiates logout                                  | —                                  |
| `DISTRIBUTOR_LOGOUT_SUCCESS`   | Fired when a distributor logout is successful                              | —                                  |
| `DISTRIBUTOR_LOGOUT_FAILED`    | Fired when a distributor logout fails                                      | `{ "errorCode": "NETWORK_ERROR" }` |
| `INVESTOR_LOGOUT_INITIATED`    | Fired when an investor initiates logout                                    | —                                  |
| `INVESTOR_LOGOUT_SUCCESS`      | Fired when an investor logout is successful                                | —                                  |
| `INVESTOR_LOGOUT_FAILED`       | Fired when an investor logout fails                                        | `{ "errorCode": "NETWORK_ERROR" }` |
| `RM_LOGOUT_INITIATED`          | Fired when an RM (Relationship Manager) initiates logout                   | —                                  |
| `RM_LOGOUT_SUCCESS`            | Fired when an RM logout is successful                                      | —                                  |
| `RM_LOGOUT_FAILED`             | Fired when an RM logout fails                                              | `{ "errorCode": "NETWORK_ERROR" }` |
| `YUBI_RM_LOGOUT_INITIATED`     | Fired when a Yubi RM initiates logout                                      | —                                  |
| `YUBI_RM_LOGOUT_SUCCESS`       | Fired when a Yubi RM logout is successful                                  | —                                  |
| `YUBI_RM_LOGOUT_FAILED`        | Fired when a Yubi RM logout fails                                          | `{ "errorCode": "NETWORK_ERROR" }` |
| `SWITCH_PROFILE`               | Fired when user switches profile/role                                      | —                                  |

---

## MUTUAL_FUNDS

| Event Name                | Description                                                                                             | Properties Example                 |
| ------------------------- | ------------------------------------------------------------------------------------------------------- | ---------------------------------- |
| `MF_PAGE_VIEWED`          | Fired when the investor lands on the Mutual Funds page                                                  | —                                  |
| `MF_STATUS_LOADED`        | Fired when the initial MF status fetch returns a known state, indicating which screen the investor sees | `{ "status": "redirect_ready" }`   |
| `MF_STATUS_LOAD_FAILED`   | Fired when the initial MF status fetch returns a generic API error                                      | `{ "errorCode": "NETWORK_ERROR" }` |
| `MF_ONBOARDING_INITIATED` | Fired when the investor clicks Start Onboarding, before the API call is made                            | —                                  |
| `MF_ONBOARDING_SUCCESS`   | Fired when the MF onboarding API call returns successfully                                              | —                                  |
| `MF_ONBOARDING_FAILED`    | Fired when the MF onboarding API call returns an error                                                  | `{ "errorCode": "400" }`           |
| `MF_REDIRECT_CONTINUED`   | Fired when the investor clicks Continue to open the MF portal in a new tab                              | —                                  |

---

## PAYMENT_STATUS

| Event Name                    | Description                                                                  | Properties Example        |
| ----------------------------- | ---------------------------------------------------------------------------- | ------------------------- |
| `PAYMENT_STATUS_PAGE_VIEW`    | Fired when the Payment Status page is viewed                                 | —                         |
| `PAYMENT_STATUS_POLL_SUCCESS` | Fired when payment status polling resolves with a final status               | `{ "status": "SUCCESS" }` |
| `PAYMENT_STATUS_POLL_TIMEOUT` | Fired when payment status polling times out before a final status is reached | —                         |
| `PAYMENT_STATUS_POLL_FAILED`  | Fired when payment status polling fails due to a network or API error        | —                         |

---

## REDIRECT

| Event Name                         | Description                                                                                       | Properties Example                                     |
| ---------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| `REDIRECT_PAGE_VIEW`               | Fired when a user lands on the /redirect page to process a redirect link                          | —                                                      |
| `REDIRECT_TOKEN_RESOLVE_INITIATED` | Fired when the app starts resolving a redirect token, before the API call                         | —                                                      |
| `REDIRECT_TOKEN_RESOLVE_SUCCESS`   | Fired when the redirect token is successfully resolved and the action is known                    | `{ "action": "fd_pay" }`                               |
| `REDIRECT_TOKEN_RESOLVE_FAILED`    | Fired when the token resolve API call fails for any reason, including 401                         | `{ "errorCode": "404" }`                               |
| `REDIRECT_TOKEN_EXPIRED`           | Fired when the token resolves successfully but has already expired                                | `{ "action": "client_onboard" }`                       |
| `REDIRECT_UNAUTHORIZED`            | Fired when a 401 is received and the OTP re-authentication flow is triggered                      | —                                                      |
| `REDIRECT_NAVIGATION_TRIGGERED`    | Fired immediately before window.location.replace() is called — confirms the redirect completed    | `{ "action": "fd_pay" }`                               |
| `REDIRECT_STRATEGY_FAILED`         | Fired when strategy execution fails after token resolution (e.g. Fixerra API error, missing fdId) | `{ "action": "fd_pay", "errorCode": "NETWORK_ERROR" }` |
| `REDIRECT_OTP_INITIATE_INITIATED`  | Fired when the app starts the OTP login flow after a 401 redirect response                        | `{ "partyType": "ENTITY" }`                            |
| `REDIRECT_OTP_INITIATE_SUCCESS`    | Fired when OTP is successfully sent and user is redirected to verify-otp page                     | `{ "otpDeliveryMethod": "SMS" }`                       |
| `REDIRECT_OTP_INITIATE_FAILED`     | Fired when the OTP initiation API call fails                                                      | `{ "errorCode": "NETWORK_ERROR" }`                     |

---

## SIGNUP

| Event Name            | Description                                         | Properties Example                                        |
| --------------------- | --------------------------------------------------- | --------------------------------------------------------- |
| `SIGNUP_PAGE_VIEW`    | Fired when the signup page is viewed                | —                                                         |
| `SIGNUP_STARTED`      | Fired when a user initiates the signup process      | `{ "signupMethod": "EMAIL" }`                             |
| `SIGNUP_EDIT_CLICKED` | Fired when a user clicks edit during signup process | —                                                         |
| `SIGNUP_SUCCESS`      | Fired when a user successfully completes signup     | `{ "userId": "user_123", "signupMethod": "EMAIL" }`       |
| `SIGNUP_FAILED`       | Fired when signup API fails                         | `{ "errorCode": "USER_EXISTS", "signupMethod": "EMAIL" }` |

---

## VERIFY_PHONE

| Event Name               | Description                                | Properties Example |
| ------------------------ | ------------------------------------------ | ------------------ |
| `VERIFY_PHONE_PAGE_VIEW` | Fired when the verify phone page is viewed | —                  |

---

## VERIFY_EMAIL

| Event Name               | Description                                | Properties Example |
| ------------------------ | ------------------------------------------ | ------------------ |
| `VERIFY_EMAIL_PAGE_VIEW` | Fired when the verify email page is viewed | —                  |

---

_Yubi Markets Analytics • Auto-generated from source — do not edit manually_
