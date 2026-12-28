# **Classical Encryption Algorithms and Cryptanalysis**

**Source:** `CRYPTO_2.pdf`\
**Original language:** Armenian\
**Source scope:** Pages 1–45\
**Document type:** Source-based essay

## **1. Classical Encryption Algorithms**

Classical encryption algorithms transform plaintext by replacing its symbols, changing their positions, or combining multiple transformations.

The lecture examines the development of classical cryptographic methods, beginning with the Caesar cipher and progressing through increasingly complex substitution and transposition techniques. Particular attention is given to the statistical properties of natural languages, the size of cryptographic key spaces, and the relationship between encryption methods and their resistance to cryptanalysis.

The principal algorithms and structures considered are:

```plaintext
Classical encryption
|
+-- Substitution ciphers
|   |
|   +-- Caesar cipher
|   +-- Simple substitution cipher
|   +-- Playfair cipher
|   +-- Homophonic cipher
|   +-- Polyalphabetic ciphers
|       |
|       +-- Vigenere cipher
|
+-- Transposition ciphers
|   |
|   +-- Rectangular transposition
|   +-- Scytale
|
+-- Combined encryption
    |
    +-- Superencryption
    +-- Feistel network
```

*Source: pp. 1–45.*

## **2. Caesar Cipher**

The Caesar cipher is a substitution cipher in which each letter of the plaintext is replaced by another letter located at a fixed distance within the same alphabet.

In the original example, every letter is shifted three positions forward.

```plaintext
Plaintext alphabet:
ABCDEFGHIJKLMNOPQRSTUVWXYZ

Ciphertext alphabet:
DEFGHIJKLMNOPQRSTUVWXYZABC
```

Examples:

```plaintext
A -> D
B -> E

X -> A
Y -> B
Z -> C
```

The alphabet is treated cyclically, so letters extending beyond its final position wrap around to the beginning.

The displacement does not necessarily have to equal three. For the English alphabet, any integer displacement from 1 to 25 may be selected.

The displacement constitutes the encryption key.

If the letters are represented by numbers from 0 to 25, encryption can be expressed as:

\\[ c=(m+e)\bmod 26 \\]

where \\(m\\) is the plaintext letter, \\(c\\) is the ciphertext letter, and \\(e\\) is the encryption displacement.

The inverse transformation can be performed using the same shifting procedure with a different displacement:

\\[ d=26-e \\]

\\[ m=(c+d)\bmod 26 \\]

The Caesar cipher is a special case of the simple substitution cipher.

*Source: pp. 1–2, 29, 39. Modular notation expresses the cyclic-shift operation illustrated in the source.*

## **3. Simple Substitution Cipher**

### **3.1. Principle of Operation**

A simple substitution cipher establishes a correspondence between the symbols of the plaintext alphabet and those of the ciphertext alphabet.

Unlike the Caesar cipher, the replacement symbols need not follow a constant displacement. Instead, the alphabet may be rearranged into an arbitrary permutation.

The resulting substitution table constitutes the cryptographic key.

The lecture provides the following example:

```plaintext
Plaintext:  A B C D E F G H I J K L M
Ciphertext: D I Q M T B Z S Y K V O F

Plaintext:  N O P Q R S T U V W X Y Z
Ciphertext: E R J A U W P X H L C N G
```

Encryption is performed by locating a plaintext letter in the upper row and replacing it with the corresponding letter in the lower row.

Decryption performs the inverse operation.

```plaintext
Encryption:

G -> Z
E -> T
T -> P

GET -> ZTP


Decryption:

I -> B
Y -> I
Z -> G

IYZ -> BIG
```

A single substitution table supports both transformations, although the directions of the lookup operations differ. The lecture characterizes this arrangement as one key and two different algorithms.

*Source: p. 2.*

### **3.2. Number of Possible Keys**

For an alphabet containing 26 distinct letters, the number of possible permutations is:

\\[ k=26! \\]

The lecture gives the estimate:

\\[ 26!>4\times10^{26} \\]

This creates an extremely large theoretical key space.

The lecture uses the approximate relationship:

\\[ 1\text{ year}>3\times10^7\text{ seconds} \\]

Its estimates for the time required to search the substitution key space are reproduced below.

| Attacker's computational resources         | Estimated attack time (years) |
| ------------------------------------------ | ----------------------------- |
| Human, 1 operation per second              | \\(>6\times10^{18}\\)         |
| Computer, \\(10^6\\) operations per second | \\(>6\times10^{12}\\)         |
| 1,000 computers                            | \\(>6\times10^9\\)            |
| \\(10^6\\) computers                       | \\(>6\times10^6\\)            |

These estimates illustrate the enormous computational cost of exhaustive key enumeration.

However, the subsequent sections demonstrate that the cryptographic strength of a substitution cipher cannot be determined solely from the number of possible keys.

*Source: p. 3. The numerical estimates are retained as presented in the lecture.*

### **3.3. Key Representation and Memorization**

A simple substitution key is an arbitrary sequence containing all 26 letters of the English alphabet without repetition.

Such a sequence may be difficult to memorize.

Storing the key on paper or in a separate file introduces practical questions concerning its protection and recovery if it is lost.

The lecture therefore proposes establishing reproducible rules for constructing substitution keys.

*Source: p. 4.*

### **3.4. Constructing a Key from a Phrase**

A memorable phrase can be transformed into a substitution alphabet by removing repeated letters and appending the remaining letters of the ordinary alphabet.

The lecture uses the phrase:

```plaintext
State Engineering University of Armenia
```

The key-generation procedure consists of four stages.

First, select the key phrase.

Second, remove repeated letters while retaining the order of their first occurrences:

```plaintext
STAENGIRUVYOFM
```

Third, remove those letters from the ordinary English alphabet. The remaining letters form the final portion of the key:

```plaintext
BCDHJKLPQWXZ
```

Finally, concatenate the two portions:

```plaintext
STAENGIRUVYOFMBCDHJKLPQWXZ
```

The resulting substitution table is:

```plaintext
Plaintext:  A B C D E F G H I J K L M
Ciphertext: S T A E N G I R U V Y O F

Plaintext:  N O P Q R S T U V W X Y Z
Ciphertext: M B C D H J K L P Q W X Z
```

The complete procedure may be represented as:

```plaintext
Memorable phrase
       |
       v
Remove repeated letters
       |
       v
Initial portion of key
       |
       +----------------------------+
                                    |
Ordinary alphabet                   |
       |                            |
       v                            |
Remove letters already used         |
       |                            |
       v                            v
Remaining letters ----------> Concatenate
                                    |
                                    v
                         Substitution alphabet
```

This method reduces the number of possible keys to some extent, but the lecture notes that the resulting key space remains very large.

*Source: pp. 5–6.*

### **3.5. Multiple Keys Producing the Same Ciphertext**

Different substitution keys may produce identical ciphertexts for a particular plaintext.

Consider the following example:

```plaintext
Plaintext:  MEET ME TONIGHT
Ciphertext: FNNK FN KBMUIRK
```

The plaintext contains only eight distinct letters:

```plaintext
E G H I M N O T
```

Consequently, only eight entries of the substitution table participate in encryption.

| Plaintext letter | Ciphertext letter |
| ---------------- | ----------------- |
| E                | N                 |
| G                | I                 |
| H                | R                 |
| I                | U                 |
| M                | F                 |
| N                | M                 |
| O                | B                 |
| T                | K                 |

The remaining 18 letters do not occur in the message. Their substitutions may be rearranged without changing the resulting ciphertext.

The number of complete substitution keys compatible with this particular transformation is therefore:

\\[ k=(26-8)!=18! \\]

\\[ 18!>6\times10^{15} \\]

The important conclusion is that an adversary does not necessarily need to determine the entire encryption key to recover a particular plaintext.

Recovering only the relevant substitution relationships may be sufficient.

*Source: p. 7.*

## **4. Statistical Properties of Natural Languages**

### **4.1. Letter Frequency Distribution**

The letters of a natural language do not occur with equal probabilities. Certain letters appear much more frequently than others.

The lecture provides the following statistical distribution for letters in English texts.

| Letter | Frequency (%) | Letter | Frequency (%) |
| ------ | ------------- | ------ | ------------- |
| A      | 8.167         | N      | 6.749         |
| B      | 1.492         | O      | 7.507         |
| C      | 2.782         | P      | 1.929         |
| D      | 4.253         | Q      | 0.095         |
| E      | 12.702        | R      | 5.987         |
| F      | 2.228         | S      | 6.327         |
| G      | 2.015         | T      | 9.056         |
| H      | 6.094         | U      | 2.758         |
| I      | 6.966         | V      | 0.978         |
| J      | 0.153         | W      | 2.360         |
| K      | 0.772         | X      | 0.150         |
| L      | 4.025         | Y      | 1.974         |
| M      | 2.406         | Z      | 0.074         |

The most frequently occurring letters are E, T, A, and O.

An approximate representation of their relative frequencies is:

```plaintext
E | #############  12.702%
T | #########       9.056%
A | ########        8.167%
O | ########        7.507%
```

The uneven distribution of letters constitutes a statistical characteristic of the language. These characteristics can be exploited when analyzing encrypted texts.

*Source: pp. 8–9.*

### **4.2. Frequency Analysis of Simple Substitution Ciphers**

Simple substitution changes the identities of symbols but preserves their occurrence frequencies.

For example, if the plaintext letter E is consistently replaced by H, every occurrence of E becomes an occurrence of H in the ciphertext.

Consequently:

\\[ \omega_H^{(C)}=\omega_E^{(M)} \\]

where \\(\omega_H^{(C)}\\) denotes the frequency of H in the ciphertext and \\(\omega_E^{(M)}\\) denotes the frequency of E in the plaintext.

```plaintext
Plaintext letter        Ciphertext letter

       E --------------------> H
   Frequency               Same frequency
```

The frequency histogram of the encrypted text therefore contains the statistical structure of the original language, although the frequencies are associated with different symbols.

The adversary can compare the frequency distribution of the ciphertext with the known frequency distribution of the language and identify probable substitution relationships.

The lecture illustrates this process using the assumptions:

```plaintext
E -> H
T -> W
```

The common English word `THE` would consequently have the ciphertext structure:

```plaintext
Plaintext:   T H E
             | | |
Ciphertext:  W * H
```

The asterisk represents an unidentified substitution.

Statistical analysis can therefore be combined with knowledge of commonly occurring words and letter sequences.

*Source: pp. 9–10.*

### **4.3. Increasing Resistance to Frequency Analysis**

The lecture proposes two approaches for complicating the adversary's task:

- Rearranging or removing spaces in the encrypted text.
- Performing substitution on pairs of letters rather than individual letters.

For the English alphabet, the number of possible ordered letter pairs is:

\\[ 26\times26=676 \\]

An unrestricted substitution cipher operating on these pairs would have:

\\[ k=676! \\]

possible substitution keys.

Although this considerably increases the theoretical key space, constructing and memorizing such a substitution key becomes substantially more difficult.

*Source: p. 11.*

### **4.4. Statistical Distribution of Letter Pairs**

Replacing individual letters with pairs does not eliminate all statistical characteristics of a natural language.

Letter pairs also occur with unequal frequencies.

The lecture provides the following frequencies for commonly occurring English letter pairs.

| Pair | Frequency (%) | Pair | Frequency (%) | Pair | Frequency (%) |
| ---- | ------------- | ---- | ------------- | ---- | ------------- |
| TH   | 6.3           | AR   | 2.0           | HA   | 1.7           |
| IN   | 3.1           | EN   | 2.0           | OU   | 1.4           |
| ER   | 2.7           | TI   | 2.0           | IT   | 1.4           |
| RE   | 2.5           | TE   | 1.9           | ES   | 1.4           |
| AN   | 2.2           | AT   | 1.8           | ST   | 1.4           |

Statistical analysis of encrypted text can therefore provide information about the encryption method and support attempts to recover its substitution relationships.

The existence of statistical dependencies between letters motivates the development of more complex substitution algorithms.

*Source: p. 12.*

## **5. Playfair Cipher**

### **5.1. General Principle**

The Playfair cipher is a practical substitution cipher that performs encryption on pairs of letters, rather than individual letters.

Its key is represented by a square matrix containing 25 distinct letters.

Because the English alphabet contains 26 letters, the letters I and J are treated as equivalent. The letter J is replaced with I during plaintext preparation.

The lecture introduces the following key matrix:

```plaintext
+---+---+---+---+---+
| S | T | A | N | D |
+---+---+---+---+---+
| E | R | C | H | B |
+---+---+---+---+---+
| K | F | G | I | L |
+---+---+---+---+---+
| M | O | P | Q | U |
+---+---+---+---+---+
| V | W | X | Y | Z |
+---+---+---+---+---+
```

The lecture estimates the number of possible key arrangements as:

\\[ k=25!>1.5\times10^{25} \\]

Unlike an unrestricted substitution table for all possible letter pairs, the Playfair cipher determines pair substitutions through the compact structure of its key matrix.

*Source: pp. 13, 21.*

### **5.2. Plaintext Preparation**

Before encryption, the plaintext must be transformed into a sequence of valid letter pairs.

The lecture specifies the following procedure:

1. Replace all occurrences of J with I.
2. Divide the plaintext into pairs of letters.
3. If a pair contains two identical letters, insert Z between them.
4. If the final pair contains only one letter, append Z.

The lecture acknowledges that alternative plaintext preparation rules are possible.

In this particular implementation, Z is used as the supplementary character.

*Source: pp. 13, 15.*

### **5.3. Expanded Encryption Matrix**

To simplify the treatment of matrix boundaries, the first column may be repeated on the right, and the first row may be repeated at the bottom.

```plaintext
      Original matrix     Wrap
    +---+---+---+---+---+---+
    | S | T | A | N | D | S |
    | E | R | C | H | B | E |
    | K | F | G | I | L | K |
    | M | O | P | Q | U | M |
    | V | W | X | Y | Z | V |
    +---+---+---+---+---+---+
    | S | T | A | N | D |
    +---+---+---+---+---+
          Wrap row
```

The additional row and column do not introduce new letters. They represent the cyclic behavior of the encryption rules.

*Source: p. 14.*

### **5.4. Encryption Rules**

The encryption transformation depends on the relative positions of the two plaintext letters within the key matrix.

#### **Case 1: Letters in the Same Row**

Each letter is replaced by the letter immediately to its right.

If a letter occupies the last column, the replacement wraps around to the first column.

```plaintext
E  R  C  H  B  E
   |        |
   v        v
   C        E

RB -> CE
```

#### **Case 2: Letters in the Same Column**

Each letter is replaced by the letter immediately below it.

If a letter occupies the last row, the replacement wraps around to the first row.

For example, using the column containing A, C, G, P, and X:

```plaintext
A
|
v
C
|
v
G
|
v
P
|
v
X
|
+--> A

AC -> CG
```

#### **Case 3: Letters in Different Rows and Columns**

The two letters define opposite corners of a rectangle.

Each letter is replaced by the letter located in the same row but in the column occupied by the other plaintext letter.

For example:

```plaintext
      Column 3      Column 5
          |             |
          v             v

Row 1     A ----------- D
          |             |
          |             |
Row 2     C ----------- B

AB -> DC
```

The substitution preserves the row of each original letter while exchanging their column positions.

*Source: pp. 14–16, 21. Examples are derived directly from the supplied key matrix.*

### **5.5. Complete Encryption Example**

The lecture uses the plaintext:

```plaintext
GOOD BROOMS SWEEP CLEAN
```

After preparing the plaintext according to the lecture's rules, the letter pairs are:

```plaintext
GO OD BR OZ OM SZ SW EZ EP CL EA NZ
```

The inserted Z characters separate repeated letters or complete the final pair.

Each pair is encrypted using the Playfair key matrix.

| Plaintext pair | Ciphertext pair |
| -------------- | --------------- |
| GO             | FP              |
| OD             | UT              |
| BR             | EC              |
| OZ             | UW              |
| OM             | PO              |
| SZ             | DV              |
| SW             | TV              |
| EZ             | BV              |
| EP             | CM              |
| CL             | BG              |
| EA             | CS              |
| NZ             | DY              |

The complete transformation is:

```plaintext
Original plaintext:
GOOD BROOMS SWEEP CLEAN

Prepared plaintext:
GO OD BR OZ OM SZ SW EZ EP CL EA NZ

Ciphertext:
FP UT EC UW PO DV TV BV CM BG CS DY
```

*Source: pp. 15–16.*

### **5.6. Decryption Rules**

Decryption reverses the operations used during encryption.

The expanded decryption matrix repeats the final row at the top and the final column on the left.

```plaintext
        V W X Y Z
      +-----------+
    D | S T A N D |
    B | E R C H B |
    L | K F G I L |
    U | M O P Q U |
    Z | V W X Y Z |
      +-----------+
```

The rules are:

| Position of ciphertext letters | Decryption transformation                                    |
| ------------------------------ | ------------------------------------------------------------ |
| Same row                       | Replace each letter with the letter immediately to its left. |
| Same column                    | Replace each letter with the letter immediately above it.    |
| Different rows and columns     | Apply the same rectangle rule used during encryption.        |

Movement beyond a matrix boundary wraps around to the opposite side.

After decrypting the individual pairs, the recipient must reconstruct the original text. The lecture describes this process as:

1. Decrypt the pairs using the key matrix.
2. Remove supplementary Z characters according to the meaning of the text.
3. Reconstruct words from the recovered pairs.
4. Replace appropriate occurrences of I with J.

The final two letter-reconstruction operations depend on the interpretation of the recovered message.

*Source: pp. 17–18.*

### **5.7. Complete Decryption Example**

```plaintext
Ciphertext:
FP UT EC UW PO DV TV BV CM BG CS DY

Decrypted pairs:
GO OD BR OZ OM SZ SW EZ EP CL EA NZ

Remove supplementary characters
and reconstruct the original words:
GOOD BROOMS SWEEP CLEAN
```

*Source: p. 18.*

### **5.8. Constructing the Playfair Key from a Phrase**

As with the simple substitution cipher, the Playfair key matrix can be constructed from a memorable phrase.

The lecture again uses:

```plaintext
State Engineering University of Armenia
```

The ordinary substitution-key construction procedure produces:

```plaintext
STAENGIRUVYOFMBCDHJKLPQWXZ
```

The letter J is excluded from the Playfair alphabet, leaving 25 letters.

These letters are arranged sequentially into a 5 x 5 matrix:

```plaintext
S T A E N
G I R U V
Y O F M B
C D H K L
P Q W X Z
```

This produces a different Playfair key from the matrix used in the previous encryption example.

The procedure demonstrates how a large substitution structure may be represented by a relatively compact and memorable key phrase.

*Source: p. 19.*

### **5.9. Cryptanalysis of Playfair**

The Playfair cipher transforms pairs of letters. Consequently, the encryption of an individual letter depends on the other letter with which it is paired.

The frequency histogram of individual ciphertext letters differs substantially from the characteristic letter-frequency histogram of the original language.

The lecture illustrates this with a comparatively irregular but less concentrated ciphertext frequency distribution.

However, the use of letter pairs does not eliminate statistical information entirely. The lecture identifies statistics concerning the occurrence of letter pairs as a potential means of analyzing Playfair-encrypted messages.

The principal distinction between Playfair and unrestricted pair substitution is that Playfair uses a relatively compact key matrix.

A Playfair key can also be used to generate an explicit substitution table for letter pairs:

| Plaintext pair | Ciphertext pair |
| -------------- | --------------- |
| AB             | DC              |
| AC             | CG              |
| AD             | NS              |
| AE             | SC              |
| ...            | ...             |
| ZY             | VZ              |

Such a table is determined by the 25-letter Playfair key and its encryption rules.

*Source: pp. 20–21.*

## **6. Homophonic Cipher**

### **6.1. General Principle**

A homophonic cipher extends the ciphertext alphabet by introducing additional symbols.

Unlike simple substitution, a homophonic cipher allows one plaintext letter to correspond to several possible ciphertext symbols.

```plaintext
Simple substitution:

A ---> 01


Homophonic substitution:

       +----> 01
       |
A -----+
       |
       +----> 07
```

The encryption transformation may select between the available representations of a particular plaintext letter.

The lecture illustrates alphabet expansion by comparing the 26-letter English alphabet with a German alphabet containing 30 symbols.

Additional ciphertext symbols may alternatively be represented numerically.

*Source: p. 22.*

### **6.2. Distribution of Additional Symbols**

The additional ciphertext symbols are assigned to frequently occurring plaintext letters.

The lecture considers the following alphabets:

```plaintext
Plaintext alphabet:

A, B, C, ..., Z

26 letters


Ciphertext alphabet:

00, 01, 02, ..., 31

32 symbols
```

There are six additional ciphertext symbols.

These are assigned to six commonly occurring plaintext letters:

```plaintext
A, E, N, O, R, T
```

Each of these letters receives two possible ciphertext representations.

Every other plaintext letter receives one representation.

*Source: p. 23.*

### **6.3. Homophonic Substitution Table**

The complete correspondence table provided by the lecture is:

| Plaintext | Ciphertext symbols | Plaintext | Ciphertext symbols |
| --------- | ------------------ | --------- | ------------------ |
| A         | 01, 07             | N         | 00, 18             |
| B         | 14                 | O         | 26, 19             |
| C         | 21                 | P         | 09                 |
| D         | 04                 | Q         | 10                 |
| E         | 23, 27             | R         | 25, 13             |
| F         | 20                 | S         | 02                 |
| G         | 29                 | T         | 08, 24             |
| H         | 31                 | U         | 22                 |
| I         | 06                 | V         | 05                 |
| J         | 28                 | W         | 16                 |
| K         | 12                 | X         | 15                 |
| L         | 30                 | Y         | 11                 |
| M         | 17                 | Z         | 03                 |

Every ciphertext symbol corresponds to exactly one plaintext letter, even though some plaintext letters correspond to multiple ciphertext symbols.

Encryption can therefore have multiple possible outputs for the same plaintext, while each valid ciphertext symbol has an unambiguous plaintext interpretation.

*Source: pp. 23–24, 26.*

### **6.4. Encryption Example**

The lecture encrypts the word:

```plaintext
ENGINE
```

The transformation is:

```plaintext
Plaintext:   E  N  G  I  N  E
             |  |  |  |  |  |
Ciphertext: 27 18 29 06 00 23
```

The first and final occurrences of E are represented by different ciphertext symbols.

Similarly, the two occurrences of N are encrypted using different representations.

This demonstrates how a homophonic cipher distributes the occurrences of individual plaintext letters among multiple ciphertext symbols.

*Source: p. 24.*

### **6.5. Flattening the Frequency Distribution**

The principal objective of homophonic substitution is to flatten the frequency histogram of encrypted text.

For example, the letter E occurs in approximately 12% of English text, according to the rounded value used by the lecture.

If its occurrences are distributed equally between two ciphertext symbols, their individual frequencies become approximately 6%.

```plaintext
Before homophonic substitution:

E  | ############  12%


After homophonic substitution:

23 | ######         6%
27 | ######         6%
```

This makes direct identification of frequently occurring plaintext letters more difficult.

The lecture presents a histogram for ciphertext symbols 00 through 31, illustrating a more distributed frequency pattern than ordinary single-letter substitution.

It also raises the question of how ciphertext frequencies could be made even more uniform in practical implementations, using the statistical properties of the plaintext language.

*Source: pp. 24–25.*

### **6.6. Limitations of Homophonic Substitution**

The frequency histogram is flattened by increasing the size of the ciphertext alphabet.

Nevertheless, each individual ciphertext symbol still identifies a particular plaintext letter.

```plaintext
Ciphertext: 01  07  14  21
             |   |   |   |
Plaintext:   A   A   B   C
```

The lecture identifies a known-plaintext attack as a potentially effective method against this structure.

If an adversary obtains corresponding plaintext and ciphertext, the relationships between ciphertext symbols and plaintext letters may be established.

This limitation motivates the introduction of polyalphabetic encryption, in which the interpretation of a ciphertext symbol may depend on its position or the preceding text.

*Source: p. 26.*

## **7. Polyalphabetic Ciphers**

### **7.1. General Principle**

A polyalphabetic cipher uses multiple substitution alphabets.

The substitution applied to a particular plaintext letter depends on its position within the message or on the preceding text.

The substitution alphabets may differ in two respects:

- The sets of symbols they contain.
- The arrangement of their symbols.

Unlike a homophonic cipher, a polyalphabetic cipher allows the same ciphertext symbol to represent different plaintext letters under different substitution alphabets.

```plaintext
Plaintext          Alphabet          Ciphertext

    A ----------> Alphabet 1 ----------> D

    A ----------> Alphabet 2 ----------> H

    A ----------> Alphabet 3 ----------> K
```

Conversely:

```plaintext
Ciphertext         Alphabet          Plaintext

    D ----------> Alphabet 1 ----------> A

    D ----------> Alphabet 2 ----------> B

    D ----------> Alphabet 3 ----------> C
```

The interpretation of a ciphertext symbol therefore depends on the substitution alphabet currently being used.

### **7.2. Period**

The lecture defines the number of applied substitution alphabets as the **period** of the cipher.

For a periodically repeating selection of three alphabets, the encryption sequence can be represented as:

```plaintext
Position:  1  2  3  4  5  6  7  8  9 ...
Alphabet:  A  B  C  A  B  C  A  B  C ...
           |-------|
            Period
```

The lecture states that a polyalphabetic cipher with a period of two is equivalent to a simple substitution cipher operating on pairs of letters.

*Source: p. 27. The statement concerning period two is retained as formulated in the lecture.*

## **8. Vigenere Cipher**

### **8.1. Vigenere Square**

The Vigenere cipher is a particular type of polyalphabetic substitution cipher.

Its classical construction employs a collection of cyclically shifted English alphabets, arranged into a table known as the **Vigenere square**.

Each row represents a separate substitution alphabet. Successive rows are shifted by one additional position.

The complete square illustrated on page 28 can be represented in ASCII as follows:

```plaintext
    ABCDEFGHIJKLMNOPQRSTUVWXYZ
    --------------------------
A | ABCDEFGHIJKLMNOPQRSTUVWXYZ
B | BCDEFGHIJKLMNOPQRSTUVWXYZA
C | CDEFGHIJKLMNOPQRSTUVWXYZAB
D | DEFGHIJKLMNOPQRSTUVWXYZABC
E | EFGHIJKLMNOPQRSTUVWXYZABCD
F | FGHIJKLMNOPQRSTUVWXYZABCDE
G | GHIJKLMNOPQRSTUVWXYZABCDEF
H | HIJKLMNOPQRSTUVWXYZABCDEFG
I | IJKLMNOPQRSTUVWXYZABCDEFGH
J | JKLMNOPQRSTUVWXYZABCDEFGHI
K | KLMNOPQRSTUVWXYZABCDEFGHIJ
L | LMNOPQRSTUVWXYZABCDEFGHIJK
M | MNOPQRSTUVWXYZABCDEFGHIJKL
N | NOPQRSTUVWXYZABCDEFGHIJKLM
O | OPQRSTUVWXYZABCDEFGHIJKLMN
P | PQRSTUVWXYZABCDEFGHIJKLMNO
Q | QRSTUVWXYZABCDEFGHIJKLMNOP
R | RSTUVWXYZABCDEFGHIJKLMNOPQ
S | STUVWXYZABCDEFGHIJKLMNOPQR
T | TUVWXYZABCDEFGHIJKLMNOPQRS
U | UVWXYZABCDEFGHIJKLMNOPQRST
V | VWXYZABCDEFGHIJKLMNOPQRSTU
W | WXYZABCDEFGHIJKLMNOPQRSTUV
X | XYZABCDEFGHIJKLMNOPQRSTUVW
Y | YZABCDEFGHIJKLMNOPQRSTUVWX
Z | ZABCDEFGHIJKLMNOPQRSTUVWXY
```

Every row represents a Caesar substitution with a different displacement.

For example, row D corresponds to a displacement of three:

```plaintext
Plaintext:  ABCDEFGHIJKLMNOPQRSTUVWXYZ
Row D:      DEFGHIJKLMNOPQRSTUVWXYZABC
```

The lecture also illustrates the Caesar transformation through a circular encryption disk with a displacement of three.

The key of the Vigenere cipher may be an arbitrary collection of letters, preferably without repeated letters, as stated in the lecture.

*Source: pp. 28–29.*

### **8.2. Encryption Procedure**

The encryption procedure consists of four principal operations:

1. Select or construct a key from a key phrase.
2. Remove spaces from the plaintext.
3. Write the key beneath the plaintext, repeating it as necessary.
4. Encrypt each plaintext letter using the row of the Vigenere square selected by the corresponding key letter.

The process can be represented as:

```plaintext
Plaintext             Repeating key
    |                       |
    v                       v
Plaintext letter        Key letter
    |                       |
    |                       v
    |              Select alphabet row
    |                       |
    +-----------+-----------+
                |
                v
       Vigenere square lookup
                |
                v
          Ciphertext letter
```

*Source: p. 30.*

### **8.3. Complete Encryption Example**

The lecture uses the plaintext:

```plaintext
SOFTWARE CHAIR
```

and the key:

```plaintext
dog
```

After removing spaces and repeating the key, the following arrangement is obtained:

```plaintext
Plaintext:  S O F T W A R E C H A I R
Key:        d o g d o g d o g d o g d
Ciphertext: V C L W K G U S I K O O U
```

The complete ciphertext is:

```plaintext
VCLWKGUSIKOOU
```

The period is three, corresponding to the three-letter repeating key.

The following table expresses the relationship between the key letters and their Caesar displacements:

| Key letter | Displacement |
| ---------- | ------------ |
| D          | 3            |
| O          | 14           |
| G          | 6            |

The same plaintext letter may be encrypted differently depending on its position:

```plaintext
Plaintext A + Key G -> G
Plaintext A + Key O -> O
```

Conversely, different plaintext letters may produce the same ciphertext letter:

```plaintext
Plaintext W + Key O -> K
Plaintext H + Key D -> K
```

The resulting substitution therefore depends on both the plaintext symbol and the corresponding key symbol.

**Source inconsistency:** The auxiliary substitution row at the bottom of page 30 is labeled `d`, but its contents begin with `O P Q R ...`, corresponding to row O of the Vigenere square. The complete encryption example itself is preserved as presented.

*Source: p. 30.*

### **8.4. Mathematical Representation**

The cyclic substitutions represented by the Vigenere square may be expressed by assigning numerical values from 0 to 25 to the letters of the English alphabet.

For a repeating key of period \\(P\\), encryption is represented as:

\\[ c_i=(m_i+k\_{i\bmod P})\bmod26 \\]

where:

- \\(m_i\\) is the numerical representation of the plaintext letter.
- \\(k\_{i\bmod P}\\) is the corresponding numerical key value.
- \\(c_i\\) is the resulting ciphertext letter.
- \\(P\\) is the period.

This notation represents the same sequence of Caesar substitutions illustrated by the lecture.

*Source: pp. 28–30, 34. Formula derived from the illustrated substitution rules.*

### **8.5. Variations of the Vigenere Cipher**

The lecture notes that numerous variations of the Vigenere cipher exist.

These may incorporate:

- Expanded sets of symbols.
- Arbitrary arrangements of symbols within substitution rows.
- Arbitrary structures of cryptographic keys.
- Other modifications of the substitution mechanism.

The Vigenere cipher represents a particular group of polyalphabetic encryption algorithms in which a simple substitution cipher is applied repeatedly using different substitution alphabets.

*Source: p. 31.*

### **8.6. Effect on Letter Frequencies**

The principal objective of polyalphabetic substitution is to modify the frequency characteristics of letters.

A single-substitution cipher preserves the original frequency distribution, whereas a polyalphabetic cipher distributes plaintext letters across several different ciphertext representations.

The lecture illustrates this effect using a frequency histogram of Vigenere-encrypted text.

The resulting distribution differs from the characteristic histogram of ordinary English.

Increasing the period may further flatten the histogram by increasing the number of substitution alphabets participating in encryption.

```plaintext
Simple substitution:

Plaintext E ------> One ciphertext symbol


Polyalphabetic substitution:

                   +--> Ciphertext symbol 1
                   |
Plaintext E -------+--> Ciphertext symbol 2
                   |
                   +--> Ciphertext symbol 3
                   |
                   +--> ...
```

*Source: pp. 31–32.*

### **8.7. Exhaustive Key Search**

When the period of a Vigenere cipher is small, the key can be searched through exhaustive enumeration.

For a period \\(P\\), the number of possible keys constructed from the 26-letter English alphabet is:

\\[ k=26^P \\]

For the three-letter key used in the lecture:

\\[ k=26^3=17\\,576 \\]

The adversary can attempt decryption using candidate keys and determine which key produces meaningful plaintext.

The lecture describes the correct key in this example as the three-letter word that permits meaningful plaintext to be recovered.

This demonstrates that the theoretical key space depends strongly on the period.

*Source: p. 33.*

### **8.8. Statistical Cryptanalysis with a Known Period**

The Vigenere cipher can also be analyzed without exhaustively searching its complete key space.

If the period is known, the ciphertext can be divided into separate sequences according to which key letter was used to encrypt each position.

Suppose that the period is three.

```plaintext
Ciphertext:

C1 C2 C3 C4 C5 C6 C7 C8 C9 ...
```

The ciphertext is reorganized into three rows:

```plaintext
Row 1: C1 C4 C7 C10 ...
Row 2: C2 C5 C8 C11 ...
Row 3: C3 C6 C9 C12 ...
```

The positions within each row were encrypted using the same substitution alphabet.

```plaintext
Original ciphertext
         |
         v
Separate by key position
         |
         +--------------+--------------+
         |              |              |
         v              v              v
       Row 1          Row 2          Row 3
       Key K1         Key K2         Key K3
         |              |              |
         v              v              v
     Frequency      Frequency      Frequency
      analysis       analysis       analysis
         |              |              |
         v              v              v
    Recover K1     Recover K2     Recover K3
         |              |              |
         +--------------+--------------+
                        |
                        v
                  Recovered key
```

Each row can therefore be analyzed as an independent simple substitution cipher.

In the classical Vigenere construction, each row is encrypted using a Caesar cipher. The lecture states that the key may be determined by examining the two or three most frequently occurring letters in each row.

The complexity of the original polyalphabetic transformation is reduced to the analysis of several simpler substitution transformations.

*Source: p. 34.*

### **8.9. Determining an Unknown Period**

When the period is unknown, the adversary must first estimate it before applying the preceding statistical analysis.

The lecture describes three possible approaches.

#### **Sequential Testing**

Test small candidate periods, beginning with two, until an acceptable result is obtained.

```plaintext
Candidate period = 2
         |
         v
Separate ciphertext and analyze
         |
         v
Acceptable result?
         |
     +---+---+
     |       |
    Yes      No
     |       |
     v       v
Use period   Increase candidate period
             and repeat analysis
```

#### **Analysis of Repeated Ciphertext Sequences**

Search the ciphertext for long repeated sequences.

If these sequences correspond to repeated plaintext fragments encrypted using the same portion of the key, the distance between their starting positions should be a multiple of the period.

```plaintext
Ciphertext:

... ABCD .............. ABCD ...
    ^                   ^
    |                   |
    +------ Distance ---+

Distance = Multiple of the key period
```

The distances between repeated sequences may therefore provide information concerning the period.

#### **Known-Plaintext Comparison**

Comparing known plaintext with its corresponding ciphertext can also be highly effective.

Such a comparison provides information about the substitutions performed at particular positions and may reveal the structure of the repeating key.

*Source: p. 35.*

## **9. Transposition Ciphers**

### **9.1. Substitution versus Transposition**

All previously examined ciphers operate primarily by replacing plaintext letters with other symbols.

These methods are collectively classified as substitution ciphers.

An alternative approach is to preserve the original letters but change their order. Such methods are classified as **transposition ciphers**.

```plaintext
Classical encryption
         |
         +-------------------------+
         |                         |
         v                         v
    Substitution              Transposition
         |                         |
Replace the symbols        Rearrange the symbols
```

A substitution cipher changes the representation of letters, whereas a transposition cipher changes their positions.

*Source: p. 36.*

### **9.2. Rectangular Transposition Encryption**

The lecture demonstrates a transposition cipher using a rectangular arrangement of plaintext letters.

The encryption key specifies the number of letters in each row.

The example uses:

```plaintext
Plaintext: Computer Systems and Informatics Department
Key:       5
```

The encryption procedure consists of the following operations:

1. Write the plaintext in rows containing five letters.
2. If the final row contains fewer than five letters, complete it using Z.
3. Read the first column from top to bottom, followed by the second column, and continue until all columns have been read.

The plaintext is arranged as follows:

```plaintext
C O M P U
T E R S Y
S T E M S
A N D I N
F O R M A
T I C S D
E P A R T
M E N T Z
```

The final Z is a supplementary character used to complete the rectangular arrangement.

The reading directions are:

```plaintext
Writing direction:

    C -> O -> M -> P -> U
    T -> E -> R -> S -> Y
    S -> T -> E -> M -> S
    ...


Reading direction:

    C    O    M    P    U
    |    |    |    |    |
    v    v    v    v    v
    T    E    R    S    Y
    |    |    |    |    |
    v    v    v    v    v
    S    T    E    M    S
    |    |    |    |    |
    v    v    v    v    v
    A    N    D    I    N
    |    |    |    |    |
    v    v    v    v    v
    F    O    R    M    A
    |    |    |    |    |
    v    v    v    v    v
    T    I    C    S    D
    |    |    |    |    |
    v    v    v    v    v
    E    P    A    R    T
    |    |    |    |    |
    v    v    v    v    v
    M    E    N    T    Z
```

Reading the columns produces:

```plaintext
Column 1: CTSAFTEM
Column 2: OETNOIPE
Column 3: MREDRCAN
Column 4: PSMIMSRT
Column 5: UYSNADTZ
```

The complete ciphertext is:

```plaintext
CTSAFTEMOETNOIPEMREDRCANPSMIMSRTUYSNADTZ
```

*Source: p. 37.*

### **9.3. Rectangular Transposition Decryption**

Decryption reverses the rectangular rearrangement.

The lecture uses the same key, five.

The decryption procedure is:

1. Divide the ciphertext into five equal rows.
2. Read the first column from top to bottom, followed by subsequent columns.
3. Remove the supplementary Z and restore the spaces.

The ciphertext is arranged as:

```plaintext
C T S A F T E M
O E T N O I P E
M R E D R C A N
P S M I M S R T
U Y S N A D T Z
```

Reading the columns produces:

```plaintext
COMPU
TERSY
STEMS
ANDIN
FORMA
TICSD
EPART
MENTZ
```

The reconstructed text is:

```plaintext
COMPUTERSYSTEMSANDINFORMATICSDEPARTMENTZ
```

After removing the supplementary Z and restoring word boundaries:

```plaintext
Computer Systems and Informatics Department
```

The lecture characterizes this construction as one key and two different algorithms.

*Source: p. 38.*

### **9.4. Using the Same Algorithm with Different Keys**

An alternative construction uses the same rectangular transformation for both encryption and decryption but employs different numerical keys.

The lecture compares this approach with the Caesar cipher, for which the encryption displacement \\(e\\) and decryption displacement \\(d\\) satisfy:

\\[ d=26-e \\]

For rectangular transposition, let:

- \\(N\\) be the total number of letters, including supplementary characters.
- \\(e\\) be the encryption key.
- \\(d\\) be the decryption key.

The keys are related by:

\\[ d=\frac{N}{e} \\]

\\[ e=\frac{N}{d} \\]

Therefore:

\\[ de=N \\]

In the previous example:

\\[ N=40 \\]

\\[ e=5,\qquad d=8 \\]

The encryption transformation operates on a rectangle with five columns, whereas the inverse transformation can employ the same procedure using eight columns.

```plaintext
Encryption arrangement:       Decryption arrangement:

C O M P U                     C T S A F T E M
T E R S Y                     O E T N O I P E
S T E M S                     M R E D R C A N
A N D I N                     P S M I M S R T
F O R M A                     U Y S N A D T Z
T I C S D
E P A R T
M E N T Z

8 rows x 5 columns            5 rows x 8 columns

             5 x 8 = 40
```

The same rearrangement principle can thus be used with complementary dimensions.

*Source: p. 39.*

### **9.5. Cryptanalysis of Rectangular Transposition**

The lecture raises the question of how cryptographically resistant the rectangular transposition cipher is and how its key may be determined.

A significant restriction follows from its rectangular structure:

**The key must be a divisor of the number of letters in the ciphertext.**

Consequently, for a ciphertext of known length \\(N\\), the adversary need only consider candidate rectangular dimensions satisfying:

\\[ ed=N \\]

The lecture also raises two further questions:

- What other variants of transposition encryption are possible?
- Is it effective to apply the same transposition cipher twice?

These questions are presented as topics for discussion rather than fully resolved problems.

*Source: p. 40.*

## **10. Scytale Cipher**

The Scytale, written as *Skytale* in the lecture, is a physical implementation of transposition encryption.

A strip containing written information is wrapped around a cylindrical object. The arrangement of the letters changes depending on whether the strip is wrapped around the cylinder or removed from it.

The lecture illustrates this method using the plaintext:

```plaintext
Christian Armenia
```

and the ciphertext:

```plaintext
AAIITNSEIMRRHACN
```

The letters visible along the illustrated cylinder form the following approximate arrangement:

```plaintext
       Wrapped strip

          C  N
          H  A
          R  R
          I  M
          S  E
          T  N
          I  I
          A  A
```

Reading the first visible vertical sequence and then the second produces:

```plaintext
CHRISTIA + NARMENIA

CHRISTIANARMENIA
```

The underlying operation rearranges the letters rather than replacing them.

The conceptual transformation is:

```plaintext
Plaintext
    |
    v
Arrange letters on wrapped strip
    |
    v
Remove strip from cylinder
    |
    v
Transposed ciphertext
```

The lecture raises two questions concerning the method:

1. What constitutes the encryption key?
2. How can the key be determined?

A tapered object and alternative strip arrangements are illustrated in connection with these questions, suggesting an investigation of the relationship between the physical dimensions of the object and the resulting arrangement of letters.

The lecture does not provide an explicit mathematical key-recovery procedure for this example.

*Source: p. 41.*

## **11. Superencryption**

### **11.1. General Principle**

Cryptographic resistance may be increased by combining two or more encryption algorithms.

The lecture refers to this approach as **superencryption**.

Rather than relying on a single transformation, the plaintext is processed sequentially using several encryption algorithms and different keys.

```plaintext
Plaintext
    |
    v
+------------------+
| Encryption A    | <-- Key A
+------------------+
    |
    v
Intermediate ciphertext
    |
    v
+------------------+
| Encryption B    | <-- Key B
+------------------+
    |
    v
Intermediate ciphertext
    |
    v
+------------------+
| Encryption C    | <-- Key C
+------------------+
    |
    v
Final ciphertext
```

The lecture identifies the following algorithms as examples of transformations that may be combined:

1. Simple substitution cipher.
2. Transposition cipher.
3. Playfair cipher.
4. Other encryption algorithms.

Group encryption is also identified as a possibility.

The fundamental idea is to obtain a comparatively stronger cipher by combining multiple simpler ciphers.

*Source: p. 42.*

### **11.2. Combined Substitution and Transposition**

The lecture illustrates superencryption using the plaintext:

```plaintext
Christian Armenia
```

The first stage applies the simple substitution cipher introduced earlier.

Its key is:

```plaintext
Plaintext:  ABCDEFGHIJKLMNOPQRSTUVWXYZ
Ciphertext: STAENGIRUVYOFMBCDHJKLPQWXZ
```

The first encryption stage produces:

```plaintext
Plaintext:   C H R I S T I A N A R M E N I A
Ciphertext:  A R H U J K U S M S H F N M U S
```

The intermediate ciphertext is:

```plaintext
ARHUJKUSMSHFNMUS
```

This ciphertext becomes the plaintext of the second encryption stage.

The second stage applies rectangular transposition with a key of five.

The intermediate text is arranged into rows, with supplementary Z characters completing the rectangle:

```plaintext
A R H U J
K U S M S
H F N M U
S Z Z Z Z
```

Reading the columns produces:

```plaintext
Column 1: AKHS
Column 2: RUFZ
Column 3: HSNZ
Column 4: UMMZ
Column 5: JSUZ
```

The final ciphertext is:

```plaintext
AKHSRUFZHSNZUMMZJSUZ
```

The complete superencryption process is:

```plaintext
CHRISTIANARMENIA
        |
        v
Simple substitution
        |
        v
ARHUJKUSMSHFNMUS
        |
        v
Transposition, key = 5
        |
        v
AKHSRUFZHSNZUMMZJSUZ
```

This example demonstrates how the output of one cryptographic transformation may become the input of another transformation.

*Source: p. 43.*

## **12. Feistel Network**

### **12.1. Relationship to Superencryption**

The lecture states that many modern cryptographic systems are based on the idea of superencryption.

One of the most widespread means of combining cryptographic transformations is the **Feistel network**.

A Feistel network repeatedly processes a block of data through a sequence of transformations using corresponding round keys.

*Source: p. 44.*

### **12.2. Feistel Round Structure**

The input block is divided into two equal halves:

\\[ L_i,\qquad R_i \\]

where \\(L_i\\) and \\(R_i\\) represent the left and right halves at stage \\(i\\).

The right half is processed by an encryption transformation \\(E\\), controlled by the corresponding key \\(K_i\\).

The transformation's output is combined with the left half using XOR.

The resulting value becomes the new right half, while the previous right half becomes the new left half.

The lecture defines these operations as:

\\[ R\_{i+1}=E\_{K_i}(R_i)\oplus L_i \\]

\\[ L\_{i+1}=R_i \\]

The structure of a Feistel round is:

```plaintext
       L[i]                       R[i]
         |                          |
         |                          +----------+
         |                          |          |
         |          K[i]            |          |
         |            |             |          |
         |            v             v          |
         |       +---------------------+       |
         |       |  Transformation E  |       |
         |       +---------------------+       |
         |                 |                   |
         v                 v                   |
      +-----------------------+                |
      |          XOR          |                |
      +-----------------------+                |
                  |                            |
                  |         +------------------+
                  |         |
                  v         v

              R[i+1]     L[i+1]
```

Equivalently, with the resulting halves displayed in their original left-to-right order:

```plaintext
L[i+1] = R[i]

R[i+1] = L[i] XOR E(K[i], R[i])
```

The operations are repeated across successive rounds.

*Source: p. 44.*

### **12.3. Decryption**

During decryption, the round keys are applied in reverse order.

For a structure containing \\(n\\) rounds:

```plaintext
Encryption:

K1 -> K2 -> K3 -> ... -> Kn


Decryption:

Kn -> ... -> K3 -> K2 -> K1
```

The lecture identifies the reversed order of the keys as the essential distinction between the encryption and decryption procedures within the Feistel structure.

*Source: p. 44.*

## **13. General Conclusions Concerning Cryptographic Strength**

The lecture concludes by examining the factors that affect an adversary's ability to conduct a successful cryptanalytic attack.

Four principal observations are formulated.

### **13.1. Ciphertext May Be Read Without the Key**

Under certain conditions, encrypted information may be recovered without possessing the original encryption key.

The preceding examples demonstrate that properties such as letter frequencies, repeated sequences, known plaintext, and structural restrictions on keys may provide alternative means of recovering information.

### **13.2. Irregular Data Is Easier to Protect**

According to the lecture, irregular data is easier to encrypt reliably.

Data possessing recognizable statistical regularities provides information that may be exploited during cryptanalysis.

### **13.3. Short Messages Are Easier to Protect**

The lecture states that shorter texts are easier to encrypt reliably.

Longer messages may provide the adversary with more material for statistical investigation.

### **13.4. Repeated Key Usage Increases Security Requirements**

The greater the quantity of text encrypted using the same key, the stronger the cryptosystem must be.

This observation emphasizes the relationship between cryptographic strength, the amount of available ciphertext, and the repeated application of a particular key.

*Source: p. 45. These conclusions preserve the lecture's generalizations rather than replacing them with independently verified modern security claims.*

## **14. Comparative Overview**

The development of the examined algorithms can be understood as a sequence of attempts to modify, conceal, or complicate the statistical and structural relationships between plaintext and ciphertext.

| Cipher                    | Transformation unit       | Key representation            | Principal mechanism                                   |
| ------------------------- | ------------------------- | ----------------------------- | ----------------------------------------------------- |
| Caesar                    | Individual letter         | Numerical displacement        | Cyclic substitution                                   |
| Simple substitution       | Individual letter         | Alphabet permutation          | Fixed substitution                                    |
| Pair substitution         | Letter pair               | Pair correspondence table     | Substitution of letter pairs                          |
| Playfair                  | Letter pair               | 5 x 5 matrix                  | Position-dependent pair substitution                  |
| Homophonic                | Individual letter         | Expanded correspondence table | Multiple ciphertext representations                   |
| Vigenere                  | Individual letter         | Repeating letter sequence     | Multiple substitution alphabets                       |
| Rectangular transposition | Message                   | Number of columns             | Rearrangement of letters                              |
| Scytale                   | Message                   | Physical arrangement          | Rearrangement using a wrapped strip                   |
| Superencryption           | Message                   | Multiple keys                 | Sequential encryption transformations                 |
| Feistel network           | Block divided into halves | Round keys                    | Repeated transformations, XOR, and exchange of halves |

The corresponding key-space expressions provided by the lecture are:

| Cipher                                | Number of possible keys |
| ------------------------------------- | ----------------------- |
| Caesar, nonzero displacement          | 25                      |
| Simple substitution                   | \\(26!\\)               |
| Unrestricted letter-pair substitution | \\(676!\\)              |
| Playfair                              | \\(25!\\)               |
| Vigenere, period \\(P\\)              | \\(26^P\\)              |
| Vigenere, period 3                    | \\(17\\,576\\)          |

The lecture demonstrates that increasing the theoretical number of possible keys does not necessarily eliminate effective cryptanalytic methods. Statistical characteristics, repeated substitutions, known plaintext, and structural properties may allow an adversary to recover information without enumerating the entire key space.

*Source: pp. 1–45.*

**Source fidelity note:** All 45 pages of `CRYPTO_2.pdf` have been reviewed. The numerical tables, substitution alphabets, worked encryption and decryption examples, key-space estimates, cryptanalytic procedures, and concluding observations have been preserved.

The following editorial decisions were made during refactoring:

- All diagrams have been reconstructed using strict ASCII characters.
- Statistical histograms have been represented through their numerical data and qualitative findings rather than inventing exact bar values where none were supplied.
- Mathematical notation has been introduced where it directly expresses the transformations illustrated in the lecture.
- The inconsistent row label in the Vigenere example has been explicitly identified.
- Unanswered discussion questions have been retained without introducing external solutions.
- Repeated material and decorative illustrations have been omitted.

No external research or independent factual corrections have been incorporated.
