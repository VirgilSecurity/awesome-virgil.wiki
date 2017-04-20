#Virgil Entities

- [Action ID](#action-id)
- [Authenticated Decryption](#authenticated-decryption)
- [Authenticated Encryption](#authenticated-encryption)
- [Authentication](#authentication)
- [Card ID](#card-id)
- [Ciphertext](#ciphertext)
- [Command Line Interface (CLI)](#command-line-interface-cli)
- [Confirmation Code](#confirmation-code)
- [Confirmed Identity](#confirmed-identity)
- [Count to Live](#count-to-live)
- [Crypto Library](#crypto-library)
- [Custom Identity](#custom-identity)
- [Data Integrity](#data-integrity)
- [Decryption Algorithm](#decryption-algorithm)
- [Decryption Key](#decryption-key)
- [Encrypted Communication](#encrypted-communication)
- [Encrypted Storage](#encrypted-storage)
- [Encrypting for Multiple Recipients](#encrypting-for-multiple-recipients)
- [Encryption Algorithm](#encryption-algorithm)
- [Encryption Key](#encryption-key)
- [Global Virgil Card](#global-virgil-card)
- [Hash](#hash)
- [Key Storage](#key-storage)
- [Passwordless Authentication](#password-less-authentication)
- [PBKDF Function](#pbkdf-function)
- [Plaintext](#plain-text)
- [Private Key](#private-key)
- [Private Key password](#private-key-password)
- [Private Virgil Card](#private-virgil-card)
- [Public Key](#public-key)
- [Public Key ID](#public-key-id)
- [Recipient's Identifier](#recipients-identifier)
- [Salt](#salt)
- [SDK (Software Development Kit)](#sdk-software-development-kit)
- [SDK Initialization](#sdk-initialization)
- [Signature](#signature)
- [Time to Live](#time-to-live)
- [Unconfirmed Identity](#unconfirmed-identity)
- [Validation Token](#validation-token)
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

Encryption requires the Virgil Card of the recipient, so that only the recipient’s Virgil Key can decrypt the message. For multiple recipients, the sender must have the Virgil Card of every recipient they intend to send a message to. The sender can find Virgil Cards for each recipient using Virgil Services, which they can then use to encrypt a message for each recipient, that can only be decrypted on an individual basis. 

## Encryption Algorithm

The way in which plaintext is turned to ciphertext, or any kind of data is changed to a format that cannot be read with the proper Decryption Key and Decryption Algorithm. An encryption algorithm should be designed so that the ciphertext yields no information about the original plaintext. Virgil’s encryption framework (ISO 18033-2, SECG SEC1) is secure against Chosen-Ciphertext Attacks, which attempt to decipher encrypted data by trying many different decryption algorithms and reading their plaintext output.

## Encryption Key
	
A random string of data that is used to turn plaintext into ciphertext, or scramble information and make it unreadable to anyone without the proper decryption key and algorithm. The key acts as a parameter for the encryption algorithm used, and determines its output. Virgil uses state of the art cryptographic functions to generate, derive, and exchange keys that are unpredictable, unique, and long enough to withstand even the most powerful attacks. 


## Global Virgil Card	

A Virgil Card is the primary entity of the Public Keys Service, it includes information about the user and their public key. The Virgil Card identifies a user by one of their available types, such as an email, a phone number, etc. Global Cards are created with the validation token received after verification through Virgil Identity Service. Any developer with a Virgil account can create a global Virgil Card. Virgil Identity Service ensures the user that the account, with a particular email, has been verified and that the email owner is also the Identity owner.	

## Hash	

A mathematical algorithm that maps data of arbitrary size to a bit string of a fixed size. [Read more](https://en.wikipedia.org/wiki/Cryptographic_hash_function)

## Key Storage

Virgil empowers developers with the ability to specify and maintain their own key storage, while also offering secure key storage in the cloud, through Virgil Key Services. Virgil Security maintains separate Key Services for Private and Public Keys, while also providing the tools needed to secure private keys locally. 


## Passwordless Authentication

The ability to log into applications or systems without the need for a password, by using Virgil Services to generate encrypted challenges and responses that can only be passed with the appropriate cryptographic keys. When an app receives permission to authorize users with a Virgil account, it can request authorization from Virgil Security when a user wants to log in without a password. Virgil verifies whether the app is trusted and receives user’s private key for further access to the system. If the key is correct, Virgil authenticates the user and returns an authorization code to the app. The app then receives an authentication token which allows for a unique and secure data transmission of the the rest of the user details required to grant access into the application. This allows authorized users to access the application without a password, while maintaining a higher standard of security. 


## PBKDF Function	

A mechanism that produces a set of keys from keying material and some optional parameters. [Read more](https://en.wikipedia.org/wiki/Key_derivation_function)

## Plaintext

Unencrypted data or text. This also refers to encrypted data that has already been decrypted. Plaintext can be read and understood without any kind of cipher or decryption key, has no special formatting, and is not tagged for any kind of security measure. 

## Private Key	

A cryptographic key used to decrypt and sign data. Private Keys are generated with an associated Public Key. Anyone holding the Private Key is assumed to be the authorized owner, and therefore should be carefully guarded. Private keys should never be stored verbatim or in plain text on a local computer. If you need to store a private key, you should use a secure key container, which will depend on your platform of choice. You also can use Virgil Keys Service to store and synchronize private keys. This will allow you to easily synchronize private keys between clients’ devices and their applications.	

## Private Key Password	

A password set for a private key adds an additional security stage and prevents any data leakage after the private key has been compromised. It is optional but highly recommended to set a private key password.	

## Private Virgil Card	

A Virgil Card is the main entity of the Public Keys Service, it includes the information about the user and their public key. The Virgil Card identifies the user by one of their available types, such as an email or a phone number. Private Cards are created when a developer is using their own service for verification instead of the Virgil Identity Service. It is also used when developers want to avoid verification completely. In this case, a validation token is generated using the app’s Private Key created on our Developer portal.	

## Public Key	

A cryptographic key that can be obtained by anyone and used to encrypt data that can only be decrypted by its associated Private Key. A Public Key cannot be used to create a secure digital signature, but it can be used to verify the digital signature of any data signed with its matching Private Key. The Public Key is generated at the same time as its associated Private Key and cannot be used to derive said Private Key. 

## Public Key ID	

A unique identifier of some public key. It is used for every operation with public keys.	

## Recipient's Identifier	

An Identifier of a recipient's Virgil Card.	

## Salt	

Random data that is used as additional input for a hash function. [Read more](https://en.wikipedia.org/wiki/Salt_(cryptography))

## SDK (software Development Kit)

A set of software tools that empowers developers with the ability to create apps for a wide variety of different platforms using Virgil Security features. The Virgil SDK is required to to implement Virgil functions and therefore cryptographic security into their application. The Virgil SDK supports many platforms with a comprehensive set of main classes, methods, functions, and more. 

## SDK Initialization

After creating a token for your application on the Virgil Development Portal, which will allow you to initialize the Virgil SDK on the client side of your application. 

## Signature	

Cryptographic digital signatures use public key algorithms to provide data integrity. When you sign the data with a digital signature, someone else can verify the signature, prove that the data originated from you, and prove that the data was not altered after you had signed it.
	
## Time to Live	

This parameter is used to limit the lifetime of a confirmation token in seconds (maximum value is 60 * 60 * 24 * 365 = 1 year). Default `time_to_live` value is 3600.	

## Unconfirmed Identity	

An identity which hasn't passed the verify and confirm actions by the Identity service.	
	
## Validation Token	

A validation token is used to prevent unauthorized card registration. The Validation Token is generated based on the Application's Private Key and Client Identity. The global Validation Token is used for creating global Cards. The global Validation Token can be obtained only by checking the ownership of the Identity on the Virgil Identity Service. The private Validation Token is used for creating Private Cards. The private Validation Token can be generated on the developer’s side, using their own service for verification, instead of the Virgil Identity Service. Developers can also completely avoid verification, by generating a validation token using the app’s Private Key created on our Developer portal.	

## Virgil Card	

A Virgil Card is the primary entity of the Public Keys Service, it includes information about the user and their public key. The Virgil Card identifies the user by one of their available types, such as an email or a phone number. The Virgil Card can be either global or private. The difference being whether Virgil Services takes part in the Identity verification or not.		