---
type: review
audience: teammate
purpose: explain
formality: casual-professional
length: short
---
This mostly looks good, but the retry loop worries me. Right now it retries on any exception,
including the ones that will never succeed — a bad request is going to hang around for five
attempts before it gives up, and the caller waits the whole time.

Can we narrow it to timeouts and 5xx? Everything else should fail fast.

Small thing: the variable is called `data` in three different scopes and means something
different each time. Rename them and I'll approve.
