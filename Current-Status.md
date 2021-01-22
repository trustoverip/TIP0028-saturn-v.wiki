# Wave 1 (in progress)
* Validation against Aries Protocol Test Suite for AIP 1.0
* [AIP 1.0 (RFC 302)](https://github.com/hyperledger/aries-rfcs/tree/master/concepts/0302-aries-interop-profile):
  * DIDComm (did:sov)
  * Connection
  * Credentials
  * Proofs
* Receiving ephemeral proofs using the [service decorator](https://github.com/hyperledger/aries-rfcs/tree/master/features/0056-service-decorator)
  * Needed for VC-Authn-OIDC (used by BC.gov)
* Receiving [DIDComm with message types defined as https](https://github.com/hyperledger/aries-rfcs/tree/master/features/0348-transition-msg-type-to-https)

# Wave 2 (planning)
* Aries Interop Profile 2.0
  * Out-of-band protocol
    * Ephemeral proofs: send / receive
  * Sending and receiving [DIDComm with message types defined as https](https://github.com/hyperledger/aries-rfcs/tree/master/features/0348-transition-msg-type-to-https)
* New MIME Types
* Validation against both Aries Protocol Test Suite and Aries Agent Test Harness* 