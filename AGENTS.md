# Mixmax

Add email to sequence calls the [Mixmax API](https://developer.mixmax.com/reference) at
`https://api.mixmax.com/v1` using each member's API token in the `X-API-Token` header.

## Sequence enrollment

Check the returned status even on a successful HTTP response. `duplicated` and `unsubscribed`
both mean the recipient wasn't added. Explain which condition prevented enrollment so the
member can decide what to do next.
