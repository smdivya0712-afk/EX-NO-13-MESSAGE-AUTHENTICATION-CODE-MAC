# EX-NO-13-MESSAGE-AUTHENTICATION-CODE-MAC

## AIM:
To implement MESSAGE AUTHENTICATION CODE(MAC)

## ALGORITHM:

1. Message Authentication Code (MAC) is a cryptographic technique used to verify the integrity and authenticity of a message by using a secret key.

2. Initialization:
   - Choose a cryptographic hash function \( H \) (e.g., SHA-256) and a secret key \( K \).
   - The message \( M \) to be authenticated is input along with the secret key \( K \).

3. MAC Generation:
   - Compute the MAC by applying the hash function to the combination of the message \( M \) and the secret key \( K \): 
     \[
     \text{MAC}(M, K) = H(K || M)
     \]
     where \( || \) denotes concatenation of \( K \) and \( M \).

4. Verification:
   - The recipient, who knows the secret key \( K \), computes the MAC using the received message \( M \) and the same hash function.
   - The recipient compares the computed MAC with the received MAC. If they match, the message is authentic and unchanged.

5. Security: The security of the MAC relies on the secret key \( K \) and the strength of the hash function \( H \), ensuring that an attacker cannot forge a valid MAC without knowledge of the key.

## Program:

#include <stdio.h>
#include <string.h>

// Hash function H (DJB2)
unsigned long generateHash(const char *str) {
    unsigned long hash = 5381;
    int c;

    while ((c = *str++)) {
        hash = ((hash << 5) + hash) + c;
    }
    return hash;
}

// Compute MAC = H(K || M)
unsigned long computeMAC(const char *key, const char *message) {
    char combined[256];

    strcpy(combined, key);
    strcat(combined, message);

    return generateHash(combined);
}

int main() {
    char key[100] = "DIVYA";
    char message[100] = "DIVYA";
    char receivedMsg[100];

    printf("Name: DIVYA\n");

    printf("Enter the message (M): ");
    fgets(message, sizeof(message), stdin);
    message[strcspn(message, "\n")] = '\0';

    unsigned long senderMAC = computeMAC(key, message);

    printf("Generated MAC (Hex): %lx\n", senderMAC);

    printf("Enter the received message for verification: ");
    fgets(receivedMsg, sizeof(receivedMsg), stdin);
    receivedMsg[strcspn(receivedMsg, "\n")] = '\0';

    unsigned long receiverMAC = computeMAC(key, receivedMsg);

    printf("Computed MAC at Receiver (Hex): %lx\n", receiverMAC);

    if (senderMAC == receiverMAC) {
        printf("MAC Verified: Message is authentic and unchanged.\n");
    } else {
        printf("MAC Verification Failed: Message has been tampered with.\n");
    }

    return 0;
}

## Output:
<img width="1177" height="607" alt="image" src="https://github.com/user-attachments/assets/559c3d8e-47b8-49d1-bc8c-b6281f39a028" />


## Result:
The program is executed successfully.
