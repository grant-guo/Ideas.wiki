`Try(row.getInt(index)) match {`
    `case Success(value) => ...`
    `case Failure(exception) => ...`
`}`

or 

`if(row.isNullAt(index)) {`
    `...`
`} else {`
    `...`
`}`

The second approach is much better than the first in terms of performance