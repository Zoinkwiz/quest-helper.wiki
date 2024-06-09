# General

6347 = Number of quests done

# Dragon Slayer

```
VarPlayer 177:
0                        0000000000000000 (Start)
->63488                  1111100000000000 (Spoken to Oziach)
->47104                  1011100000000000 (Asked about ship)
->14336                  0011100000000000 (Asked about shield)
->12288                  0011000000000000 (Asked about Melzar)
->8192                   0010000000000000 (Asked about Thalzar)
->0                      0000000000000000 (Asked about Lozar)
->4                      0000000000000100 (Talked to Oracle?)
->131076               100000000000000100 (silk on door)
->393220              1100000000000000100 (bowl on door)
->917508             11100000000000000100 (lobster pot on door)
->1966084           111100000000000000100 (wizard on door)
->1967876           111100000011100000100 (???)
->4065028          1111100000011100000100 (Asked Ned)
->8259332         11111100000011100000100 (Told Ned you've repaired ship)
->8257540         11111100000000000000100 (???)
->8257604         11111100000000001000100 (Unlocked shortcut)
```

For some reason on second playthrough, the above still worked, however did not appear in the Var Inspector. Instead, I saw Varbits changing. For example:

```
Talked to Oziach first time, 3742-6 0->1
Used silk on door, 3747 0->1
Used Wizard Mindbomb on door, 3750 0->1
Used lobster pot on door, 3749 0->1
Used unfired bowl on door, 3748 0->1
```

# Kingdom of Miscellania

```
Varbit 75 0->1 Upon offered ring to Brand/Astrid
Varbit 76: 0->1 upon telling Vargas their daughter/son has agreed to marry you.
Varbit 80 0->1 Upon talking to Queen Sigrid
```

# Royal Trouble

Upon finishing:
```
Varbit 2141: 120 ->130
Varbit 2140: 20->30
Varbits 2143, 2144, 2149, 2150, 2151, 2152, 2153: 1 -> 0
Varbit 2158: 6 -> 0 
Varbit 2156: 5 -> 0
```

# Hand in the Sand


```
Varbit 1528, 1529, 1530 go to 1 at start of quest. Go back to 0 when for each question you ask Sandy in the interrogation.
Varbit 1535 0->2 when you finish
Varbit 1536 0->1 when you finish
```

# Enahkra's Lament

### Sandstone handed in
```
1617, 0 up to 32 for making base, 0 up to 20 for body
```

### Statue making:
```
1593 0->1(base)->2(body)
1596 0->1(base)->2(body)
1597 0->1(base)->2(body)
```

### Told to make body by Lazim:
```
1562 0->1
```

Upon choosing a head, the default head should you click out of the dialog is Lazim's.

### Upon falling into temple:
```
1587 0->1->2->3
1593 3->4->12->20->28
1594 0->1->2->3
1595 0->1->2->3
1596 3->4
1597 3->0
1604 0->1 (Lazim placement/trapdoor opens?)
```
### Cutting limbs off statue:
```
Left arm:
1587 3->7
1588 0->1
1589 0->1

Right arm:
1587 7->15
1588 1->3
1590 0->1

Left leg:
1587 15->31
1588 3->7
1591 0->1

Right leg:
1587 31->63
1588 7->15
1592 0->1
```

### Ask for the statue's head the first time:
```
1567 0->1
```

### Opening first door:

```
1608 0->1
2608 0->1
```

### Opening second door:

```
1609 0->1
2608 2->6
```

### Opening third door:

```
???
```


### Opening fourth door:

```
???
```

### Opened exits:
```
1598 0->1 (north)
1600 0->1 (east)
1601 0->1 (west)
```

### Letters placed:
```
M: 
1612 0->1
2609 0->2
K:
1614 0->1
2609 2->10
Z:
1611 0->1
2609 10->11
R:
1613 0->1
2609 11->15
```

### Tried placing wrong stone head:
```
1619 0->1
```

### Placed camel stone head:
```
1575 0->16
1580 0->1
1604 1->2
```

### Talked to first Boneguard:
```
1570 0->1
```

### Being hit by second Boneguard:
```
1616 0->1->2->3 for each hit taken
1604 2->3 after last hit
```

### Offer to help Akthankos:
```
1572 0->1
```

### Akthankos transformed:
```
1606 0->1
```

### Upon finishing:
```
1574 0->4
```


# King's Ransom

## In trial

```
Implicate guilt by asking Handyman about the dagger:
3911, 0->1
3917, 0->1

Implicate innocence by asking the Dog Handler about Poison:
3912 0->1
3918 0->1

Implicate innocence by asking the Butler about the dagger:
3913 0->1
3919 0->1

Implicate guilt by asking the cook about the night:
3914 0->1
3920 0->1

Implicate innocence by asking the maid about the night:
3915 0->1
3921 0->1

3898, represents the number good guesses (excluding thread)
3899, represents the number bad guesses
```

## Other

```
3889 0->1 when broken manor window 
3893 0->1 once Cromperty gives/notices the scroll
```

# Underground pass

```
9139, 9140, 9141, 9142, 9143 = 1, Started quest
9141 = 0, Talked to koftik
9114, 9138 = 1, Talked to koftik for oil
9140 = 0, Cross bridge
9141 = 0, 9140 = 1, Gone down well
9126 = 1, Entered picklock door
9141 = 1, 9142 = 0, Pushed boulder
9127 = 1, got food from knights
9135 = 1, Koftik told you to go kill dwarves
9137 = 1 got food from Kamen
9124 = 1 middle cutscene happened
```

## Sleeping Giants

```
// Flat broadsword
13903 0->5
13907 0->3
13908 0->4

Told to search crate, 13903 5->10

13931 = bronze bars in
13932 = iron bars in
13937 = Visual of crucible (0=empty, 1=stuff in, 2=full)
13903 = Added first stuff in?


13909 = tab selected
13910 = forte
13911 = blades
13912 = tips
```


## Guardians of the Rift

Read the note in the Tarnished locket:

```
Would you like to read it?
- Read it.
- Leave it alone.

13811 0->1 = Read note
```

Use it on Lumbridge Guide:

```
Asked to listen:

- It's okay, I have time to listen.
- Never mind then. I have to go.

13810 0->1 = 'I'd be happy to give you this amulet in return for that locket.'

'Of course you can have the locket.'

Swapped over amulets:
13809 0->1
```

