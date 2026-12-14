# passwordgen

A small command-line tool that makes strong random passwords and writes them to a text file.

## Features

- Makes each password from letters, numbers and punctuation.
- Uses the Python `secrets` module, which is made for security tasks.
- Gives each password a length of 21 characters.
- Can make a fixed number of passwords or run without end.

## Requirements

- Python 3.6 or newer.
- No extra packages. The tool uses only the standard library.

## Usage

1. Download or clone the repo:

   ```bash
   git clone https://github.com/MarbleDevs/passwordgen.git
   cd passwordgen
   ```

2. Run the script:

   ```bash
   python passwordgen.py
   ```

3. Read the question `How much passwords do you need?` and type a number:
   - Type `1` or more to make that count of passwords.
   - Type `0` to make passwords without end. Stop the script with `Ctrl+C`.

## Output

The script writes the passwords to `passwords.txt` in the folder where you run it.
It puts one password on each line.

Example:

```text
xT7#kLm2!pQ9$vR4wZ8@n
3fH&sD6^yU1*eJ5(oI0)r
```

The script replaces `passwords.txt` each time you start it. Copy or rename the file before you run the script again.

## Notes

- The script waits a few seconds at the start to show the title. This is on purpose.
- The count must be a whole number. The script stops with an error if the input is not a number.
- The infinite mode fills the disk over time. Watch the free space on your disk.

## License

No license file is in this repo. Ask the author before you use the code in other projects.
