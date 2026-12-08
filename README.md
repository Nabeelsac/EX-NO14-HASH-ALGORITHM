# EX-NO14-HASH-ALGORITHM

5. Output:
   - After all blocks are processed, the final hash value (digest) is produced, which is a fixed-size output (e.g., 256-bit for SHA-256).
   - The resulting hash is unique to the input message, meaning even a small change in the message will result in a completely different hash.

6. Security: The strength of the hash algorithm lies in its collision resistance, ensuring that it is computationally infeasible to find two different messages that produce the same hash value.


## Program:
```
#include <stdio.h>
#include <string.h>

#define HASH_SIZE 1

void computeHash(const char *message, unsigned char *hash) {
    unsigned char temp = 0;

    for (int i = 0; message[i] != '\0'; i++) {
        temp = temp ^ message[i];
        temp += message[i];
    }

    *hash = temp;
}

int main() {
    char message[100];
    unsigned char hash;
    unsigned char receivedHash;

    printf("Enter the message: ");
    scanf("%s", message);

    computeHash(message, &hash);

    printf("Computed Hash (in hex): ");
    printf("%02x\n", hash);

    printf("Enter the received hash (as hex): ");
    scanf("%02hhx", &receivedHash);

    if (hash == receivedHash) {
        printf("Hash verification successful.\n   Message is unchanged.\n");
    } else {
        printf("Hash verification failed\n.   Message has been altered.\n");
    }

    return 0;
}
```

## Output:

<img width="576" height="372" alt="image" src="https://github.com/user-attachments/assets/12c2b22d-da8e-49fe-8c0d-876ac5c64584" />

## Result:

The program is executed successfully.
