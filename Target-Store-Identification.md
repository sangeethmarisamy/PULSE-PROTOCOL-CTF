# Shaastra CTF 2027 – Target Store Identification

**Team:** PULSE PROTOCOL  
**Participant:** Sangeeth Marisamy  
**Category:** OSINT  
**Difficulty:** Beginner  
**Status:** Solved

## 1. Challenge Overview

The challenge involved identifying a retail store using information from a receipt.

The objective was to determine the correct Target store location using its receipt number and recover the expected flag.

## 2. Identifying the Retail Chain

The first clue was the slogan:

```text
Expect More. Pay Less.
```

A Google search for this slogan identified **Target**, an American retail chain.

## 3. Analyzing the Receipt Number

The receipt contained the following reference:

```text
Rec#: 0-1375-0044-9281
```

The important section was:

```text
1375
```

I used this number as the store identifier for further investigation.

## 4. Identifying the Store

I searched for:

```text
Target store 1375
```

The investigation pointed towards:

- Target T-1375
- Target Minneapolis Nicollet Mall
- Address: 900 Nicollet Mall, Minneapolis, Minnesota, USA.

I also checked the store information using Bluepages:

```text
Target T-1375 Bluepages
```

The listing associated store T-1375 with the Minneapolis Nicollet Mall location.

## 5. Determining the Expected Flag Value

The identified location was:

```text
900 Nicollet Mall
Minneapolis, Minnesota, USA
```

An important distinction was identifying the complete location rather than using only the mall or street name.

The expected value included the street number:

```text
900_NICOLLET_MALL
```

## 6. Final Flag

```text
Shaastra{900_NICOLLET_MALL}
```

## 7. Conclusion

This challenge demonstrated a basic OSINT investigation workflow.

By identifying the retail chain through its slogan, analyzing the receipt identifier, researching the corresponding store number, and verifying the location through public business information, I identified the intended Target store.

**Challenge Status: SOLVED**

## 8. AI Usage Disclosure

AI assistance was used for OSINT investigation guidance, evidence analysis, interpretation, and writeup preparation.

**AI Tool:** ChatGPT  
**Conversation Reference:** https://chatgpt.com/share/6b255baa-2968-83e8-a520-31d824aca285

Only chat-based AI assistance was used. No agentic AI tools were used.
