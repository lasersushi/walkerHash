# walkerHash

**walkerHash** is a small, self-contained Java command-line program that demonstrates how password hashing and password *cracking* work. You create accounts with passwords, the program stores only the **SHA-256 hash** of each password (never the plaintext), and you then try to recover those passwords from the hashes alone using two classic techniques: a **dictionary attack** and a **brute-force attack**.

It was written as a computer-science homework project (`Homework12`) and is meant for **learning and experimentation**, not for attacking real systems.

> ⚠️ **Educational use only.** walkerHash only cracks hashes for accounts you create inside the program during the same session. It is a teaching tool for understanding why weak passwords and fast, unsalted hashes are dangerous. Do not use it, or the ideas in it, against accounts or systems you do not own or have explicit permission to test.

---

## Table of contents

- [What it does](#what-it-does)
- [How it works](#how-it-works)
- [Requirements](#requirements)
- [Build and run](#build-and-run)
- [Commands](#commands)
- [A worked example](#a-worked-example)
- [A note on performance](#a-note-on-performance)
- [Security notes (what this teaches)](#security-notes-what-this-teaches)
- [Project layout](#project-layout)
- [License](#license)

---

## What it does

- Stores "accounts" as a **username + SHA-256 hash** pair (the plaintext password is thrown away after hashing).
- **Dictionary attack:** hashes every word in a wordlist file and checks each hash against the stored accounts.
- **Brute-force attack:** generates every possible string up to a chosen length from a fixed character set, hashes each one, and checks it against the stored accounts.
- Tracks and reports how many guesses it has made (`stats`).
- Lets you `list` and `rename` accounts, with validation that rejects invalid characters and duplicate usernames.

## How it works

- Passwords are hashed with **SHA-256** (`java.security.MessageDigest`) and stored as a lowercase hex string. SHA-256 is used because Java's built-in `hashCode()` produces collisions; it is **not** a password-storage scheme you should use in real software (see [Security notes](#security-notes-what-this-teaches)).
- A **cracking attempt succeeds** when the hash of a guessed string exactly equals a stored account's hash.
- The character set used for brute force and for validating passwords is fixed to **66 characters**:

  ```
  abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789!@#$%
  ```

  Passwords may only contain characters from this set, so a brute-force search over this set is guaranteed to find any valid password eventually.

## Requirements

- **Java Development Kit (JDK) 17 or newer.** (Developed and verified against OpenJDK 21. The code uses `java.util.HexFormat`, which requires JDK 17+.)
- No external libraries or build tools are required.

## Build and run

From the repository root:

```bash
# Compile the sources into the bin/ directory
javac -d bin src/*.java

# Run the program (Homework12 is the entry point)
java -cp bin Homework12
```

You should see:

```
Welcome to walkerHash, the ultimate cracking algorithm! Please type in an example command. Use h or help for help
```

Type commands at the prompt. Type `quit` to exit.

## Commands

| Command | Arguments | Description |
| --- | --- | --- |
| `add` | `<username> <password>` | Creates an account. The password is hashed with SHA-256 and the plaintext is discarded. Rejects passwords containing characters outside the allowed set, and rejects usernames that already exist. |
| `crack dictionaryAttack` | `<path>` | Runs a dictionary attack using the wordlist file at `<path>` (one candidate password per line). Prints every account it cracks as `username -> password`. |
| `crack bruteForce` | `<maxLength>` | Tries every string of length 1 up to `<maxLength>` built from the allowed character set. Prints every account it cracks. |
| `list` | — | Lists the number of profiles and each stored account as `username -> hash`. |
| `stats` | — | Prints how many guesses have been attempted so far (comma-formatted). |
| `rename` | `<oldUsername> <newUsername>` | Renames an account. Rejects a new username that is already taken. |
| `quit` | — | Exits the program. |

Any unrecognized input (including `h` or `help`) prints the help message listing the legal commands.

> **Note:** commands and arguments are separated by single spaces, so usernames, passwords, and file paths **cannot contain spaces**.

## A worked example

```
add alice password
add bob 12345
list
```
`list` now shows two accounts, each with its SHA-256 hash rather than the plaintext.

Crack them with a wordlist (a plain text file with one guess per line, e.g. containing `password` and `12345`):

```
crack dictionaryAttack /path/to/wordlist.txt
```
```
[alice -> password, bob -> 12345]
If there was something that wasn't guessed, consider using a brute force attack to guess it.
```

Or crack a short password by brute force (here, up to length 3):

```
add carol cat
crack bruteForce 3
```
```
[carol -> cat]
```

Check how much work that took:

```
stats
```

## A note on performance

Brute force is **exponential**. With a 66-character set, the number of candidates of a given length grows very fast:

| Max length | Approx. candidates searched |
| --- | --- |
| 1 | 66 |
| 2 | ~4.4 thousand |
| 3 | ~291 thousand |
| 4 | ~19 million |
| 5 | ~1.3 billion |

Brute-forcing lengths beyond 4–5 will be extremely slow and is the whole point of the demonstration: even a trivial, single-threaded cracker tears through *short* passwords, while *length* is what makes a password hard to crack.

## Security notes (what this teaches)

walkerHash is deliberately simple, and that simplicity highlights several real-world lessons:

- **Short passwords fall instantly.** The brute-force table above shows why length matters more than almost anything else.
- **Common passwords fall to dictionaries.** If your password is a word in a public wordlist, the hash gives no protection.
- **Fast, unsalted hashes are the wrong tool for passwords.** walkerHash uses plain SHA-256, which is fast and has no per-user *salt*. Real systems should store passwords with a slow, salted password-hashing function designed for the job — such as **bcrypt**, **scrypt**, or **Argon2** — specifically to make the kind of attack this program demonstrates impractical.

Treat walkerHash as a reason to use long, unique, randomly generated passwords (and a password manager), not as a tool to use against anyone else.

## Project layout

```
walkerHash/
├── src/
│   ├── Homework12.java   # Entry point: the interactive command loop
│   ├── Cracker.java      # Hashing, dictionary attack, brute force, account management
│   └── Profile.java      # A single account: username + stored hash
├── bin/                  # Compiled .class files (build output)
├── .vscode/              # Editor settings
└── README.md
```

## License

Released under the [MIT License](LICENSE) &copy; 2026 Lucas Walker. You are free to use, modify, and distribute this software, including commercially, provided you keep the copyright and license notice. The software is provided "as is", without warranty of any kind.

---

*Author: Lucas Walker — AT CS, Homework #12.*
