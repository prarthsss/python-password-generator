# python-password-generator
import random
import string

print("===== PASSWORD GENERATOR =====")
length = int(input("Enter password length: "))

print("\nChoose password options:")
print("1. Letters")
print("2. Letters and Numbers")
print("3. Letters, Numbers and Symbols")
choice = int(input("Enter your choice: "))

if length <= 0:
    print("Enter a valid password length!")
elif choice == 1:
    password = [random.choice(string.ascii_letters) for _ in range(length)]
    print("\nGenerated Password:", "".join(password))
elif choice == 2:
    if length < 2:
        print("Length must be at least 2 for Letters and Numbers!")
    else:
        characters = string.ascii_letters + string.digits
        # Guarantee at least 1 letter and 1 digit
        password = [
            random.choice(string.ascii_letters),
            random.choice(string.digits)
        ]
        password += [random.choice(characters) for _ in range(length - 2)]
        random.shuffle(password)
        print("\nGenerated Password:", "".join(password))
elif choice == 3:
    if length < 3:
        print("Length must be at least 3 for Letters, Numbers and Symbols!")
    else:
        characters = string.ascii_letters + string.digits + string.punctuation
        # Guarantee at least 1 of each type
        password = [
random.choice(string.ascii_letters),
random.choice(string.digits),
random.choice(string.punctuation)
]
        password += [random.choice(characters) for _ in range(length - 3)]
        random.shuffle(password)
        print("\nGenerated Password:", "".join(password))
else:
    print("Invalid choice!")


