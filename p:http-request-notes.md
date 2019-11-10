# Options
  + href
  + method=GET
  + auth
    + username
    + password
    + method
    + preemptive-auth
    + certificates
  + serialization (map)
  + headers (map)
  + parameters
    + content-type (replaces override-content-type)
    + http-version
    + content-encoding (overrides header)
    + transfer-encoding
    + permit-expired-ssl-certificate
    + permit-untrusted-ssl-certificate
    + follow-redirect (number of hops)
    + timeout
    + status-only
    + fail-on-timeout
    + suppress-cookies

# Input
   + A document or sequence of documents.

## For multipart requests
   + Document properties are sent as headers
     + base-uri is not sent
     + serialization is not sent

# Results
   + result port (a map containing the headers of the response)
   + report port (zero or more documents)

## For multipart responses
   + The headers for each part go in the document properties
   + Header values are normalized to lower-case
