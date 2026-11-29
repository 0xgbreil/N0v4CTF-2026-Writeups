# Beyond the Surface — N0v4CTF 2026

Hello,

Today, I will be solving the **Beyond the Surface** challenge from **N0v4CTF 2026**. This challenge falls under the **Digital Forensics** category.

## Challenge Description

Confident in your data-hiding skills? Look closer at `chall.gif`—there is more here than meets the eye.

**Flag format:** `NVR{...}`

<!-- Image 1: Challenge description -->
![Beyond the Surface challenge description](images/01-challenge-description.png)

## Introduction

This challenge is related to **Steganography**, and our goal is to find hidden data inside a GIF file named `chall.gif`.

From the challenge description and its title, one sentence caught my attention:

> Look closer, there is more here than meets the eye.

This made me think that something might be hidden inside the file, and that simply viewing the image wouldn’t be enough. We needed to take a closer look and investigate its contents.

Let’s see how I started the analysis and what steps I followed to find the flag.

As usual, I started with the basic steps I follow when dealing with DFIR challenges. I wanted to identify the file type and look for any additional information that might help.

## Extracting and Identifying the File

The file was inside a ZIP archive, so I started by extracting it:

```bash
unzip chall.zip
```

First, I used the `file` command to identify the image type and get some basic information about it:

```bash
file chall.gif
```

The output showed that the file is a GIF image using the `GIF89a` format, with dimensions of `500x281`.

Next, I decided to use **ExifTool** to inspect the metadata and look for any hidden information or comments.

Luckily, I found a `Comment` containing Base64-encoded text, which was our first real clue in this challenge.

<!-- Image 2: ExifTool output showing the Base64 comment -->
![ExifTool output and the Base64 comment](images/02-exiftool-base64-comment.png)

<!-- Image 3: Base64 string found in the comment -->


## Analyzing the Base64 Comment

Before decoding the Base64 string, I decided to take a closer look at the Comment itself and understand what it contained.

It was clear that we were dealing with JavaScript code. This was indicated by the presence of a `script` tag, along with the Base64-encoded text.

Another thing that caught my attention was the following function:

```javascript
eval(atob("..."))
```

Let’s quickly understand what these two functions do:

- **`atob()`**: A built-in JavaScript function used to decode Base64-encoded strings.
- **`eval()`**: Takes the resulting text and executes it as JavaScript code.

In simple words, `atob()` decodes the Base64 string, and then `eval()` executes the decoded result as JavaScript code.

This means we’re not dealing with just an encoded text. There is actually hidden JavaScript code, so I decided to decode the Base64 string and inspect the resulting code instead of executing it directly.

We can use **CyberChef** to decode the Base64 string and get the original JavaScript code.

<!-- Image 4: CyberChef decoding the Base64 string -->
![CyberChef decoding the Base64 comment](images/04-cyberchef-base64-decoding.png)

After decoding the Base64 string, we got a JavaScript code that required a bit of attention to understand what it was doing.

## Understanding the JavaScript Code

First, I noticed that the code uses:

```javascript
document.documentElement.innerHTML
```

This replaces the entire HTML content of the page with new content. In our case, the new content is a simple page containing an element called `Canvas`.

The **Canvas** element is an HTML feature that allows us to draw shapes and images using JavaScript.

Next, I noticed an Array named `m`, which turned out to be the most important part of the code. It contains several numbers, with each group consisting of 5 numbers.

After doing some research, I discovered that the technique used here is called **Bitmap Font**. It’s a way of representing characters using a group of Pixels.

In our case, each number represents a row of 5 Pixels and is converted into a 5-bit Binary value, where `1` represents a filled Pixel and `0` represents an empty one.

So, each group of 5 numbers represents a single character drawn as a `5x5` grid.

You can find a more detailed explanation here:

https://fontswitch.jp/en/pasenquete/oemfont_3

## Extracting the Bitmap Patterns with Python

I decided to use Python to automate the process instead of converting each number to Binary and drawing the letters manually.

I wrote a simple Python script that goes through each group of numbers, converts them into 5-bit Binary values, and then determines the state of each Pixel.

Finally, it prints the result using `#` for filled Pixels and `.` for empty ones.

```python
m = [
    [17, 25, 21, 19, 17],
    [17, 17, 17, 10, 4],
    [30, 17, 30, 20, 18],
    [6, 8, 24, 8, 6],
    [14, 16, 23, 17, 14],
    [4, 12, 4, 4, 14],
    [31, 16, 30, 16, 16],
    [0, 0, 0, 0, 31],
    [4, 12, 4, 4, 14],
    [15, 16, 14, 1, 30],
    [0, 0, 0, 0, 31],
    [17, 25, 21, 19, 17],
    [14, 19, 21, 25, 14],
    [31, 4, 4, 4, 4],
    [0, 0, 0, 0, 31],
    [17, 17, 31, 17, 17],
    [31, 4, 4, 4, 4],
    [17, 27, 21, 17, 17],
    [16, 16, 16, 16, 31],
    [12, 2, 3, 2, 12]
]

for index, glyph in enumerate(m):
    print(f"Character {index + 1}:")
    for row in glyph:
        line = ""
        for col in range(5):
            pixel = (row >> (4 - col)) & 1
            line += "#" if pixel else "."
        print(line)
    print()
```

The output will look like this:

```text
Character 1:
#...#
##..#
#.#.#
#..##
#...#

Character 2:
#...#
#...#
#...#
.#.#.
..#..

Character 3:
####.
#...#
####.
#.#..
#..#.

Character 4:
..##.
.#...
##...
.#...
..##.

Character 5:
.###.
#....
#.###
#...#
.###.

Character 6:
..#..
.##..
..#..
..#..
.###.

Character 7:
#####
#....
####.
#....
#....

Character 8:
.....
.....
.....
.....
#####

Character 9:
..#..
.##..
..#..
..#..
.###.

Character 10:
.####
#....
.###.
....#
####.

Character 11:
.....
.....
.....
.....
#####

Character 12:
#...#
##..#
#.#.#
#..##
#...#

Character 13:
.###.
#..##
#.#.#
##..#
.###.

Character 14:
#####
..#..
..#..
..#..
..#..

Character 15:
.....
.....
.....
.....
#####

Character 16:
#...#
#...#
#####
#...#
#...#

Character 17:
#####
..#..
..#..
..#..
..#..

Character 18:
#...#
##.##
#.#.#
#...#
#...#

Character 19:
#....
#....
#....
#....
#####

Character 20:
.##..
...#.
...##
...#.
.##..
```




## Decoding the Bitmap Patterns

After running the script, we got a collection of Pixel patterns, where each pattern represents a letter, number, or symbol. But this raised an important question: how can we identify what each pattern represents?

To understand this, we need to take a closer look at how Bitmap Fonts work.

The idea is simple: each character is represented using a small grid of Pixels. In our case, the grid is `5x5`, meaning each character consists of 5 rows, with 5 Pixels in each row.

Each Pixel has two possible states:

- `1` means the Pixel is filled.
- `0` means the Pixel is empty.

Let’s take the first group of numbers as an example:

```text
[17, 25, 21, 19, 17]
```

Each number represents one row of the character. To visualize it, we need to convert each number from Decimal to Binary using 5 bits.

For example:

- `17` becomes `10001`.
- `25` becomes `11001`.
- `21` becomes `10101`.
- `19` becomes `10011`.
- `17` becomes `10001`.

You can learn more about this here:



After converting the numbers, we replace each `1` with `#` and each `0` with `.` to visualize the character:

```text
#...#
##..#
#.#.#
#..##
#...#
```

<!-- Image 6: First bitmap pattern and its binary representation -->


Now we can identify the character by looking at its Pixel pattern.

For example, notice how the first and last columns contain filled Pixels, with a diagonal line connecting them in the middle. This is the distinctive shape of the letter **N**.

Therefore, the first group of numbers represents the letter **N**.

Do we have to repeat this process manually for every group?

Not necessarily. We already used a Python script to convert all the groups into visual patterns. Then, we simply compared each pattern with familiar letter, number, and symbol shapes to identify each character.

Using the same approach, we were able to read the remaining patterns, including the numbers and symbols in the flag, until we finally got:

## Flag

```text
NVR{G1F_1S_N0T_HTML}
```

And that’s how we managed to extract the flag by analyzing the Bitmap Patterns instead of finding it stored as plain text inside the file.

If you have any questions or feedback, feel free to reach out to me on LinkedIn.

Thank you for reading.
