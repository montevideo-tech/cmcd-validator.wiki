This chart shows the parameters that each of the keys must comply. Not every key featured in the standard can be found in the following chart, as some of them don't have any specific parameters except from the header and the type. This is just meant as a summary of the table displayed on the standard to facilitate the reading. Any further information regarding this can be found in https://cdn.cta.tech/cta/media/media/resources/standards/pdfs/cta-5004-final.pdf.

![image](https://user-images.githubusercontent.com/124176760/218163942-27c5973d-0eb9-490e-8c83-6c5fb89493f1.png)

Another thing to take into consideration are the payload definitions for the JSON and the Header/Query Argument transmissions. Again, this is a summary of sections 3.1 and 3.2 of CTA-5004 to facilitate the reading and any further information regarding this can be found in CTA-5004.

### **Payload definition for JSON transmission:**

1. Key names are reserved. Custom key names MUST carry a hyphenated prefix.
2. All key names are case-sensitive.
3. Type Token encoded as JSON String
4. Type Decimal and Integer encoded as JSON Number
5. Type Boolean encoded as JSON Boolean
6. All keys are OPTIONAL.

### **Payload definition for Headers and Query Argument transmission**

1. All information in the payload MUST be represented as key = value pairs.
2. Key-value pairs MUST be separated by = (Unicode 0x3D), except if the type is Boolean. In this case, if the value is TRUE, omit the = and the value.
3. Successive key/value pairs MUST be delimited by a comma Unicode 0x2C
4. Key names are reserved. Custom key names MUST carry a hyphenated prefix.
5. For header transmission, the defined headers are:
> - CMCD-Request: keys whose values vary with each request.
> - CMCD-Object: keys whose values vary with the object being requested.
> - CMCD-Status: keys whose values do not vary with every request or object.
> - CMCD-Session: keys whose values are expected to be invariant over the life of the session.
6. All key names are case-sensitive
7. Type String require "" (Unicode 0x22). Double quotes and backslashes must be escaped by \ (Unicode 0x5C). Type Token does not require quoting.
8. All keys are optional.
9. For query argument, payload must be URLEncoded. Header MUST NOT be URLEncoded.

For both definitions, key-value pairs SHOULD be sequenced in alphabetical order of the key name in order to reduce the fingerprinting surface exposed by the player.