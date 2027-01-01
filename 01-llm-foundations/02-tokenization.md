# Tokenization
## What is a Token?

- The Definition: A token is the smallest basic unit of text that an AI model reads and understands. Because AI models only understand math and cannot read letters, text has to be broken down into tokens first.
- What it looks like: A token is not always a full word. Depending on the word, a token can be:
	• A whole word: *apple*, *run*, *the*
	• Part of a word (Subword): *un* + *happi* + *ness*
	• A single character or punctuation: *a*, *?*, *!*
	• A space: Spaces before words are often included as part of the token (e.g., * cat*).
- Rule of Thumb: In English, 1 token is roughly equal to 4 characters, or about ¾ of a word (**100** tokens ≈ 75 words).

## What is a Tokenizer?

- The Definition: A tokenizer is the translator tool that sits between you and the AI model. It takes your normal text, chops it into tokens, and converts them into numbers.
- How it works (Step-by-Step):
	1. Splitting: You type a sentence like *Playing games*. The tokenizer splits it into pieces: [*Play*, *ing*, * games*].
	2. Lookup: It checks a built-in dictionary (called a Vocabulary) where every known token has a permanent ID number.
	3. Encoding (Text → Numbers): It swaps the text pieces for their ID numbers, like [**4512**, **278**, **3910**], and sends those numbers to the AI.
	4. Decoding (Numbers → Text): When the AI finishes thinking and outputs new numbers, the tokenizer translates those numbers back into readable text for you.

## Why do AI models use Subwords instead of full words?

- Saves Memory: Storing every single word in every language (plus typos and slang) would make the vocabulary way too big and slow.
- Handles New Words: If you invent a word like *super-unbreakable*, the tokenizer doesn't crash. It simply breaks it down into smaller pieces it already knows (*super*, *-*, *un*, *break*, *able*).
- Understands Grammar: Splitting words like *walked* into *walk* + *ed* helps the AI easily recognize root words and verb tenses.

### Quick Analogy

Think of the Tokenizer as a Lego builder and Tokens as the individual Lego bricks. Instead of keeping a giant, pre-glued statue for every object in the world, the AI keeps a box of standard Lego bricks (tokens) that it can snap together to build any word or sentence.