# Your Account and Identity

How you sign in to Cross-Com servers without a password, and how to keep your accounts when you change PC.

## Your identity

The first time it runs, the launcher makes your **identity**: a key it keeps on your PC, in `%APPDATA%\Cross-Com\identity.key`. On Windows the file is encrypted for your Windows user, so another user of the same PC can't read it.

Your identity is what signs you in. There's no password to choose, remember or type.

You see its short form in two places: under your name at the top of the Play screen (**ID ABCD-EFGH**), and in **Settings › Identity**.

> [!WARNING]
> **Whoever has your identity can sign in as you**, on every server where it has an account. Never post it, and only paste it on PCs you play on.

## Your accounts

An account belongs to one server. Your identity can have one on each server you play on, with the same name or a different one.

- **Making one:** in the setup, or in **Settings › Server** when you switch to a server where you have none yet, you choose the **Name** other players see. Names use letters, digits, `-`, `_` and `.`, up to 32 characters. Some servers also ask for a **Sign-up code** their host gives out.
- **Signing in:** each time you set up or switch to a server, the launcher asks it whether your identity has an account there. If it does, you're signed in with nothing to type (*"Your identity already has this account on the server"*).
- **Starting the game:** the server gives the launcher a sign-in token for the game, which the launcher writes into the game's `crosscom.toml`. The game signs in with that token.

Your progression, stats and friends are kept by the server, for the account you have there. Another server knows nothing of them. On the community test network, accounts and stats may be reset between test builds.

## What a server sees

When you make an account, the launcher sends the server your chosen name and your identity's **global id** (its public half), with a signature. Each time you sign in, it sends a signature made for that one server at that moment.

So:

- your identity itself **never leaves your PC**;
- what one server receives is no use for signing in as you anywhere else;
- everything is sent over HTTPS. Only a server on your own network or VPN that has no HTTPS is asked without it.

## Playing from another PC

1. On the PC you play on now, open **Settings › Identity** and press **Copy** (under **Move it to another PC**).
2. Get that text to the other PC privately (a USB stick, or a message to yourself). It starts with `cross-com-identity:v1:`.
3. On the other PC, run the launcher. Open **Settings › Identity**, paste the text into **Use an identity from another PC**, and press **Use**.
4. If that PC already had an identity of its own, the launcher asks first: **Replace it** or **Keep mine**. The one it replaces is kept in the launcher's folder.
5. Set up (or carry on with the setup). On the account step, the launcher finds your account and shows **Signed in as** your name.

If the other PC was already set up, using the identity signs the game in to its account on the server set up there straight away.

You can do step 3 before the setup: **Settings** opens while the setup is still showing.

## Backing up your identity

A copy kept somewhere safe (a password manager is a good place) keeps your accounts if this PC is lost or Windows is reinstalled. To make one, use **Settings › Identity › Copy**, as above, and paste it where you keep it.

Copying `identity.key` itself is no use on another PC or another Windows user, because it's encrypted for this Windows user. Use **Copy** instead.

## Going back to an earlier identity

When **Use** replaces an identity, the old one is kept beside it in `%APPDATA%\Cross-Com` as `identity.ABCD-EFGH.key` (its short form). To go back to it, you need its copied text: if you still have it, paste it into **Use an identity from another PC**. Otherwise, close the launcher, rename `identity.key` to something else, and rename the kept file to `identity.key`.

## If you lose your identity

There's no password reset: without your identity, or a copy of it, the launcher can't sign in to your accounts. It makes a new identity, and you make new accounts.

See also [Files and Folders](Files-and-Folders) and the [FAQ](FAQ).
