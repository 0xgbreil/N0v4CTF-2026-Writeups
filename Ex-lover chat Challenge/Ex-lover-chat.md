# Ex-lover chat Challenge --- N0v4CTF 2026

Hello,

Today, I will be solving the **Ex-lover chat** challenge from **N0v4CTF
2026**. This challenge falls under the **Digital Forensics** category.

## Challenge Description

A message from your ex. Without even asking how you've been lately, she
simply sent a photo with a nostalgic filename: `noihenhocu.png`,
accompanied by a brief message:

> Do you still remember this place? Everything is over, yet I still left
> the answer where it all began. Look deep into it.

You know her all too well --- she would never send an innocent photo
just to reminisce about the past. There is definitely a message hidden
beneath this image. Find it.

```{=html}
<!-- Image: Challenge description -->
```
![Ex-lover chat challenge
description](images/01-challenge-description.png)

This challenge is related to **Steganography**, which is the technique
of hiding data inside other files. To be honest, it's been a while since
I last worked on a challenge like this, so it was fun to get back into
it :)

The challenge wasn't particularly difficult, especially since I have a
certain methodology that I usually follow when solving Steganography
challenges, particularly those involving hidden data inside images.

Let's see how I started the analysis and what steps I followed to reach
the solution.

## Initial File Identification

First, I used the Linux `file` command to identify the image file type
and get some basic information about it.

This is one of the first steps I usually take when working on DFIR
challenges, since a file extension doesn't always reflect the actual
file type. Sometimes, this command can also reveal useful information
about the file.

However, this time, I didn't find anything interesting. The only
information returned was PNG image.

``` bash
file noihenhocu.png
```

## Examining the Image

This time, I'll keep things a bit shorter. I used several tools to
examine the image and look for any hidden data.

I started with the `strings` command to search for readable text, then
used **ExifTool** to inspect the image metadata. I also ran **Foremost**
and **Binwalk** to check for any embedded files or hidden data inside
the image.

Unfortunately, none of these tools revealed anything useful. So, it was
time to change the approach and take a closer look at the image itself.

When working on image-based Steganography challenges, I usually start
with **Steghide** to check for hidden data. However, the problem is that
Steghide doesn't properly support PNG files.

Since the image in this challenge is a PNG file, I decided to try
another tool called **Zsteg**. It's specifically designed to analyze PNG
and BMP images and detect hidden data using techniques such as LSB
(Least Significant Bit) Steganography.

I ran the following command to perform a full scan of the image:

``` bash
zsteg -a noihenhocu.png
```

Unfortunately, the results were not useful, and I couldn't find any
hidden data.

At this point, I realized that the usual tools weren't getting me
anywhere, so I decided to take a different approach and investigate the
image more deeply.

## Analyzing the Bit Planes

After that, I decided to change my approach and take a closer look at
the image's **Bit Planes**.

If you're not familiar with Bit Planes, each pixel in an RGB image
consists of three color channels: Red, Green, and Blue. Each channel
contains 8 bits, which means we can separate these bits and examine each
one individually.

The idea is that hidden data might be stored in the least significant
bit of one of these channels. This technique is known as **LSB (Least
Significant Bit) Steganography**.

You can learn more about this technique here:

[LSB Steganography --- Hiding in Plain
Sight](https://medium.com/@andrew.petrus/hiding-in-plain-sight-lsb-steganography-7f451ff4c191)

So, I decided to examine the Bit Planes and look for anything unusual
that might indicate the presence of hidden data.

I decided to use **StegSolve**, a tool that helps us examine the image's
Bit Planes and analyze its individual color channels.

You can download it from here:
[StegSolve](https://github.com/zardus/ctf-tools).

**Note:** StegSolve requires Java to run. If you don't have Java
installed, you can install the default JRE on Kali Linux using the
following command:

``` bash
sudo apt install default-jre
```

We can launch the tool using the following command:

``` bash
java -jar stegsolve.jar
```

After opening the image in StegSolve, I started browsing through the
different Bit Planes. When I reached **Red Plane 0**, I noticed a hidden
QR Code inside the image!

```{=html}
<!-- Image: StegSolve showing the hidden QR code in Red Plane 0 -->
```
![Hidden QR code in StegSolve --- Red Plane
0](images/02-stegsolve-red-plane-0.png)

## Extracting the Hidden URL

Next, I decided to use an online QR Code Scanner, such as
[ScanQR](https://scanqr.org/), and uploaded the image to the website.

The scanner successfully detected the QR Code and extracted the hidden
URL. The result was:

``` text
https://q.me-qr.com/rv75ome4
```

```{=html}
<!-- Image: QR code scanner result -->
```
![QR code scanner extracting the hidden
URL](images/03-qr-scanner-result.png)

And if we open the link, we'll find the flag! :)

## Flag

``` text
NVR{ng4y_m4i_3m_d1_l4y_ck0ng}
```

I hope you enjoyed this writeup and found it useful. As mentioned
earlier, I didn't need to use any advanced techniques since the
challenge was relatively easy.

If you have any questions or feedback, feel free to reach out to me on
LinkedIn.

Thank you for reading.
