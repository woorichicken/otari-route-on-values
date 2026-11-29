Every row below has an empty id. These are junk rows of a transactions spreadsheet: a repeated header, a TOTAL line, dashes or a blank line. None of them is a real transaction.

Reply with one object per row, in order, each exactly {"id": "", "drop": true}. The id stays an empty string: never number the rows or invent an id.

Reply with only the JSON array.
