# Cinema tickets (Java exercise)

A Java console program for buying cinema tickets with age limits. An early Java programming exercise from 2019; the program text is in Swedish.

## What it does

1. Asks for the customer's name and age; customers under 3 cannot buy tickets.
2. Asks whether the customer is accompanied by a guardian, which raises the allowed age by 4 years.
3. Shows a list of eight films with age limits (7, 11 or 15) and lets the customer pick films and ticket quantities, refusing films above their age limit.
4. Asks for a discount card and prints the total: 80 SEK per ticket with the card, 100 SEK without.

## How to run

```bash
javac -d out src/bio/Bio2.java
java -cp out bio.Bio2
```

Or open the folder as an IntelliJ IDEA project and run `bio.Bio2`.
