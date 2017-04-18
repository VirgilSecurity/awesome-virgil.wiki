#Virgil Entities

- [Action id](#action-id)
- [Authenticated Decryption](#authenticated-decryption)
- [Authenticated Encryption](#authenticated-encryption)
- [Authentication](#authentication)
- [Card id](#card-id)
- [Ciphertext](#ciphertext)
- [Command Line Interface (CLI)](#command-line-interface-cli)
- [Confirmation code](#confirmation-code)
- [Confirmed Identity](#confirmed-identity)
- [Count to live](#count-to-live)
- [Crypto Library](#crypto-library)
- [Custom Identity](#custom-identity)
- [Data Integrity](#data-integrity)
- [Decryption Algorithm](#decryption-algorithm)
- [Decryption Key](#decryption-key)
- [Encrypted Communication](#encrypted-communication)
- [Encrypted Storage](#encrypted-storage)
- [Encrypting for Multiple Recipients](#encrypting-for-multiple-recipients)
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

## Authenticated Decryption

The process of taking data that is already both encrypted and signed, and then decrypting and verifying the data. A recipient uses their Virgil Key to decrypt the data, which is followed by using the Sender’s Virgil Card to verify the integrity of the data. 

## Authenticated Encryption

The process of encrypting and then signing data using the Sender’s Virgil Key and the Recipient’s Virgil Card. In order to do this, the Sender’s Virgil Key must be loaded from the appropriate storage, then the Recipient’s Virgil Card must be searched for, followed by preparation of the data for transmission, which is finally signed and encrypted before being sent. 

## Authentication

The process of utilizing cryptographic Digital Signatures to prove the integrity and origin of data. By using a Virgil Key to sign data before transmission, a recipient is able to determine exactly who sent the message and if any part of the message was tampered with.

## Card ID	

A unique identifier of a Virgil Card. It is used for every operation with Virgil Cards.

## Ciphertext 

Applying an encryption algorithm (or cipher) to some plaintext results in the creation of a Ciphertext. The Ciphertext is encoded information that contains an encrypted form of the plaintext, but is unreadable to any human or computer without the proper Decryption Algorithm, which is based on a private key.

## Command Line Interface (CLI)

A program and command line tool for utilizing Virgil Services. The CLI can be used for a variety of actions on Virgil Services including, generating keys, retrieving keys, key search, key revocation, data encryption and decryption, data signature and verification, etc. The CLI is available for both Mac OS and Linux platforms.
	
## Confirmation Code	

A code used to confirm ownership of a global identifier, such as an email or phone number.	

## Confirmed Identity	

An identity which has passed both `verify` and `confirm` actions by the Identity service.
	
## Count to Live	

This parameter is used to restrict the number of confirmation token usages (maximum value is 100). The `count_to_live` default value is 1.	

## Crypto Library

A library of API function calls and cryptographic algorithms, used by developers to implement cryptography into their software. Virgil consists of an open-source encryption library, which implements Cryptographic Message Syntax (CMS) and Elliptic Curve Integrated Encryption Scheme (ECIES) (including RSA schema), a Key Management API, and a cloud-based Key Management Service (Virgil Keys).

## Custom Identity	

A type of Identity which is validated using a concatenated type and value of the Identity, signed by the application's private key. 

## Data Integrity

The ability to ensure and maintain that some data has a known sender (one who cannot deny having sent the data) and has not been altered over its life-cycle. Data integrity is meant to safeguard data from any unintended changes to it as a result of storage, processing, transmission, malicious intent, or human error. Proper data integrity measures ensure that the data is accurate, consistent, and has a verifiable origin. It is vital to any system that sends or receives data, where privacy is concerned.

## Decryption Algorithm

Virgil utilizes state of the art decryption algorithms to ensure that the private key, and therefore the decryption process, cannot be derived from the public key used to encrypt the data in the first place. The decryption algorithm works in concert with the unique and unpredictable decryption key to change retrieve the plaintext from some ciphertext that was encrypted with the appropriate encryption algorithm and key.

## Decryption Key

A private cryptographic key that is used to turn related ciphertext into plaintext. The decryption key serves as a parameter for the cryptographic algorithm used in decrypting some data. Decryption keys are easy to keep secret and secure. It’s also easy to change or revoke a key should it become compromised.

## Encrypted Communication

When two parties desire to communicate without some third-party knowing. This communication must not be able to be read or understood by any unauthorized party, leading to the need to use a cipher and/or code. Encrypted communication can be achieved through cryptographic means, which require the use of information based keys to encrypt and later decrypt some message.

## Encrypted Storage

The storage of data that is technically out in the open for anyone to access but unable to be read or understood by anyone except the holders of the appropriate cryptographic keys. Encryption must be end-to-end for any data to be stored safely.

## Encrypting for Multiple Recipients

Encryption requires the Virgil Card of the recipient, so that only the recipient’s Virgil Key can decrypt the message. For multiple recipients, the sender must have the Virgil Card of every recipient they intend to send a message to. The sender can find Virgil Cards for each recipient using Virgil Services, which she can then use to encrypt a message for each recipient, that can only be decrypted on an individual basis. 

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