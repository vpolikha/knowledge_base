# **Fundamentals of Cryptography and Information Protection**

**Source:** `CRYPTO_1.pdf`\
**Original language:** Armenian\
**Source scope:** Pages 1–37\
**Document type:** Source-based essay

## **1. Information Protection**

Information protection is concerned with preserving information against undesirable external influences during its storage and transmission. Information exchanged between computer systems or stored on physical media may become accessible to unauthorized individuals.

The lecture distinguishes three principal areas of information protection:

| Method                                           | Purpose                                                         |
| ------------------------------------------------ | --------------------------------------------------------------- |
| Noise stability and Error-Correcting Codes (ECC) | Protection against errors and interference                      |
| Cryptography                                     | Protection of information through cryptographic transformations |
| Steganography                                    | Concealment of information                                      |

An important distinction exists between encoding and encryption. Encoding represents information in a form accessible to anyone familiar with the encoding rules, whereas encryption is intended to make information accessible only to authorized individuals.

Encryption does not necessarily prevent unauthorized individuals from obtaining transmitted or stored information. Its purpose is to prevent them from understanding the protected information's contents.

*Source: pp. 2–3, 7.*

## **2. Cryptology, Cryptography, and Cryptanalysis**

Cryptology is the broader discipline encompassing cryptography and cryptanalysis.

```plaintext
                  Cryptology
                      |
          +-----------+-----------+
          |                       |
     Cryptography            Cryptanalysis
```

**Cryptography** encompasses methods and algorithms for protecting information, authenticating its source, and controlling its integrity.

**Cryptanalysis** concerns obtaining the original information contained in encrypted messages.

Cryptology has a history extending over centuries. However, the importance of cryptographic methods in information systems has increased substantially for two principal reasons:

- The widespread adoption of computer networks and the Internet.
- The development of powerful computers, network computing, and cluster computing technologies.

Increasing computational capabilities have made it possible to break many cryptographic systems that had previously been considered practically unbreakable.

*Source: pp. 4–5.*

### **2.1. Security in Electronic Commerce**

Electronic commerce and electronic transaction systems require several fundamental security guarantees:

| Requirement     | Purpose                                                                                  |
| --------------- | ---------------------------------------------------------------------------------------- |
| Confidentiality | Protecting information against unauthorized disclosure                                   |
| Authentication  | Establishing the authenticity of the sender and the message                              |
| Non-repudiation | Preventing participants from denying previously performed transactions or communications |

Traditional communication systems employ handwritten signatures as a means of establishing authenticity. Information systems employ digital signatures to provide corresponding functionality in electronic environments.

*Source: p. 6.*

## **3. Fundamental Concepts of Cryptography**

A cryptographic system transforms an original message into a protected representation and subsequently enables an authorized recipient to recover the original message.

\#chatgpt-mermaid-\_r_1bo\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_1bo\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_1bo\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_1bo\_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-\_r_1bo\_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1bo\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_1bo\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_1bo\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_1bo\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_1bo\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_1bo\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_1bo\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1bo\_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1bo\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_1bo\_ p{margin:0;}#chatgpt-mermaid-\_r_1bo\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1bo\_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1bo\_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1bo\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_1bo\_ .label text,#chatgpt-mermaid-\_r_1bo\_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1bo\_ .node rect,#chatgpt-mermaid-\_r_1bo\_ .node circle,#chatgpt-mermaid-\_r_1bo\_ .node ellipse,#chatgpt-mermaid-\_r_1bo\_ .node polygon,#chatgpt-mermaid-\_r_1bo\_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-\_r_1bo\_ .rough-node .label text,#chatgpt-mermaid-\_r_1bo\_ .node .label text,#chatgpt-mermaid-\_r_1bo\_ .image-shape .label,#chatgpt-mermaid-\_r_1bo\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_1bo\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_1bo\_ .rough-node .label,#chatgpt-mermaid-\_r_1bo\_ .node .label,#chatgpt-mermaid-\_r_1bo\_ .image-shape .label,#chatgpt-mermaid-\_r_1bo\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_1bo\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_1bo\_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1bo\_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1bo\_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-\_r_1bo\_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-\_r_1bo\_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-\_r_1bo\_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_1bo\_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_1bo\_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-\_r_1bo\_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-\_r_1bo\_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1bo\_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1bo\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_1bo\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1bo\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_1bo\_ .icon-shape,#chatgpt-mermaid-\_r_1bo\_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-\_r_1bo\_ .icon-shape p,#chatgpt-mermaid-\_r_1bo\_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-\_r_1bo\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_1bo\_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_1bo\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_1bo\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_1bo\_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-\_r_1bo\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_1bo\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_1bo\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_1bo\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1bo\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_1bo\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_1bo\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_1bo\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1bo\_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-\_r_1bo\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_1bo\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1bo\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_1bo\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_1bo\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1bo\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_1bo\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1bo\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_1bo\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_1bo\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_1bo\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_1bo\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-\_r_1bo\_ .node rect,#chatgpt-mermaid-\_r_1bo\_ .node circle,#chatgpt-mermaid-\_r_1bo\_ .node ellipse,#chatgpt-mermaid-\_r_1bo\_ .node polygon,#chatgpt-mermaid-\_r_1bo\_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_1bo\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_1bo\_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-\_r_1bo\_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_1bo\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1bo\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}PlaintextEncryptionEncryption keyCiphertextDecryptionDecryption keyRecovered plaintext

*Source: p. 8.*

### **3.1. Basic Terminology**

| Term         | Definition                                                                                                                                                                            |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Alphabet     | A finite set of symbols used to encode information.                                                                                                                                   |
| Text         | An ordered collection of elements belonging to an alphabet.                                                                                                                           |
| Cipher       | A set of reversible transformations mapping plaintext data onto encrypted data, determined by a cryptographic transformation algorithm and a key.                                     |
| Algorithm    | A rule governing the construction and application of a cipher.                                                                                                                        |
| Encryption   | A transformation that replaces an original plaintext with ciphertext.                                                                                                                 |
| Decryption   | The inverse process of encryption.                                                                                                                                                    |
| Key          | A particular configuration of the parameters of a cryptographic transformation algorithm, selecting one transformation from the possible alternatives. A key may be secret or public. |
| Cryptosystem | The complete collection of algorithms, keys, and other means required for encrypting and decrypting messages.                                                                         |
| Adversary    | An external party attempting to discover or modify the contents of a message.                                                                                                         |
| Attack       | The actions performed by an adversary against a cryptosystem.                                                                                                                         |

*Source: pp. 9–10.*

### **3.2. Cryptographic Strength**

**Cryptographic strength** is a fundamental characteristic of a cipher or cryptosystem describing its resistance to being broken through cryptanalytic methods.

A cryptosystem is considered broken when an adversary discovers a practical method for determining its decryption key.

The adversary's objective is to obtain the decryption key. If successful, the adversary acquires the same knowledge as the legitimate recipient of the message.

Consequently, protecting the transmission and storage of cryptographic keys is one of the most important components of a cryptosystem.

*Source: p. 11.*

## **4. Classification of Cryptosystems**

Cryptosystems are classified into two principal categories according to the relationship between their encryption and decryption keys:

1. Symmetric cryptosystems.
2. Asymmetric cryptosystems.

These systems may also be combined into hybrid cryptosystems.

*Source: pp. 12–18.*

### **4.1. Symmetric Cryptosystems**

In a conventional or symmetric cryptosystem, the decryption key can be easily derived from the encryption key. The encryption and decryption processes commonly employ the same secret key.

\#chatgpt-mermaid-\_r_1bv\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_1bv\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_1bv\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_1bv\_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-\_r_1bv\_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1bv\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_1bv\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_1bv\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_1bv\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_1bv\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_1bv\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_1bv\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1bv\_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1bv\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_1bv\_ p{margin:0;}#chatgpt-mermaid-\_r_1bv\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1bv\_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1bv\_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1bv\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_1bv\_ .label text,#chatgpt-mermaid-\_r_1bv\_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1bv\_ .node rect,#chatgpt-mermaid-\_r_1bv\_ .node circle,#chatgpt-mermaid-\_r_1bv\_ .node ellipse,#chatgpt-mermaid-\_r_1bv\_ .node polygon,#chatgpt-mermaid-\_r_1bv\_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-\_r_1bv\_ .rough-node .label text,#chatgpt-mermaid-\_r_1bv\_ .node .label text,#chatgpt-mermaid-\_r_1bv\_ .image-shape .label,#chatgpt-mermaid-\_r_1bv\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_1bv\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_1bv\_ .rough-node .label,#chatgpt-mermaid-\_r_1bv\_ .node .label,#chatgpt-mermaid-\_r_1bv\_ .image-shape .label,#chatgpt-mermaid-\_r_1bv\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_1bv\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_1bv\_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1bv\_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1bv\_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-\_r_1bv\_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-\_r_1bv\_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-\_r_1bv\_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_1bv\_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_1bv\_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-\_r_1bv\_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-\_r_1bv\_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1bv\_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1bv\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_1bv\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1bv\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_1bv\_ .icon-shape,#chatgpt-mermaid-\_r_1bv\_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-\_r_1bv\_ .icon-shape p,#chatgpt-mermaid-\_r_1bv\_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-\_r_1bv\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_1bv\_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_1bv\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_1bv\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_1bv\_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-\_r_1bv\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_1bv\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_1bv\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_1bv\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1bv\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_1bv\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_1bv\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_1bv\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1bv\_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-\_r_1bv\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_1bv\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1bv\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_1bv\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_1bv\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1bv\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_1bv\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1bv\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_1bv\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_1bv\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_1bv\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_1bv\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-\_r_1bv\_ .node rect,#chatgpt-mermaid-\_r_1bv\_ .node circle,#chatgpt-mermaid-\_r_1bv\_ .node ellipse,#chatgpt-mermaid-\_r_1bv\_ .node polygon,#chatgpt-mermaid-\_r_1bv\_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_1bv\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_1bv\_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-\_r_1bv\_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_1bv\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1bv\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}PlaintextEncryptionCiphertextDecryptionPlaintextShared secret key

The sender and recipient must both possess the required secret key.

#### **Advantages and Disadvantages**

| Advantages            | Disadvantages                                                       |
| --------------------- | ------------------------------------------------------------------- |
| High processing speed | The secret key must be known to both the sender and recipient       |
| Simplicity            | Complicated key-management procedures                               |
|                       | The requirement for a physically protected key-transmission channel |

The principal difficulty associated with symmetric cryptosystems is therefore not limited to encryption itself. It also concerns the secure distribution and management of secret keys.

*Source: pp. 13–14.*

### **4.2. Asymmetric Cryptosystems**

An asymmetric, or public-key, cryptosystem uses distinct keys for encryption and decryption.

The encryption key is public, whereas the decryption key remains secret. According to the lecture, it must be impossible in practical terms to derive the decryption key from the encryption key.

\#chatgpt-mermaid-\_r_1c6\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_1c6\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_1c6\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_1c6\_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-\_r_1c6\_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1c6\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_1c6\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_1c6\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_1c6\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_1c6\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_1c6\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_1c6\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1c6\_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1c6\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_1c6\_ p{margin:0;}#chatgpt-mermaid-\_r_1c6\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1c6\_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1c6\_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1c6\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_1c6\_ .label text,#chatgpt-mermaid-\_r_1c6\_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1c6\_ .node rect,#chatgpt-mermaid-\_r_1c6\_ .node circle,#chatgpt-mermaid-\_r_1c6\_ .node ellipse,#chatgpt-mermaid-\_r_1c6\_ .node polygon,#chatgpt-mermaid-\_r_1c6\_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-\_r_1c6\_ .rough-node .label text,#chatgpt-mermaid-\_r_1c6\_ .node .label text,#chatgpt-mermaid-\_r_1c6\_ .image-shape .label,#chatgpt-mermaid-\_r_1c6\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_1c6\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_1c6\_ .rough-node .label,#chatgpt-mermaid-\_r_1c6\_ .node .label,#chatgpt-mermaid-\_r_1c6\_ .image-shape .label,#chatgpt-mermaid-\_r_1c6\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_1c6\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_1c6\_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1c6\_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1c6\_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-\_r_1c6\_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-\_r_1c6\_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-\_r_1c6\_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_1c6\_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_1c6\_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-\_r_1c6\_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-\_r_1c6\_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1c6\_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1c6\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_1c6\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1c6\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_1c6\_ .icon-shape,#chatgpt-mermaid-\_r_1c6\_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-\_r_1c6\_ .icon-shape p,#chatgpt-mermaid-\_r_1c6\_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-\_r_1c6\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_1c6\_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_1c6\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_1c6\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_1c6\_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-\_r_1c6\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_1c6\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_1c6\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_1c6\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1c6\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_1c6\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_1c6\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_1c6\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1c6\_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-\_r_1c6\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_1c6\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1c6\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_1c6\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_1c6\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1c6\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_1c6\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1c6\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_1c6\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_1c6\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_1c6\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_1c6\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-\_r_1c6\_ .node rect,#chatgpt-mermaid-\_r_1c6\_ .node circle,#chatgpt-mermaid-\_r_1c6\_ .node ellipse,#chatgpt-mermaid-\_r_1c6\_ .node polygon,#chatgpt-mermaid-\_r_1c6\_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_1c6\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_1c6\_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-\_r_1c6\_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_1c6\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1c6\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}PlaintextEncryptionPublic keyCiphertextDecryptionSecret keyPlaintext

#### **Advantages and Disadvantages**

| Advantages                                     | Disadvantages                                |
| ---------------------------------------------- | -------------------------------------------- |
| Reduction in the number of required keys       | Lower processing speed                       |
| Arbitrary key length, as stated in the lecture | Significant computational power requirements |

Asymmetric cryptosystems reduce difficulties associated with distributing secret keys but require greater computational resources than symmetric cryptosystems.

*Source: pp. 15–16.*

### **4.3. Hybrid Cryptosystems**

A hybrid cryptosystem combines symmetric and asymmetric encryption within a single information-protection system.

The message itself is encrypted using a symmetric secret key. This secret key is subsequently encrypted using a public key. Both encrypted components are transmitted together.

#### **Message Transmission**

\#chatgpt-mermaid-\_r_1cp\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_1cp\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_1cp\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_1cp\_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-\_r_1cp\_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1cp\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_1cp\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_1cp\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_1cp\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_1cp\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_1cp\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_1cp\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1cp\_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1cp\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_1cp\_ p{margin:0;}#chatgpt-mermaid-\_r_1cp\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1cp\_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1cp\_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1cp\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_1cp\_ .label text,#chatgpt-mermaid-\_r_1cp\_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1cp\_ .node rect,#chatgpt-mermaid-\_r_1cp\_ .node circle,#chatgpt-mermaid-\_r_1cp\_ .node ellipse,#chatgpt-mermaid-\_r_1cp\_ .node polygon,#chatgpt-mermaid-\_r_1cp\_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-\_r_1cp\_ .rough-node .label text,#chatgpt-mermaid-\_r_1cp\_ .node .label text,#chatgpt-mermaid-\_r_1cp\_ .image-shape .label,#chatgpt-mermaid-\_r_1cp\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_1cp\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_1cp\_ .rough-node .label,#chatgpt-mermaid-\_r_1cp\_ .node .label,#chatgpt-mermaid-\_r_1cp\_ .image-shape .label,#chatgpt-mermaid-\_r_1cp\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_1cp\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_1cp\_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1cp\_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1cp\_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-\_r_1cp\_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-\_r_1cp\_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-\_r_1cp\_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_1cp\_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_1cp\_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-\_r_1cp\_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-\_r_1cp\_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1cp\_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1cp\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_1cp\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1cp\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_1cp\_ .icon-shape,#chatgpt-mermaid-\_r_1cp\_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-\_r_1cp\_ .icon-shape p,#chatgpt-mermaid-\_r_1cp\_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-\_r_1cp\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_1cp\_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_1cp\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_1cp\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_1cp\_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-\_r_1cp\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_1cp\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_1cp\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_1cp\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1cp\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_1cp\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_1cp\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_1cp\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1cp\_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-\_r_1cp\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_1cp\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1cp\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_1cp\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_1cp\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1cp\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_1cp\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1cp\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_1cp\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_1cp\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_1cp\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_1cp\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-\_r_1cp\_ .node rect,#chatgpt-mermaid-\_r_1cp\_ .node circle,#chatgpt-mermaid-\_r_1cp\_ .node ellipse,#chatgpt-mermaid-\_r_1cp\_ .node polygon,#chatgpt-mermaid-\_r_1cp\_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_1cp\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_1cp\_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-\_r_1cp\_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_1cp\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1cp\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}PlaintextSymmetric encryptionSecret keyEncrypted messageAsymmetric encryptionPublic keyEncrypted secret keyCombined encrypted package

The transmission procedure consists of the following operations:

1. Encrypt the plaintext using a symmetric secret key.
2. Encrypt the secret key using a public key.
3. Combine the encrypted message and the encrypted secret key.
4. Transmit the resulting package to the recipient.

#### **Message Reception**

\#chatgpt-mermaid-\_r_1d0\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_1d0\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_1d0\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_1d0\_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-\_r_1d0\_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1d0\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_1d0\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_1d0\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_1d0\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_1d0\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_1d0\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_1d0\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1d0\_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1d0\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_1d0\_ p{margin:0;}#chatgpt-mermaid-\_r_1d0\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1d0\_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1d0\_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1d0\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_1d0\_ .label text,#chatgpt-mermaid-\_r_1d0\_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1d0\_ .node rect,#chatgpt-mermaid-\_r_1d0\_ .node circle,#chatgpt-mermaid-\_r_1d0\_ .node ellipse,#chatgpt-mermaid-\_r_1d0\_ .node polygon,#chatgpt-mermaid-\_r_1d0\_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-\_r_1d0\_ .rough-node .label text,#chatgpt-mermaid-\_r_1d0\_ .node .label text,#chatgpt-mermaid-\_r_1d0\_ .image-shape .label,#chatgpt-mermaid-\_r_1d0\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_1d0\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_1d0\_ .rough-node .label,#chatgpt-mermaid-\_r_1d0\_ .node .label,#chatgpt-mermaid-\_r_1d0\_ .image-shape .label,#chatgpt-mermaid-\_r_1d0\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_1d0\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_1d0\_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1d0\_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1d0\_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-\_r_1d0\_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-\_r_1d0\_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-\_r_1d0\_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_1d0\_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_1d0\_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-\_r_1d0\_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-\_r_1d0\_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1d0\_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1d0\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_1d0\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1d0\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_1d0\_ .icon-shape,#chatgpt-mermaid-\_r_1d0\_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-\_r_1d0\_ .icon-shape p,#chatgpt-mermaid-\_r_1d0\_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-\_r_1d0\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_1d0\_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_1d0\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_1d0\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_1d0\_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-\_r_1d0\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_1d0\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_1d0\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_1d0\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1d0\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_1d0\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_1d0\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_1d0\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1d0\_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-\_r_1d0\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_1d0\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1d0\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_1d0\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_1d0\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1d0\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_1d0\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1d0\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_1d0\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_1d0\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_1d0\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_1d0\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-\_r_1d0\_ .node rect,#chatgpt-mermaid-\_r_1d0\_ .node circle,#chatgpt-mermaid-\_r_1d0\_ .node ellipse,#chatgpt-mermaid-\_r_1d0\_ .node polygon,#chatgpt-mermaid-\_r_1d0\_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_1d0\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_1d0\_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-\_r_1d0\_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_1d0\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1d0\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Received encrypted packageEncrypted secret keyEncrypted messageKey decryptionPrivate keyRecovered symmetric keySymmetric decryptionRecovered plaintext

The recipient first separates the encrypted secret key from the encrypted message. The secret key is recovered through asymmetric decryption and subsequently used to decrypt the message itself.

The hybrid approach combines the processing efficiency of symmetric cryptosystems with the key-distribution capabilities of asymmetric cryptosystems.

*Source: pp. 17–18.*

### **4.4. Key Management**

The fundamental practical problem associated with cryptosystems is **key management**.

Key management encompasses the entire life cycle of cryptographic keys:

- Generation.
- Distribution.
- Storage.
- Replacement.
- Destruction.

The appropriate choice of cryptosystem depends on the intended application. For example, the lecture identifies symmetric cryptosystems as suitable for protecting information intended exclusively for personal use.

*Source: p. 19.*

## **5. Guaranteed Message Delivery**

An important problem in cryptographic communication is ensuring that a message reaches its intended recipient securely without exposing the participants' secret keys.

The lecture presents a situation governed by two conditions:

1. The sender is unwilling to disclose their encryption key to the recipient.
2. A third party must be unable to obtain either the sender's or the recipient's key.

The proposed conceptual solution is illustrated using a container protected by two independent locks. Each participant possesses a separate lock and the corresponding key.

### **5.1. Independent-Lock Message Transmission**

The sender places the message inside a container and secures it with their own lock.

The recipient receives the locked container and attaches a second lock without removing the sender's lock. The container is then returned to the sender.

The sender removes their own lock while leaving the recipient's lock in place and sends the container back to the recipient.

Finally, the recipient removes their own lock and obtains the message.

```plaintext
Sender                             Recipient

Message
   |
Apply sender's lock
   |
   +-----------------------------> Receive container
                                          |
                                   Apply recipient's lock
                                          |
Receive container <-----------------------+
   |
Remove sender's lock
   |
   +-----------------------------> Receive container
                                          |
                                   Remove recipient's lock
                                          |
                                        Message
```

The container remains protected by at least one lock throughout its transmission. Neither participant needs to disclose their individual key.

The illustration presents the conceptual principle of independently applicable protection mechanisms. The lecture does not specify a concrete cryptographic algorithm implementing these operations.

*Source: pp. 20–21.*

## **6. Requirements for Cryptosystems**

The lecture formulates a collection of generally accepted requirements for cryptographic information-protection systems.

These requirements concern resistance to cryptanalysis, computational complexity, key sensitivity, algorithm structure, and the relationship between plaintext and ciphertext.

### **6.1. Decryption-Key Requirement**

Ciphertext should be readable only when the corresponding decryption key is available.

Possession of ciphertext alone should not enable an unauthorized individual to recover the original information.

*Source: p. 22.*

### **6.2. Resistance to Key Recovery**

The number of operations required to determine the encryption key from a ciphertext fragment and its corresponding plaintext should not be smaller than the total number of possible keys.

A cryptosystem should therefore resist attempts to recover its key even when the adversary possesses corresponding plaintext and ciphertext.

The computational effort required by such an attack should be comparable to an exhaustive examination of the key space.

*Source: p. 22.*

### **6.3. Computational Complexity of Exhaustive Search**

The number of operations required to decrypt information by exhaustively testing possible keys should have a strict lower-bound estimate.

The corresponding computational requirements should exceed the capabilities of contemporary computer systems.

Cryptographic resistance must consequently be considered in relation to the computational resources available to an adversary.

*Source: p. 23.*

### **6.4. Independence from Algorithm Secrecy**

Knowledge of the encryption algorithm should not affect the cryptographic strength of the system.

The confidentiality of information should depend on the secrecy of cryptographic keys rather than the secrecy of the encryption algorithm.

An adversary may possess detailed knowledge of how the cryptosystem operates without necessarily being able to decrypt protected messages.

*Source: pp. 23, 26.*

### **6.5. Key Sensitivity**

A minor modification of the encryption key should produce substantial changes in the appearance of the resulting ciphertext.

Similar encryption keys should therefore produce significantly different encrypted representations of the same information.

*Source: p. 24.*

### **6.6. Stability of Algorithm Structure**

The structural elements of the encryption algorithm should remain unchanged.

The structure of the cryptographic transformation should not require modification whenever a different key is selected.

*Source: p. 24.*

### **6.7. Preservation of Text Length**

The lecture specifies that the length of ciphertext should equal the length of the corresponding plaintext.

\\[ |C|=|M| \\]

where:

- \\(M\\) is the plaintext.
- \\(C\\) is the ciphertext.
- \\(|M|\\) and \\(|C|\\) denote their respective lengths.

*Source: p. 24.*

### **6.8. Security of All Possible Keys**

Every possible key should provide reliable information protection.

The cryptosystem should not depend on selecting only particular keys from its available key space to achieve the required level of protection.

*Source: p. 25.*

### **6.9. Independence from Key-Length Modification**

Changing the length of the cryptographic key should not result in a qualitative deterioration of the encryption algorithm.

According to the lecture, satisfying these requirements makes it possible to construct efficient and sufficiently cryptographically resistant information-security systems.

*Source: p. 25.*

### **6.10. Summary of Cryptosystem Requirements**

| Requirement                  | Description                                                                             |
| ---------------------------- | --------------------------------------------------------------------------------------- |
| Decryption-key dependence    | Ciphertext is readable only with the required decryption key.                           |
| Resistance to key recovery   | Recovering the key should require computational effort comparable to exhaustive search. |
| Exhaustive-search complexity | The required computational resources should exceed available capabilities.              |
| Algorithm publicity          | Knowledge of the algorithm should not reduce cryptographic strength.                    |
| Key sensitivity              | Small key changes should produce substantial ciphertext changes.                        |
| Structural stability         | The algorithm's structural elements should remain unchanged.                            |
| Length preservation          | Plaintext and ciphertext should have equal lengths.                                     |
| Key-space security           | Every possible key should provide reliable protection.                                  |
| Key-length flexibility       | Changing key length should not qualitatively degrade the algorithm.                     |

*Source: pp. 22–25. These requirements reproduce the lecture's formulation.*

## **7. Evaluation of Cryptographic Strength**

### **7.1. Assumptions About the Adversary**

When evaluating cryptographic strength, it should be assumed that an adversary possesses the maximum possible amount of information concerning the cryptosystem.

The security of the system should be determined exclusively by the secrecy of its key.

Replacing an encryption algorithm and modifying its implementation mechanisms may be expensive and time-consuming. Therefore, the security of a cryptosystem should not depend on an element that cannot be rapidly replaced following the disclosure of confidential information.

*Source: p. 26.*

### **7.2. Selecting a Cryptosystem**

Numerous cryptographic systems exist, differing in their complexity and degree of protection.

The most appropriate cryptosystem is not necessarily the most complicated or computationally expensive one. According to the lecture, the optimal system is the least expensive system capable of providing the required cryptographic strength.

Consequently, cryptographic strength should be evaluated in relation to the protection requirements of the information system.

The design of security systems should be accompanied by a justified quantitative evaluation of their cryptographic strength.

*Source: p. 27.*

### **7.3. Worst-Case Evaluation Model**

The lecture recommends evaluating cryptosystems under unfavorable conditions, assuming that the adversary possesses substantial knowledge and resources.

The worst-case model is defined by the following assumptions:

| Assumption              | Adversary's capabilities                                                 |
| ----------------------- | ------------------------------------------------------------------------ |
| System knowledge        | Complete information about the cryptosystem, excluding its secret key    |
| Ciphertext availability | Access to a substantial volume of ciphertext                             |
| Plaintext availability  | Access to plaintext corresponding to a certain portion of the ciphertext |
| Public-key availability | Access to all public keys                                                |

The lecture emphasizes the need to determine what constitutes a *substantial* volume of ciphertext and a *certain* volume of corresponding plaintext. These quantities are relevant to evaluating the practical capabilities of an adversary.

*Source: p. 28.*

### **7.4. Fundamental Security Questions**

The evaluation of cryptographic systems raises several conceptual questions:

- Can encryption prevent an adversary from obtaining a message?
- Which components of a cryptosystem must remain secret?
- Can a sufficiently strong cryptosystem guarantee information confidentiality?

These questions distinguish the interception of information from the ability to understand it and emphasize the importance of key secrecy.

*Source: p. 29.*

## **8. Classification of Attacks Against Cryptosystems**

Cryptographic attacks may be classified according to the adversary's behavior, available information, and ability to interact with the cryptosystem.

The lecture identifies six principal attack categories.

### **8.1. Ciphertext-Only Attack (COA)**

In a ciphertext-only attack, the adversary possesses only the encrypted representations of several messages.

The adversary has the physical ability to access communication channels but cannot directly access the means of encryption and decryption.

```plaintext
Available:

Ciphertext C₁
Ciphertext C₂
Ciphertext C₃
...

Unavailable:

Corresponding plaintexts
Secret key
Encryption and decryption facilities
```

The adversary attempts to obtain useful information or recover the secret key through analysis of the available ciphertexts.

*Source: p. 30.*

### **8.2. Known-Plaintext Attack (KPA)**

In a known-plaintext attack, the adversary possesses both the ciphertexts of certain messages and their corresponding plaintexts.

```plaintext
Available:

Plaintext M₁  <-->  Ciphertext C₁
Plaintext M₂  <-->  Ciphertext C₂
Plaintext M₃  <-->  Ciphertext C₃
```

This type of attack becomes easier to conduct when standardized documents are encrypted.

Such documents may contain predefined or repeated groups of data whose original contents are already known to the adversary.

The relationship between known plaintexts and corresponding ciphertexts provides additional information for cryptanalytic investigation.

*Source: p. 31.*

### **8.3. Chosen-Plaintext Attack (CPA)**

In a chosen-plaintext attack, the adversary can select plaintexts according to their own preferences and subsequently obtain the corresponding ciphertexts.

\#chatgpt-mermaid-\_r_1e2\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_1e2\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_1e2\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_1e2\_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-\_r_1e2\_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1e2\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_1e2\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_1e2\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_1e2\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_1e2\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_1e2\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_1e2\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1e2\_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1e2\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_1e2\_ p{margin:0;}#chatgpt-mermaid-\_r_1e2\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1e2\_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1e2\_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1e2\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_1e2\_ .label text,#chatgpt-mermaid-\_r_1e2\_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1e2\_ .node rect,#chatgpt-mermaid-\_r_1e2\_ .node circle,#chatgpt-mermaid-\_r_1e2\_ .node ellipse,#chatgpt-mermaid-\_r_1e2\_ .node polygon,#chatgpt-mermaid-\_r_1e2\_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-\_r_1e2\_ .rough-node .label text,#chatgpt-mermaid-\_r_1e2\_ .node .label text,#chatgpt-mermaid-\_r_1e2\_ .image-shape .label,#chatgpt-mermaid-\_r_1e2\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_1e2\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_1e2\_ .rough-node .label,#chatgpt-mermaid-\_r_1e2\_ .node .label,#chatgpt-mermaid-\_r_1e2\_ .image-shape .label,#chatgpt-mermaid-\_r_1e2\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_1e2\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_1e2\_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1e2\_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1e2\_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-\_r_1e2\_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-\_r_1e2\_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-\_r_1e2\_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_1e2\_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_1e2\_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-\_r_1e2\_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-\_r_1e2\_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1e2\_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1e2\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_1e2\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1e2\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_1e2\_ .icon-shape,#chatgpt-mermaid-\_r_1e2\_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-\_r_1e2\_ .icon-shape p,#chatgpt-mermaid-\_r_1e2\_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-\_r_1e2\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_1e2\_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_1e2\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_1e2\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_1e2\_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-\_r_1e2\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_1e2\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_1e2\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_1e2\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1e2\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_1e2\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_1e2\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_1e2\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1e2\_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-\_r_1e2\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_1e2\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1e2\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_1e2\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_1e2\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1e2\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_1e2\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1e2\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_1e2\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_1e2\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_1e2\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_1e2\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-\_r_1e2\_ .node rect,#chatgpt-mermaid-\_r_1e2\_ .node circle,#chatgpt-mermaid-\_r_1e2\_ .node ellipse,#chatgpt-mermaid-\_r_1e2\_ .node polygon,#chatgpt-mermaid-\_r_1e2\_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_1e2\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_1e2\_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-\_r_1e2\_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_1e2\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1e2\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}AdversaryChosen plaintextCryptosystemCorresponding ciphertext

Unlike a known-plaintext attack, the adversary is not limited to previously available plaintext–ciphertext pairs.

Individuals possessing authorized access to the cryptosystem may also participate in carrying out such an attack.

*Source: p. 31.*

### **8.4. Adaptive Chosen-Plaintext Attack**

An adaptive chosen-plaintext attack extends the capabilities of a conventional chosen-plaintext attack.

The adversary can select plaintexts for encryption and subsequently modify their choices according to the results of previous encryptions.

\#chatgpt-mermaid-\_r_1e9\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_1e9\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_1e9\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_1e9\_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-\_r_1e9\_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1e9\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_1e9\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_1e9\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_1e9\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_1e9\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_1e9\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_1e9\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1e9\_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1e9\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_1e9\_ p{margin:0;}#chatgpt-mermaid-\_r_1e9\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1e9\_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1e9\_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1e9\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_1e9\_ .label text,#chatgpt-mermaid-\_r_1e9\_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1e9\_ .node rect,#chatgpt-mermaid-\_r_1e9\_ .node circle,#chatgpt-mermaid-\_r_1e9\_ .node ellipse,#chatgpt-mermaid-\_r_1e9\_ .node polygon,#chatgpt-mermaid-\_r_1e9\_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-\_r_1e9\_ .rough-node .label text,#chatgpt-mermaid-\_r_1e9\_ .node .label text,#chatgpt-mermaid-\_r_1e9\_ .image-shape .label,#chatgpt-mermaid-\_r_1e9\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_1e9\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_1e9\_ .rough-node .label,#chatgpt-mermaid-\_r_1e9\_ .node .label,#chatgpt-mermaid-\_r_1e9\_ .image-shape .label,#chatgpt-mermaid-\_r_1e9\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_1e9\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_1e9\_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1e9\_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1e9\_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-\_r_1e9\_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-\_r_1e9\_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-\_r_1e9\_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_1e9\_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_1e9\_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-\_r_1e9\_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-\_r_1e9\_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1e9\_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1e9\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_1e9\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1e9\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_1e9\_ .icon-shape,#chatgpt-mermaid-\_r_1e9\_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-\_r_1e9\_ .icon-shape p,#chatgpt-mermaid-\_r_1e9\_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-\_r_1e9\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_1e9\_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_1e9\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_1e9\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_1e9\_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-\_r_1e9\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_1e9\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_1e9\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_1e9\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1e9\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_1e9\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_1e9\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_1e9\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1e9\_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-\_r_1e9\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_1e9\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1e9\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_1e9\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_1e9\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1e9\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_1e9\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1e9\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_1e9\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_1e9\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_1e9\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_1e9\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-\_r_1e9\_ .node rect,#chatgpt-mermaid-\_r_1e9\_ .node circle,#chatgpt-mermaid-\_r_1e9\_ .node ellipse,#chatgpt-mermaid-\_r_1e9\_ .node polygon,#chatgpt-mermaid-\_r_1e9\_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_1e9\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_1e9\_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-\_r_1e9\_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_1e9\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1e9\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Select plaintextEncryptionObserve ciphertextAnalyze resultSelect next plaintext

The selection process is therefore adaptive rather than predetermined.

This provides the adversary with greater cryptanalytic capabilities because each new plaintext may be selected using information obtained during earlier stages of the attack.

*Source: p. 32.*

### **8.5. Chosen-Ciphertext Attack (CCA)**

In a chosen-ciphertext attack, the adversary can select different ciphertexts and submit them for decryption.

\#chatgpt-mermaid-\_r_1eg\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_1eg\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_1eg\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_1eg\_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-\_r_1eg\_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1eg\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_1eg\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_1eg\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_1eg\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_1eg\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_1eg\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_1eg\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1eg\_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1eg\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_1eg\_ p{margin:0;}#chatgpt-mermaid-\_r_1eg\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1eg\_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1eg\_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1eg\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_1eg\_ .label text,#chatgpt-mermaid-\_r_1eg\_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1eg\_ .node rect,#chatgpt-mermaid-\_r_1eg\_ .node circle,#chatgpt-mermaid-\_r_1eg\_ .node ellipse,#chatgpt-mermaid-\_r_1eg\_ .node polygon,#chatgpt-mermaid-\_r_1eg\_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-\_r_1eg\_ .rough-node .label text,#chatgpt-mermaid-\_r_1eg\_ .node .label text,#chatgpt-mermaid-\_r_1eg\_ .image-shape .label,#chatgpt-mermaid-\_r_1eg\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_1eg\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_1eg\_ .rough-node .label,#chatgpt-mermaid-\_r_1eg\_ .node .label,#chatgpt-mermaid-\_r_1eg\_ .image-shape .label,#chatgpt-mermaid-\_r_1eg\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_1eg\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_1eg\_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1eg\_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1eg\_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-\_r_1eg\_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-\_r_1eg\_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-\_r_1eg\_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_1eg\_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_1eg\_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-\_r_1eg\_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-\_r_1eg\_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1eg\_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1eg\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_1eg\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1eg\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_1eg\_ .icon-shape,#chatgpt-mermaid-\_r_1eg\_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-\_r_1eg\_ .icon-shape p,#chatgpt-mermaid-\_r_1eg\_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-\_r_1eg\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_1eg\_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_1eg\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_1eg\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_1eg\_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-\_r_1eg\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_1eg\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_1eg\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_1eg\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1eg\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_1eg\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_1eg\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_1eg\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1eg\_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-\_r_1eg\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_1eg\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1eg\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_1eg\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_1eg\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1eg\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_1eg\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1eg\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_1eg\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_1eg\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_1eg\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_1eg\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-\_r_1eg\_ .node rect,#chatgpt-mermaid-\_r_1eg\_ .node circle,#chatgpt-mermaid-\_r_1eg\_ .node ellipse,#chatgpt-mermaid-\_r_1eg\_ .node polygon,#chatgpt-mermaid-\_r_1eg\_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_1eg\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_1eg\_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-\_r_1eg\_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_1eg\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1eg\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}AdversaryChosen ciphertextDecryptionRecovered plaintext

The adversary obtains information about the relationship between selected ciphertexts and their corresponding decrypted representations.

The lecture identifies chosen-ciphertext attacks as being of particular interest in the analysis of public-key cryptosystems.

*Source: p. 32.*

### **8.6. Exhaustive Key Search**

An exhaustive key-search attack attempts to recover protected information by examining all possible cryptographic keys.

The attack assumes that the adversary possesses known ciphertext. For each candidate key, the ciphertext is decrypted and the resulting plaintext is examined to determine whether it is meaningful.

\#chatgpt-mermaid-\_r_1en\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_1en\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_1en\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_1en\_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-\_r_1en\_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1en\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_1en\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_1en\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_1en\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_1en\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_1en\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_1en\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1en\_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1en\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_1en\_ p{margin:0;}#chatgpt-mermaid-\_r_1en\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1en\_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1en\_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1en\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_1en\_ .label text,#chatgpt-mermaid-\_r_1en\_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1en\_ .node rect,#chatgpt-mermaid-\_r_1en\_ .node circle,#chatgpt-mermaid-\_r_1en\_ .node ellipse,#chatgpt-mermaid-\_r_1en\_ .node polygon,#chatgpt-mermaid-\_r_1en\_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-\_r_1en\_ .rough-node .label text,#chatgpt-mermaid-\_r_1en\_ .node .label text,#chatgpt-mermaid-\_r_1en\_ .image-shape .label,#chatgpt-mermaid-\_r_1en\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_1en\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_1en\_ .rough-node .label,#chatgpt-mermaid-\_r_1en\_ .node .label,#chatgpt-mermaid-\_r_1en\_ .image-shape .label,#chatgpt-mermaid-\_r_1en\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_1en\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_1en\_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1en\_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1en\_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-\_r_1en\_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-\_r_1en\_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-\_r_1en\_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_1en\_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_1en\_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-\_r_1en\_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-\_r_1en\_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1en\_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1en\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_1en\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_1en\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_1en\_ .icon-shape,#chatgpt-mermaid-\_r_1en\_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-\_r_1en\_ .icon-shape p,#chatgpt-mermaid-\_r_1en\_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-\_r_1en\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_1en\_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_1en\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_1en\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_1en\_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-\_r_1en\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_1en\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_1en\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_1en\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1en\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_1en\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_1en\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_1en\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1en\_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-\_r_1en\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_1en\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1en\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_1en\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_1en\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1en\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_1en\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1en\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_1en\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_1en\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_1en\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_1en\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-\_r_1en\_ .node rect,#chatgpt-mermaid-\_r_1en\_ .node circle,#chatgpt-mermaid-\_r_1en\_ .node ellipse,#chatgpt-mermaid-\_r_1en\_ .node polygon,#chatgpt-mermaid-\_r_1en\_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_1en\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_1en\_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-\_r_1en\_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_1en\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_1en\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Known ciphertextSelect candidate keyAttempt decryptionExamine recovered plaintextMeaningful plaintext?Select next keyPossible successful decryptionNoYes

This approach requires the involvement of substantial computational resources and is also referred to as a **brute-force attack**.

The adversary repeatedly performs decryption operations until a candidate key produces a meaningful result.

*Source: p. 33.*

### **8.7. Comparison of Cryptanalytic Attack Models**

| Attack                    | Available information or capabilities                             |
| ------------------------- | ----------------------------------------------------------------- |
| Ciphertext-only           | Existing ciphertexts                                              |
| Known-plaintext           | Existing plaintext–ciphertext pairs                               |
| Chosen-plaintext          | Ability to encrypt selected plaintexts                            |
| Adaptive chosen-plaintext | Ability to select plaintexts based on previous encryption results |
| Chosen-ciphertext         | Ability to decrypt selected ciphertexts                           |
| Exhaustive key search     | Ability to test candidate keys and examine decryption results     |

These attack categories characterize different forms of information availability and interaction with the cryptosystem.

*Source: pp. 30–33.*

## **9. Quantitative Evaluation of Exhaustive-Search Resistance**

The lecture proposes evaluating resistance to exhaustive key search by estimating the computational resources required to examine the entire key space.

The evaluation procedure consists of two principal stages:

1. Determine the computational capabilities available to the adversary and estimate the time required to examine an individual candidate key.
2. Use this estimate to calculate the time required to examine all possible keys.

A cryptosystem may, as a first approximation, be considered cryptographically resistant when the time required to examine all possible keys substantially exceeds the period during which the protected information must remain confidential.

The relationship may be represented as:

\\[ T\_{\text{search}}\gg T\_{\text{confidentiality}} \\]

where:

- \\(T\_{\text{search}}\\) is the estimated duration of an exhaustive key search.
- \\(T\_{\text{confidentiality}}\\) is the required confidentiality lifetime of the information.

Cryptographic resistance is therefore evaluated not only in terms of whether an attack is theoretically possible but also in terms of whether it can produce useful results within the relevant period.

The lecture concludes its treatment of cryptographic attacks with three questions:

- Can every encryption algorithm theoretically be broken?
- How does an adversary conducting exhaustive key search determine whether the attack has succeeded?
- What measures are necessary to resist exhaustive key-search attacks?

*Source: pp. 33–34.*

## **Appendix A. Suggested Research Topics**

The lecture concludes with a collection of suggested topics for further academic investigation and written reports.

| No. | Research topic                                                         |
| --- | ---------------------------------------------------------------------- |
| 1   | History of cryptology                                                  |
| 2   | Error-detecting and error-correcting codes                             |
| 3   | The Enigma encryption machine                                          |
| 4   | Classical encryption algorithms, including Armenian-language examples  |
| 5   | Statistical characteristics of the Armenian language                   |
| 6   | DES — Data Encryption Standard                                         |
| 7   | AES — Advanced Encryption Standard competition                         |
| 8   | State-standard encryption algorithm (GOST 28147-89)                    |
| 9   | Hash functions: SHA-1 (Secure Hash Algorithm) and MD5 (Message-Digest) |
| 10  | State standard for hash functions (GOST 3411-94)                       |
| 11  | RSA — Rivest–Shamir–Adleman encryption algorithm                       |
| 12  | Digital signatures and DSS — Digital Signature Standard                |
| 13  | State standard for digital signatures (GOST 3410-94)                   |
| 14  | PGP — Pretty Good Privacy cryptographic system                         |
| 15  | Encryption in the Windows operating system                             |

*Source: pp. 35–36. Standard identifiers are retained as written in the original lecture.*

**Source fidelity note:** All 37 pages have been reviewed. The lecture's substantive information, definitions, classifications, requirements, conceptual diagrams, discussion questions, and suggested research topics have been incorporated. Decorative illustrations and presentation-only material have been omitted.

The source is image-based, so its contents were read directly from the rendered pages. Potentially outdated or overly general claims—including the ciphertext-length requirement, the stated advantages of asymmetric cryptosystems, and the requirements concerning exhaustive key search—have been preserved rather than independently corrected. No external research has been incorporated.
