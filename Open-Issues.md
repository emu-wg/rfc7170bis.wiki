The main unknown is the calculation of the EMSK field in Crypto-Binding.  I believe that everyone agrees on the MSK calculation.

Another question is the interoperability.  If implementations change their behavior, and are no longer compatible with shipping code, which is an issue.  We either need to choose compatibility, and update the draft to describe compatible behavior, _or_ choose a "secure / correct" derivation, which may result in TEAPv2.

## Derivations

RFC7170 define the following derivation:

```
S-IMCK[0] = session_key_seed
For j = 1 to n-1 do
  IMCK[j] = the first 60 octets of TLS-PRF(S-IMCK[j-1],
                                           "Inner Methods Compound Keys",
                                           IMSK[j])
  S-IMCK[j] = first 40 octets of IMCK[j]
  CMK[j] = last 20 octets of IMCK[j]
```

And the compound MAC is defined as:

```
CMK = CMK[j]
Compound-MAC = MAC( CMK, BUFFER )
```

The remainder of the text describes how to calculate the `Compound-MAC`, depending on whether or not the inner method derived `EMSK`, `MSK`, or no keys.  The text is ambiguous and confusing:

```
If the ith inner method does not generate an EMSK or MSK, then IMSKi is set to zero (e.g., MSKi = 32 octets of 0x00s).
```

The text uses `i` instead of `j`, and does not define `IMSKi` or `MSKi`.  7170bis uses more consistent text.

There are two possible interpretations of this text.

One interpretation is that there must be two simultaneous tracks deriving `S-IMCK`, one based on `MSK`, and the other based on `EMSK`.  After each round of authentication, one value of `S-IMCK` is chosen, depending on whether or not `MSK` or `EMSK` was derived by the inner method.

The other interpretation is that there is only one track of `S-IMCK`.  After each round of authentication, its value is updated depending on whether or not `MSK` or `EMSK` was derived by the inner method.

These two interpretations result in identical calculations when there is only one inner method.  They also result in identical calculations when there are two inner methods, but the both inner methods derive `EMSK`, or when both inner methods derive `MSK`.

The two interpretations result in different derivations when one of the inner methods derives only MSK, or only EMSK.

### Two Simultaneous tracks

We derive _two_ simultaneous tracks of `S-IMCK`, one based solely on `MSK`, and another based solely on `EMSK`.  We will call these `S-IMCK_MSK` and `S-IMCK_EMSK` respectively.

At each stage we determine a final `S-IMCK[j]`, by choosing either `S-IMCK_EMSK[j]` if the inner method has defined `EMSK`.  Otherwise we choose `S_IMCK_MSK[j]` if the inner method has defined `MSK`, otherwise we choose `S-IMCK[j]=0`.

That is:

```
S-IMCK_MSK[0] = S-IMCK_EMSK[0] = session_key_seed
For j = 1 to n-1 do
  if MSK
    IMCK_MSK[j] = the first 60 octets of TLS-PRF(S-IMCK_MSK[j-1],
                                                 "Inner Methods Compound Keys",
                                                  IMSK_MSK[j])
  else
    IMCK_MSK[j] = IMCK_MSK[j - 1]

  if EMSK
    IMCK_EMSK[j] = the first 60 octets of TLS-PRF(S-IMCK_EMSK[j-1],
                                                 "Inner Methods Compound Keys",
                                                 IMSK_EMSK[j])
  else
    IMCK_EMSK[j] = IMCK_EMSK[j - 1]

  S-IMCK_MSK[j] = first 40 octets of IMCK_MSK[j]
  CMK_MSK[j] = last 20 octets of IMCK_MSK[j]

  S-IMCK_EMSK[j] = first 40 octets of IMCK_EMSK[j]
  CMK_EMSK[j] = last 20 octets of IMCK_EMSK[j]

  if EMSK
    IMCK = IMCK_EMSK[j]
  else if MSK
    IMCK = IMCK_MSK[j]
  else
    IMCK = 0

  S-IMCK_MSK[j] = first 40 octets of IMCK_MSK[j]
  CMK_MSK[j] = last 20 octets of IMCK_MSK[j]
```


### One track

We derive _one_ track of `S-IMCK`.  At each stage we calculate a final `S-IMCK[j]`, and then use that one value as the input to the next stage when calculating `IMCK_MSK[j]` and `IMCK_EMSK[j]`.



7170bis adds the following text to clarify this issue.

```
In practice, the requirement to use either MSK or EMSK means that an
implement MUST track two independent derivations of IMCK\[j], one which
depends on the MSK, and another which depends on EMSK.  That is, we
have both values derived from MSK:

~~~~
   IMSK_MSK[j]
   S-IMCK_MSK[j]
   CMK_MSK[j]
~~~~

and then also values derived from EMSK:

~~~~
   IMSK_EMSK[j]
   S-IMCK_EMSK[j]
   CMK_EMSK[j]
~~~~

At the conclusion of a successfully exchange of Crypto-Binding TLVs, a
single S-IMCK\[j] is selected based on which Compound MAC value was
included in the Crypto-Binding TLV from the client. If EMSK Compound
MAC was included, S-IMCK\[j] is taken from S-IMCK_EMSK\[j].  Otherwise,
S-IMCK\[j] is taken from S-IMCK_MSK\[j].
```

## Implementations

### MSFT Supplicant

Does not export EMSK for EAP-TLS/EAP-MSCHAPv2.  Instead, "all zero" case is used.

Does not send Crypto-Binding with EMSK.  So the server can verify the MSK field, no matter what the server does for the EMSK calculations.

When the server calculates its own Crypto-Binding, it sends it with the MSK field.  The supplicant verifies this, and is interoperable with servers.

When the server calculates its own Crypto-Binding, and doesn't include the EMSK field, (i.e. Crypto-Binding TLV `flags` field is `1`) then all implementations are believed to be compatible.

When the server calculates its own Crypto-Binding, and includes the EMSK field, (i.e. Crypto-Binding TLV `flags` field is `3`) it's not clear what MSFT does:

* ignore the EMSK field?
* validate the EMSK field?

### wpa_supplicant

#### Current code

* Run the inner method
* If EMSK exists
  * `S_IMCK[j]` is derived from `EMSK` and `S_IMCK[j -1]`
* else if MSK exists
  * `S_IMCK_MSK[j]` is derived from `MSK` and `S_IMCK[j -1]`
* else `S_IMCK[j]=0`


#### FreeRADIUS Compatibility

* Run the inner method
* If EMSK exists
  * `S_IMCK_EMSK[j]` is derived from `EMSK` and `S_IMCK_EMSK[j -1]`
* else
   * `S_IMCK_EMSK[j] = `S_IMCK_EMSK[j - 1]`

* if MSK exists
  * `S_IMCK_MSK[j]` is derived from `MSK` and `S_IMCK_MSK[j -1]`
* else
  * `S_IMCK_MSK[j] = `S_IMCK_MSK[j - 1]`
 
* if EMSK exists
  * `S_IMCK[j] = S_IMCK_EMSK[j]`
* else if MSK exists
  * `S_IMCK[j] = S_IMCK_MSK[j]`
 else `S_IMCK[j]=0`


Has a compatibility flag

```
phase1="teap_compat=freeradius,..."
```

Which the source notes as:

```
EAP-TEAP: FreeRADIUS compatibility: use S-IMCK_MSK[j-1] and S-IMCK_EMSK[j-1] based on MSK/EMSK derivations instead of a single selected S-IMCK[j-1]"
```

When this flag is set, the `IMCK` calculation is derived from `EMSK` if it exists, otherwise it is derived from `MSK`.

### FreeRADIUS

* Run the inner method
* If EMSK exists
  * `S_IMCK_EMSK[j]` is derived from `EMSK` and `S_IMCK_EMSK[j -1]`
* else
   * `S_IMCK_EMSK[j] = `S_IMCK_EMSK[j - 1]`

* if MSK exists
  * `S_IMCK_MSK[j]` is derived from `MSK` and `S_IMCK_MSK[j -1]`
* else
  * `S_IMCK_MSK[j] = `S_IMCK_MSK[j - 1]`
 
* if EMSK exists
  * `S_IMCK[j] = S_IMCK_EMSK[j]`
* else if MSK exists
  * `S_IMCK[j] = S_IMCK_MSK[j]`
 else `S_IMCK[j]=0`


Tracks MSK and EMSK derivations in internal data structures which are initialized to zero.  Due to lack of clarity in RFC7170, is an inner method does not derive MSK or EMSK, then the values are left alone.  Otherwise, the values are updated as per RFC7170 from the MSK / EMSK of the inner method.

This means that for inner methods which do not derive EMSK, `S-IMCK_EMSK[j] = S-IMCK_EMSK[j-1]`.

The code tracks both `S-IMCK_MSK` and `S-IMCK_EMSK`.  At each stage, the Crypto-Binding TLV is generated.
* If the current inner method generates an EMSK, then the Crypto-Binding TLV contains EMSK.
  * And the `IMCK` calculations use EMSK
* If the current inner method generates an MSK, then the Crypto-Binding TLV contains MSK.
  * The `IMCK` calculations use MSK only if there is no EMSK
* otherwise no MSK or EMSK are generated.  The "all zeros" case is used for `IMCK`.

The final Crypto-Binding includes EMSK (or not), depending on the output of the last inner method.
