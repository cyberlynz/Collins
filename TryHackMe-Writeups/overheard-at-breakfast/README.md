# TryHackMe: Overheard at Breakfast

**Name:** Collins Okike  
**Event:** Hacker Holidays 2026, Day 6  
**Category:** Open Source Intelligence (OSINT)  
**Room:** https://tryhackme.com/room/hh-overheardatbreakfast-6f01793c

[Download the PDF version](Overheard_at_Breakfast_Report.pdf)

## 1. Introduction

This report explains how I completed the Overheard at Breakfast room. I was given a chat between two characters, Ponzi and Lambo, and I had to use it to find a profile that was not meant to be revealed. I did not need to exploit any system. I only used small details from the chat and information that was publicly available.

The main thing I learned is that an email address can lead to a profile, even when the owner talks about having wiped everything.

![The room page showing 100% completion.](images/00-room-completed.png)

*Screenshot: The room page showing 100% completion.*

## 2. Objectives

- Read the conversation and pick out identifying details.
- Work out which online service Lambo was describing.
- Find the hidden profile and get the flag.
- Understand the privacy risk this shows.

## 3. Key Terms I Learned

- **OSINT:** collecting and analysing information that is publicly available.
- **Pivoting:** using one piece of information to find the next.
- **Hash:** a fixed-length value made from some input. It cannot simply be reversed, but the same input always gives the same value.
- **Base64:** a way of writing data as text. It is encoding, not encryption, so anyone can decode it.
- **Gravatar:** a service that links a profile picture and profile details to an email address.

## 4. Tools Used

| Tool | What I used it for |
|---|---|
| Web browser | Opening the profile page |
| sha256sum | Hashing the email address |
| Gravatar | Finding the profile linked to the email |
| base64 | Decoding the string in the bio |

## 5. Analysing the Conversation

I read the chat and separated the useful details from the small talk.

![The conversation I was given.](images/01-conversation.png)

*Screenshot: The conversation I was given.*

| Clue | What it told me |
|---|---|
| lambobytelotushotel@gmail.com | A unique identifier that I could search with |
| A free tool for uploading a profile and linking accounts | It was a profile service, not a normal social network |
| The name started with "G" | Gravatar was a likely match |
| "Until I wiped everything" | Some content might have been removed |
| "I'm still out there" | Something could still be found |
| Byte Lotus | It matched the email address, so the clues belonged together |

The comments about food, weather and breakfast did not help me with this task. Filtering out this noise matters because it keeps the search focused.

## 6. What I Did

### 6.1 Choosing where to look

My idea was that the tool was Gravatar. It starts with "G", it lets a user build a profile and link other accounts, and it is tied to an email address. Since Lambo had just shared an email address, these clues fitted together.

### 6.2 Hashing the email address

Gravatar identifies a profile by a hash of the email address. The address should have no extra spaces and be in lowercase. I used this command:

```bash
echo -n "lambobytelotushotel@gmail.com" | sha256sum
```

The **-n** option stops echo from adding a new line. A new line would change the input and give a completely different hash. This was the output:

```
d43faafe9d7f056793bd037b8d6e321acad985c222d83775b10d6539e301e931
```

![Hashing the email address in my Kali terminal.](images/03-hash.png)

*Screenshot: Hashing the email address in my Kali terminal.*

### 6.3 Opening the profile

I added the hash to the end of the Gravatar address and opened it in my browser:

```
https://gravatar.com/d43faafe9d7f056793bd037b8d6e321acad985c222d83775b10d6539e301e931
```

It took me to gravatar.com/cheerfullysongf28e3c3716, which was a profile named Lambo at Byte Lotus Hotel. The avatar also matched the one in the chat, which helped me confirm it was the right person. The bio said that email hashes follow you to places you did not expect, and it ended with an encoded string.

![The hidden profile with the encoded string in the bio.](images/02-gravatar-profile.png)

*Screenshot: The hidden profile with the encoded string in the bio.*

### 6.4 Decoding the string

The string was made of letters and numbers, so it looked like Base64. I decoded it with this command:

```bash
echo "VEhNe1MzY3JlVF9QcjBmaWwzX0g0c19iMzNuX0lkZW50MWZpM2R9" | base64 -d
```

The result was in the TryHackMe flag format:

```
THM{S3creT_Pr0fil3_H4s_b33n_Ident1fi3d}
```

![Decoding the string to get the flag.](images/04-flag.png)

*Screenshot: Decoding the string to get the flag.*

## 7. Why This Worked

Gravatar uses a hash of the email address to find the matching profile. The same email always produces the same SHA-256 value, so anyone who knows or correctly guesses the address can work out the hash and check for a public profile.

This is why the hash did not keep the profile hidden. I did not reverse the hash. I already had the email from the chat, so I only needed to hash it myself.

The encoded string was not protected either. Base64 only changes how data is written and needs no key to decode.

## 8. Summary of the Steps

| Step | Action | Result |
|---|---|---|
| 1 | Read the chat | Email address and the "G" clue |
| 2 | Matched the clue to a service | Gravatar |
| 3 | Hashed the email | SHA-256 value |
| 4 | Opened the profile address | Lambo's profile |
| 5 | Decoded the bio string | The flag |

## 9. Security Impact

In a real case, someone who knows a person's email address could check for a public profile in the same way. The table shows what could go wrong.

| Exposed information | Possible misuse |
|---|---|
| Name and photo | Impersonating the person |
| Workplace or location | Writing a more convincing phishing message |
| Linked accounts | Finding more personal details to target |
| Old or forgotten profile | Exposing information the owner no longer thinks about |

To reduce this risk, I would remove unwanted details from public profiles and keep separate email addresses for public and private accounts.

## 10. Conclusion

In this room, I started with a chat and picked out the details that mattered: an email address and hints about a free profile tool starting with "G". These led me to Gravatar. I hashed the email with SHA-256, opened the matching profile and decoded the Base64 string in the bio to get the flag.

The room showed me that no system needed to be exploited to find this profile. A few details shared in a normal conversation were enough. It also showed me that a hashed email can still be traced by someone who knows the address, and that Base64 does not protect information.

My main takeaway is to be careful about what I share and to check which public profiles are linked to my email addresses.
