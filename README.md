# RC4 Stream Cipher Implementation

## Project Description
This repository contains a full recreation of the RC4 symmetric stream cipher implemented from scratch.  
The project was developed to demonstrate the internal mechanics of the Key Scheduling Algorithm (KSA) and the Pseudo-Random Generation Algorithm (PRGA).

By implementing RC4 at the algorithmic level, this project explores how state permutations and keystream generation function in legacy wireless security protocols such as WEP and WPA-TKIP, 
providing insight into known cryptographic weaknesses caused by keystream reuse, state bias, and improper initialization.

---

## Technical Components

* **Key Scheduling Algorithm (KSA)**  
  Initializes a 256-byte state vector (S-box) using a variable-length secret key to produce a unique initial permutation.

* **Pseudo-Random Generation Algorithm (PRGA)**  
  Generates a continuous keystream using synchronized *i* and *j* pointer logic and dynamic state swapping.

* **XOR Transformation**  
  Performs bitwise XOR operations between the plaintext and the generated keystream to enable both encryption and decryption.

---

## Usage Instructions

### Initialization
Upon execution, the program prompts for S-box initialization:

* Enter **1** to run the KSA and generate a unique state permutation from a user-provided secret key.
* Enter any other value to use a pre-defined state permutation.

---

### Encryption Process
1. Enter the starting **i** pointer value.  
2. Enter the starting **j** pointer value.  
3. Input the plaintext message to be encrypted.  
4. The program outputs the resulting **hex-encoded ciphertext**.

---

### Decryption Process
1. Enter the **i** pointer used during encryption.  
2. Enter the **j** pointer used during encryption.  
3. Input the hex-encoded ciphertext.  
4. The program reverses the transformation and displays the original plaintext.

---

## Security Considerations
This implementation is intended **strictly for educational and research purposes**.

RC4 is officially deprecated (RFC 7465) due to statistically biased keystream output and vulnerabilities to attacks such as the Fluhrer–Mantin–Shamir (FMS) attack.  
It must **not** be used to protect sensitive data in production environments.
