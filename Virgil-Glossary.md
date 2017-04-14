#Virgil Entities

- [Action id](#action-id)
- [Card id](#card-id)
- [Confirmation code](#confirmation-code)
- [Confirmed Identity](#confirmed-identity)
- [Count to live](#count-to-live)
- [Custom Identity](#custom-identity)
- [Global Virgil Card](#global-virgil-card)
- [Hash](#hash)
- [PBKDF function](#pbkdf-function)
- [Private key](#private-key)
- [Private key password](#private-key-password)
- [Private Virgil Card](#private-virgil-card)
- [Public Key](#public-key)
- [Public key id](#public-key-id)
- [Recipient's identifier](#recipients-identifier)
- [Salt](#salt)
- [Signature](#signature)
- [Time to live](#time-to-live)
- [Unconfirmed Identity](#unconfirmed-identity)
- [Validation token](#validation-token)
- [Virgil Card](#virgil-card)

## Action ID	

An ID used to compare a confirmation code with a related validation action.	

## Card ID	

A unique identifier of a Virgil Card. It is used for every operation with Virgil Cards.
	
## Confirmation Code	

A code used to confirm ownership of a global identifier, such as an email or phone number.	

## Confirmed Identity	

An identity which has passed both `verify` and `confirm` actions by the Identity service.
	
## Count to Live	

This parameter is used to restrict the number of confirmation token usages (maximum value is 100). The `count_to_live` default value is 1.	

## Custom Identity	

A type of Identity which is validated using a concatenated type and value of the Identity, signed by the application's private key. 

## Global Virgil Card	

A Virgil Card is the primary entity of the Public Keys Service, it includes information about the user and their public key. The Virgil Card identifies a user by one of their available types, such as an email, a phone number, etc. Global Cards are created with the validation token received after verification through Virgil Identity Service. Any developer with a Virgil account can create a global Virgil Card. Virgil Identity Service ensures the user that the account, with a particular email, has been verified and that the email owner is also the Identity owner.	

## Hash	

A mathematical algorithm that maps data of arbitrary size to a bit string of a fixed size. [Read more](https://en.wikipedia.org/wiki/Cryptographic_hash_function)

## PBKDF Function	

A mechanism that produces a set of keys from keying material and some optional parameters. [Read more](https://en.wikipedia.org/wiki/Key_derivation_function)

## Private Key	

Private keys should never be stored verbatim or in plain text on a local computer. If you need to store a private key, you should use a secure key container, which will depend on your platform of choice. You also can use the Virgil Keys Service to store and synchronize private keys. This will allow you to easily synchronize private keys between clients’ devices and their applications.	

## Private Key Password	

A password set for a private key adds an additional security stage and prevents any data leakage after the private key has been compromised. It is optional but highly recommended to set a private key password.	

## Private Virgil Card	

A Virgil Card is the main entity of the Public Keys Service, it includes the information about the user and their public key. The Virgil Card identifies the user by one of their available types, such as an email or a phone number. Private Cards are created when a developer is using their own service for verification instead of the Virgil Identity Service. It is also used when developers want to avoid verification completely. In this case, a validation token is generated using the app’s Private Key created on our Developer portal.	

## Public Key	

A Public Key is an entity that is implicitly created by using the `POST /virgil-card` endpoint. A Public Key entity contains a list of associated Virgil Cards entities.	

## Public Key ID	

A unique identifier of some public key. It is used for every operation with public keys.	

## Recipient's Identifier	

An Identifier of a recipient's Virgil Card.	

## Salt	

Random data that is used as additional input for a hash function. [Read more](https://en.wikipedia.org/wiki/Salt_(cryptography))

## Signature	

Cryptographic digital signatures use public key algorithms to provide data integrity. When you sign the data with a digital signature, someone else can verify the signature, prove that the data originated from you, and prove that the data was not altered after you had signed it.
	
## Time to Live	

This parameter is used to limit the lifetime of a confirmation token in seconds (maximum value is 60 * 60 * 24 * 365 = 1 year). Default `time_to_live` value is 3600.	

## Unconfirmed Identity	

An identity which hasn't passed the verify and confirm actions by the Identity service.	
	
## Validation token	

A validation token is used to prevent unauthorized card registration. The validation token is generated based on the Application's Private Key and Client Identity. The global ValidationToken is used for creating global Cards. The global ValidationToken can be obtained only by checking the ownership of the Identity on the Virgil Identity Service. The private ValidationToken is used for creating Private Cards. The private ValidationToken can be generated on the developer’s side, using their own service for verification, instead of the Virgil Identity Service. Developers can also completely avoid verification, by generating a validation token using the app’s Private Key created on our Developer portal.	

## Virgil Card	

A Virgil Card is the primary entity of the Public Keys Service, it includes information about the user and their public key. The Virgil Card identifies the user by one of their available types, such as an email or a phone number. The Virgil Card can be either global or private. The difference being whether Virgil Services takes part in the Identity verification or not.		