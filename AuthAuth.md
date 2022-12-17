# Authorization and Authentication

In earlier prototypes I tended to spend an inordinate amount on time on this design topic. The basic patterns are well-known:

- Define roles
- Define groups of roles
- Decide on a level of security for user identification (password, 2FA, IP checking, etc.)
- Decide on rules for user identification (require strong passwords, password refreshes, etc.)
- Choose 3rd-party tooling, if any (login using Google, Apple, etc.)
- Lock down anything regarding personal/private information very tightly (encryption, separation)

Here is a diagram showing a flow for [proposed user authorization sequencing]:(https://raw.githubusercontent.com/genuinemerit/saskan-wiki/master/SaskanWiki/DesignNotebook/user_auth_seq.svg)
