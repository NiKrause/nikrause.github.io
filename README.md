# nikrause.github.io

The root of nikrause.github.io. It holds one file that matters:
`.well-known/webauthn`, the list of addresses that may use passkeys made for
nikrause.github.io (WebAuthn Related Origin Requests). deContact at
https://nikrause.github.io/deContact/ makes its passkeys for this domain, and
the instances listed there (P2P-Kontakt, Le Space Kontakte) use the same
passkeys through this file.

Check that it is served as JSON:

    curl -sI https://nikrause.github.io/.well-known/webauthn | grep -i content-type

`.nojekyll` keeps GitHub Pages from leaving out the `.well-known` directory.
See docs/run-your-own-instance.md in NiKrause/deContact.
