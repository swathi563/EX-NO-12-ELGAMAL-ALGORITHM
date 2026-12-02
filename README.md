# EX-NO-12-ELGAMAL-ALGORITHM

## AIM:
To Implement ELGAMAL ALGORITHM

## ALGORITHM:

1. ElGamal Algorithm is a public-key cryptosystem based on the Diffie-Hellman key exchange and relies on the difficulty of solving the discrete logarithm problem.

2. Initialization:
   - Select a large prime \( p \) and a primitive root \( g \) modulo \( p \) (these are public values).
   - The receiver chooses a private key \( x \) (a random integer), and computes the corresponding public key \( y = g^x \mod p \).

3. Key Generation:
   - The public key is \( (p, g, y) \), and the private key is \( x \).

4. Encryption:
   - The sender picks a random integer \( k \), computes \( c_1 = g^k \mod p \), and \( c_2 = m \times y^k \mod p \), where \( m \) is the message.
   - The ciphertext is the pair \( (c_1, c_2) \).

5. Decryption:
   - The receiver computes \( s = c_1^x \mod p \), and then calculates the plaintext message \( m = c_2 \times s^{-1} \mod p \), where \( s^{-1} \) is the modular inverse of \( s \).

6. Security: The security of the ElGamal algorithm relies on the difficulty of solving the discrete logarithm problem in a large prime field, making it secure for encryption.

## Program:
```

#include <stdio.h>

long long power(long long a, long long b, long long p)
{
    long long result = 1;

    while (b > 0)
    {
        result = (result * a) % p;
        b--;
    }

    return result;
}

int main()
{
    long long p = 23;
    long long g = 5;

    long long x = 6;  // Private key
    long long k = 3;  // Random key
    long long m = 10; // Message

    long long y = power(g, x, p);

    // Encryption
    long long c1 = power(g, k, p);
    long long c2 = (m * power(y, k, p)) % p;

    // Decryption
    long long s = power(c1, x, p);

    long long inverse = 1;

    while ((s * inverse) % p != 1)
    {
        inverse++;
    }

    long long decrypted = (c2 * inverse) % p;

    printf("ELGAMAL ALGORITHM\n");

    printf("\nPublic Key: (%lld, %lld, %lld)", p, g, y);
    printf("\nPrivate Key: %lld", x);

    printf("\n\nOriginal Message: %lld", m);
ELGAMAL ALGORITHM

Public Key: (23, 5, 8)
Private Key: 6

Original Message: 10
Encrypted Message: (10, 14)
Decrypted Message: 10

    printf("\nEncrypted Message: (%lld, %lld)", c1, c2);

    printf("\nDecrypted Message: %lld\n", decrypted);

    return 0;
}
```


## Output:

ELGAMAL ALGORITHM

Public Key: (23, 5, 8)
Private Key: 6

Original Message: 10
Encrypted Message: (10, 14)
Decrypted Message: 10





<img width="1038" height="415" alt="image" src="https://github.com/user-attachments/assets/5a0ac896-ae60-4a2c-a96d-e8b9a25d1bed" />


## Result:
The program is executed successfully.
