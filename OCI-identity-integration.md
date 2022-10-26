## [Deprecated: IDCS](https://docs.oracle.com/en/cloud/paas/blockchain-cloud/restoci/Authentication.html)
1. In IDCS main page, go into menu item `Oracle Cloud Services`
2. There is not a service searchable with keyword `blockchain`, the service naming convention is `${name of your OBP instance}_${OBP shoft 32 digit id, not ocid}`
   - An Example: *founder-wqm2fdsn3rnzsasnujhyvcrpk566ltwa*
3. Go to tab `Application Roles`, find list item `REST_CLIENT`, expanding the menu of it.
4. `Assign Users` | `Assign Groups` to grant access to those
5. Chill! Now you can use OBP Restful API with new granted identity 