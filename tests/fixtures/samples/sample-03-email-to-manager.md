---
type: email
audience: manager
purpose: inform
formality: casual-professional
length: short
---
Quick heads-up on the migration. We're about a week behind where I wanted to be, mostly because
the old data was messier than the sample I tested against — a chunk of rows have null timestamps
that break the import.

I've written a cleanup step for those. It works, but it's slow, so I'm going to run it overnight
rather than block the pipeline during the day.

Realistic date is now the 12th, not the 5th. Nothing else has slipped.
