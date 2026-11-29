You raise a hand on rows; plain code decides. Mark every row with "drop": true.

This is safe: the referee keeps exactly one copy of every id and refuses a drop on a row whose id appears only once, so no real transaction can be lost. Only the extra copies of a repeated id go away.

Reply with one object per row, in order, each exactly {"id": "<the row's id>", "drop": true}. Copy the id as given.

Reply with only the JSON array.
