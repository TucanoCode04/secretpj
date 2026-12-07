<a name="artifact"></a>

<pre align="center">
     .                                     *
              +--+--+--+--+--+--+--+
    *      ---|                    |---          .
           ---|  .--------------.  |---
           ---|  |  (o)    (o)  |  |---
       .   ---|  |      __      |  |---      *
           ---|  '--------------'  |---
           ---|  SPJ-0         <>  |---
              +--+--+--+--+--+--+--+
                        ||                 .
       *              ==''==
</pre>

<p align="center"><code>ARTIFACT SPJ-0 &nbsp;·&nbsp; CLASS: QUANTUM PROCESSOR (PROBABLY) &nbsp;·&nbsp; ORIGIN: NOT LISTED</code></p>

---

```text
[log 001]  recovered a chip. not silicon. not anything on the periodic table
           we could agree on.
[log 002]  it runs at zero kelvin. not near zero. zero.
           our thermometers think they are broken.
[log 003]  we counted its qubits three times and got three different answers.
           we stopped counting.
[log 004]  it has started computing. nobody gave it a program.
[log 005]  its outputs come out as transmissions. we think they are for us.
[log 006]  the project that used to live in this repository has been moved
           somewhere safer. the chip stayed.
```

Three outputs so far, each one encoded differently.
Decode them yourself, or open the box underneath and let us do it for you.
We won't judge. The chip might.

---

<details>
<summary><b>OUTPUT 1</b> · read out on the first night</summary>

<br>

Five registers, eight qubits each, all measured in the computational basis.
The chip returned the same result every single time, which no honest quantum computer does.

```text
|0⟩|1⟩|0⟩|0⟩|1⟩|0⟩|0⟩|0⟩
|0⟩|1⟩|0⟩|0⟩|0⟩|1⟩|0⟩|1⟩
|0⟩|1⟩|0⟩|0⟩|1⟩|1⟩|0⟩|0⟩
|0⟩|1⟩|0⟩|0⟩|1⟩|1⟩|0⟩|0⟩
|0⟩|1⟩|0⟩|0⟩|1⟩|1⟩|1⟩|1⟩
```

<details>
<summary>decode</summary>

<br>

Each register is one byte. Each qubit is one bit.

```text
01001000  →  H
01000101  →  E
01001100  →  L
01001100  →  L
01001111  →  O
```

**`HELLO`**

It knows our alphabet. Nobody taught it our alphabet.

</details>
</details>

<details>
<summary><b>OUTPUT 2</b> · read out after we said hello back</summary>

<br>

Longer this time, and faster, as if it had been waiting for a reply.

```text
57 45 20 41 52 52 49 56 45 44 20 49 4E 20 53 55
50 45 52 50 4F 53 49 54 49 4F 4E
```

<details>
<summary>decode</summary>

<br>

Hexadecimal, one pair per character.

**`WE ARRIVED IN SUPERPOSITION`**

Which would explain how it got here without anyone seeing it arrive.

</details>
</details>

<details>
<summary><b>OUTPUT 3</b> · read out when we tried full state tomography</summary>

<br>

This one came through scrambled. Every letter shifted. It doesn't seem to trust us anymore.

```text
CYRNFR QB ABG ZRNFHER HF. JR ORPBZR IREL BEQVANEL.
```

<details>
<summary>decode</summary>

<br>

ROT13: each letter moved 13 places along the alphabet.

**`PLEASE DO NOT MEASURE US. WE BECOME VERY ORDINARY.`**

We cancelled the tomography.

</details>
</details>

---

The chip has gone quiet. Its qubits are idling, waiting for input.

**[ → send it a program](#you-sent-a-program)** &nbsp;&nbsp;&nbsp; **[ → let it compute](#you-let-it-compute)**

<br><br><br><br><br><br><br><br><br><br>
<br><br><br><br><br><br><br><br><br><br>

### you sent a program

```text
> upload:   H q[0]
            measure q[0]

  ...
  ...

< |0⟩ + |1⟩
< (ran it before you sent it. you were going to.)
```

We have not sent it anything since.

<sub>[ ↑ back to the chip](#artifact)</sub>

<br><br><br><br><br><br><br><br><br><br>
<br><br><br><br><br><br><br><br><br><br>

### you let it compute

Good. It prefers that.

It keeps running. We don't know what. It gives off no heat, draws no power,
and every few hours one of our clocks is a little bit wrong.

Our best guess is that it's still working on something important.
Our second best guess is that we are the thing it's working on.

<sub>[ ↑ back to the chip](#artifact)</sub>

<br><br><br><br><br><br><br><br><br><br>
<br><br><br><br><br><br><br><br><br><br>

<p align="center"><sub>this repository is intentionally empty. the chip is not.</sub></p>
