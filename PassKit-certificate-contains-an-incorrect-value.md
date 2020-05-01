# Summary
This error occurs when the content of the Pass Kit certificate doesn't match with Apple's requirements.

It took a while for me to get to the bottom of it, but with the help of a user, we managed to figure it out.

## Error

One of the values with the cert must match the pass type identifier value. It's a value stored with the OID of 1.2.840.113635.100.6.1.16.

## Cause

When you are generating the CSR for the Pass Kit certificate, if you enter a value into the Common Name field, it seems to get copied across into the pass itself. If this value is no the pass type identifier or left blank, it seems to cause problems. 

## Fix

Generate a new CSR, leaving the common name field blank. I think that will do it.
