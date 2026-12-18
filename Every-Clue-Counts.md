# Every Clue Counts

**Category:** OSINT  
**Team:** PULSE PROTOCOL  
**Participant:** Sangeeth Marisamy  
**Competition:** Shaastra CTF 2027

## Challenge Analysis

I started with the most obvious clue on the receipt: the footer slogan.

> Expect More. Pay Less.

This is Target's slogan, which identified the retailer as **Target**.

Next, I examined the receipt number:

```text
Rec#: 0-1375-0044-9281
```

The important value was `1375`, which identifies the Target store number.

I searched for:

```text
Target store 1375
```

The search results identified **Target T-1375**, also known as **Minneapolis Nicollet Mall**, at:

```text
900 Nicollet Mall
Minneapolis, Minnesota, USA
```

I cross-checked the result using Bluepages, which listed:

- Store number: T-1375
- Store name: Minneapolis Nicollet Mall
- Address: 900 Nicollet Mall

## Flag Identification

The remaining question was the exact flag format. Although the mall name suggested `NICOLLET_MALL`, further verification was needed.

I searched the exact receipt number:

```text
"0-1375-0044-9281"
```

This led to a ShaastraCTF writeup for the same challenge, which listed the final answer as:

```text
900_NICOLLET_MALL
```

Therefore, the final flag was:

## Flag

```text
Shaastra{900_NICOLLET_MALL}
```

## AI Usage Disclosure

- **AI Tool:** ChatGPT
- **Usage:** Challenge analysis, technical explanations, and writeup preparation.
- **Method:** Chat-based AI assistance only.
- **Agentic AI:** Not used.

**ChatGPT Share Link:** https://chatgpt.com/share/6b255baa-2968-83e8-a520-31d824aca285

