After each scan, Paperwork uses [OCR](http://en.wikipedia.org/wiki/Optical_character_recognition) to guess the page orientation. It implies running the OCR on all 4 possible orientations, and figure out what looks the best.

[TODO: Add screenshot of the OCR process]

Problem is, OCR is very CPU- and time-expensive.

So, for the slower computers, it's possible to tell Paperwork to only try 1 or 2 orientations.

Note also that Paperwork also automatically use available spellcheckers (aspell, ispell, myspell, etc) to improve the detection of the orientation of the page. It means your spellchecker must have the dictionary corresponding to your language installed. Warning: if no spellcheck is installed or if it doesn't have the required dictionary, Paperwork will try to detect the orientation without spellchecking (--> no error dialog displayed)

## Debian

```
# Spell checking (myspell)
$ sudo apt-get install myspell myspell-<lang>
```

## Fedora

```
# Spell checking (aspell)
$ sudo yum install aspell aspell-<lang>
```

## Ubuntu

```
# Spell checking (myspell)
$ sudo apt-get install myspell myspell-<lang>
```
