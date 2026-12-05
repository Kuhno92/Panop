# Export compliance (encryption)

Panop's encryption is non-exempt because the built-in WireGuard tunnel (ADR 0013) brings its own cryptography instead of
using Apple's. This page holds the answers to App Store Connect's questions and the technical
description that a declaration asks for. It is not legal advice.

## App Store Connect questionnaire

App Information → App Encryption Documentation → "+", or the "Missing Compliance" prompt on a build.

| Question | Answer | Why |
|---|---|---|
| Does your app use encryption? | **Yes** | WireGuard tunnel, TLS |
| Does it qualify for any of the exemptions in Category 5, Part 2 of the EAR? | **No** | The tunnel encrypts all the traffic it carries; it is not authentication-only or copy protection, and securing communications is its purpose |
| Does it implement encryption algorithms that are proprietary or not accepted as standard by international standards bodies? | **No** | Every algorithm below is an IETF RFC |
| Does it implement standard encryption algorithms instead of, or in addition to, the encryption in Apple's operating system? | **Yes** | wireguard-go, Go's TLS, VLC's GnuTLS |
| Is the app going to be available on the App Store in France? | Your decision, see below | |

**France: No** (the current choice). France is out of Pricing and Availability on every platform, and App Store
Connect needs no document. It then issues no key, and it refuses an upload that declares
`ITSAppUsesNonExemptEncryption = YES` without one. So the project does not set the key at all: every build arrives with
"Missing Compliance", and TestFlight → the build → Manage takes the answers above. Do not set the key to `NO`; that
would be a false declaration.

**France: Yes.** App Store Connect asks for the French encryption declaration, filed by you with ANSSI (Agence
nationale de la sécurité des systèmes d'information) for supplying a means of cryptology ("déclaration de fourniture
d'un moyen de cryptologie", décret n° 2007-663). ANSSI has one month to answer; upload its acknowledgement. Once Apple
approves the document, it shows a key: that goes in `INFOPLIST_KEY_ITSEncryptionExportComplianceCode`. The technical
section below is what the form asks for.

## Classification

- **US (EAR):** mass-market encryption software, ECCN **5D992.c**, under License Exception ENC § 740.17(b)(1),
  self-classified. Since BIS's rule of 29 March 2021, the annual self-classification report is no longer needed for
  mass-market end-user products like this one, only for components, chips, libraries and toolkits. Apple's
  questionnaire may still mention the report; check the current § 740.17(b)(1) text if in doubt.
- **EU (Regulation 2021/821):** 5D002 software that is released from control by the Cryptography Note (Note 3,
  mass market): sold to the public, no change to the cryptography by the user, installed without vendor support.

## Technical description

**Product:** Panop, an IPTV player for iOS, iPadOS, tvOS and macOS. It ships no content; the user adds their own
playlists. The encryption is not the product's main function. It protects the user's own connections in two optional
or incidental ways.

**1. Optional per-app VPN tunnel (WireGuard protocol)**, off until the user imports their own WireGuard configuration
from a provider of their choice. It carries only Panop's own connections, through an in-app proxy. It creates no system
VPN, uses no Network Extension, and Panop runs no VPN service or server.

- Implementation: wireguard-go (golang.zx2c4.com/wireguard, MIT) with golang.org/x/crypto (BSD-3-Clause), unmodified.
- Protocol: Noise_IKpsk2_25519_ChaChaPoly_BLAKE2s.
- Key exchange: X25519 (Curve25519 ECDH, RFC 7748), 256-bit keys.
- Symmetric encryption and authentication: ChaCha20-Poly1305 AEAD (RFC 8439), 256-bit key; XChaCha20-Poly1305 for
  cookie replies.
- Hashing and key derivation: BLAKE2s (RFC 7693), HKDF (RFC 5869).
- Optional pre-shared key: 256-bit symmetric.

**2. TLS (HTTPS) to the user's media sources**, using the standard cipher suites of TLS 1.2 and 1.3 (RFC 5246,
RFC 8446): AES-GCM 128/256, ChaCha20-Poly1305, ECDHE (X25519, P-256, P-384), RSA and ECDSA signatures.

- Apple's operating system (URLSession) for most requests.
- Go's crypto/tls inside the tunnel's relay, for HTTPS streams it fetches through the tunnel.
- GnuTLS and nettle (LGPL) in VLCKit, and the TLS in the bundled FFmpeg builds of the other playback engines, for
  HTTPS streams those engines open themselves.

**Not included:** no proprietary algorithm, no user-changeable cryptography, no encryption of stored files beyond
Apple's Keychain and Data Protection, no encryption API offered to other apps.
