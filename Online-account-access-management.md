### Acc passwords

#### Strong password's creation

1. Always use strong passwords on all accounts.
1. Password strenght mostly depends on password's length, then goes everything else.
1. Never use random() function in any programming language to generate custom password. Preferably use multiple sources of randomness. For example calculate a hash function for some file on your desktop chosen by accident or something, copy some symbols from that hash output, and use them in your password. Another way could be using random password generator. You can also add some letters or symbols of your choice in the middle (or so) in your password. Combine output from all methods above to create your password. You can add more sources and be creative here, just don't use single insecure source like random() function in python.

#### Storing your passwords

If possible memorize your passwords and skip steps below (almost impossible for ordinary humans).

1. Use password manager, with one strong master password. Keep your master password in memory and write it down on paper (or so) and store it in virtually indestructable and inaccessible location (e.g. safe). Never store your master password in digital form.
2. Never use online password manager (general server rule: it's not allowed to store passwords in an online database (doesn't matter if it's encypted). When building (or using) server you should only store **SALTED** hashes of your passwords in an online database). Use offline password manager instead.
3.  Backup your passwords database in multiple secure locations. It could be file server with no access to the internet alongside with portable hard drive or usb flash drive stored in a unreachable and indestructable location (e.g. safe) or multiple such locations.