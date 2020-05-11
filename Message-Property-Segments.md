## Segments

The Segments property is an array of segments of the Path component of the URI stripped of any
possible matrix parameters. Each segment is percent-decoded. If a segment contains matrix
parameters, they are parsed and placed [MatrixParameters](Message-Property-MatrixParameters) property. This property is only
provided for request messages.

