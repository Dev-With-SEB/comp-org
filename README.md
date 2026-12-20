 ISA Design Project Mission Log

**Student Name:** Stephen Butler
**GitHub Username:** Dev-With-SEB
**Repository:** git.stephenbutler.tech/comp-org
**Semester:** Fall/2026

---

## How to Use This Log

This is a paper-and-pencil design project. You will design a small
instruction set architecture (ISA) over eight missions, each based on one
section of the Nandsmith guide:

https://nandsmith.com/learn/design-your-own-instruction-set

You do not need to build hardware or write a simulator. You will make
design decisions, document them, revise them when later missions force you
to, and prove the result works by hand-assembling and hand-executing a
program in your own ISA.

Complete one mission at a time, in order. Later missions depend on earlier
decisions.

**Format:** Tables, diagrams, and short prose answers. Hand-drawn diagrams
are fine if photographed or embedded clearly.

**Honesty requirement:** If a later mission forces you to change an earlier
decision, that is not a mistake, that is the project working. Document the
revision and explain what forced it.

**Reminder:** Commit and push this file to GitHub after every mission.

---

## Grading Criteria

| Criterion | Weight |
|-----------|--------|
| All eight missions complete with required tables/diagrams | 30% |
| Internal consistency (spec, opcodes, and programs agree) | 25% |
| Justified trade-offs using the guide's vocabulary | 25% |
| Hand-assembly and hand-execution correctness | 10% |
| Final reflection quality | 10% |

---

## Design Brief

Your machine is the M-12. Unless your instructor assigns you a
variation, it must satisfy these fixed constraints:

- Fixed 12-bit instruction word
- Fixed 12-bit data word (two's complement signed integers)
- Between 4 and 8 general-purpose registers
- At least 256 words of addressable memory
- Must be able to execute these four target programs:
  1. max(a, b) — larger of two values
  2. sum_array — sum of 8 consecutive values in memory
  3. countdown — a loop from 7 down to 0
  4. abs_value — absolute value of a signed number

These four programs are the test suite for every decision you make. If a
choice makes one of them impossible or absurd, it is the wrong choice.

---

## Resources

| Resource | Link | Used in |
|---|---|---|
| Nandsmith ISA guide | https://nandsmith.com/learn/design-your-own-instruction-set | All missions |
| Nandsmith — MARIE museum | https://nandsmith.com/computers/marie | Optional reference |
| Nandsmith — LC-3 museum | https://nandsmith.com/computers/lc-3 | Optional reference |
| Your course notes on ISA, two's complement, assembly | [link or "in class"] | Missions 01, 03, 06 |

---

## Mission 01 · The Contract

**Date completed:** 20261218

### Read First

The opening section of the Nandsmith guide: "What an ISA is (and isn't)."

### Big Idea

An ISA is a promise: "if you put these bits in memory, the machine will do
this." It says nothing about how the machine is built.

### Deliverables

1. Restate the M-12 design brief in your own words. List every fixed
   constraint.

   My M-12 uses 12-bit instructions and 12-bit signed data. It uses two's complement, four general registers, and at least 256 memory words. It must run max, sum_array, countdown, and abs_value.

2. In one paragraph, explain the difference between an ISA and an
   implementation. Give one example of two machines with the same ISA
   but different implementations.

   An ISA is the rules for what the CPU can do. The implementation is how the CPU is built. Two CPUs can run the same MIPS instructions but use different circuits inside.

3. For each target program below, list what the ISA must be able to do:

   | Target program | Required capabilities |
   |---|---|
   | max(a, b) | Compare, branch, copy a value |
   | sum_array | Read memory, add, count, loop |
   | countdown | Set a number, subtract, loop |
   | abs_value | Check sign, change sign |

### Experiment (Constraint Change)

**What changed:** The M-12 instruction word shrinks from 12 bits to 8 bits.

**What I expected:**

   - Less room for values and addresses.

**What actually happened:**

   - Two registers and a 4-bit opcode use all 8 bits. SET and branches need other formats. The array loop is harder.

**What I changed / interpretation:**

   - I would need more steps or fewer opcodes. Word size limits what fits.

### Comprehension Questions

1. Why does the ISA deliberately leave out how the hardware works?

   - The ISA says what must happen, not how to wire the CPU.

2. Can two different instruction sets run on the same physical machine? Explain.

   - Yes, if the machine supports both or runs an emulator.

3. What is the most demanding capability in the four target programs, and why?

   - sum_array, since it needs memory and a loop.

---

## Mission 02 · Choose Your Operand Style

**Date completed:** 20261218

### Read First

Nandsmith guide, "Decision 1: how many operands?"

### Big Idea

How many things one instruction can name changes instruction count,
instruction size, and hardware complexity all at once.

### Deliverables

1. Choose one operand style for the M-12:

   - Stack (0 operands)
   - Accumulator (1 operand)
   - Two-address (2 operands)
   - Three-address load/store (3 operands)

   I chose two-address. The first register is also the result.

2. Show c = a + b written in your chosen style.

   ```asm
   MOV v2, v0 ; v2 = a
   ADD v2, v1 ; v2 = a + b
   ```

3. Write the max(a, b) target program as a sequence of instructions in
   your chosen style. Pseudocode is fine, but use your style faithfully.

   Start with v0 = a and v1 = b:
   ```asm
   CMP v0, v1
   BLT use_b
   JMP done
   use_b:
   MOV v0, v1
   done:
   HLT
   ```

4. Fill in this table:

   | Operand style I chose | Why |
   |---|---|
   | Two-address | It fits four registers into 12 bits and keeps the code easy to read. |

### Experiment (Constraint Change)

**What changed:** You must now use the opposite style (if you chose
two-address, use three-address; if you chose accumulator, use stack).

**What I expected:**

   - Some math may use fewer steps, but needs more register bits.

**What actually happened:**

   - A three-address ADD can use ADD v2, v0, v1. It names three registers, or 6 register bits. For max, I can use CMP v0, v1, BLT use_b, MOV v2, v0, JMP done, use_b: MOV v2, v1, done: HLT. This is 6 instructions, compared with 5 when I overwrite v0.

**My interpretation:**

   - With 8 bits, two-address is easier to fit.

### Comprehension Questions

1. Why do fewer operands mean shorter instructions but more instructions
   per program?

   - Fewer named values save bits, but may need extra moves.

2. Why do three-address machines usually separate load/store from
   arithmetic?

   - They do math in registers, so memory uses separate instructions.

3. Which operand style would make sum_array most painful, and why?

   - A stack style would need lots of pushes and pops for the array.

---

## Mission 03 · The Encoding Budget

**Date completed:** 20261218

### Read First

Nandsmith guide, "Decision 2: the encoding."

### Big Idea

The instruction word is a fixed budget. Opcode bits, register bits, and
immediate/address bits all compete for the same 12 positions.

### Deliverables

1. Draw every instruction format your ISA needs. Use a diagram like this
   and fill in real bit ranges:
11 10  9  8  7  6  5  4  3  2  1  0
[ opcode | rd | rs | immediate/address ]

   ```text
   Bits:       11 10 9 8 7 6 5 4 3 2 1 0
   Register:   [opcode][dest][src][unused]
   Immediate:  [opcode][dest][signed value]
   Branch:     [opcode][signed PC offset]
   No args:    [opcode][zero bits]
   ```
   The branch target is PC + 1 + offset. Unused bits are zero.

2. Fill in your opcode table. Add rows for every operation in your ISA:

   | Mnemonic | Operation | Format | Opcode (binary) | Notes |
   |---|---|---|---|---|
   | SET | Set small number | Immediate | 0000 | -32 to 31 |
   | MOV | Copy register | Register | 0001 | dest = source |
   | ADD | Add registers | Register | 0010 | dest += source |
   | ADI | Add small number | Immediate | 0011 | dest += value |
   | SUB | Subtract | Register | 0100 | dest -= source |
   | NEG | Change sign | Register | 0101 | One register |
   | CMP | Compare | Register | 0110 | Sets Z and L |
   | JMP | Jump | Branch | 0111 | Always |
   | BEQ | Equal branch | Branch | 1000 | Z = 1 |
   | BNE | Not equal branch | Branch | 1001 | Z = 0 |
   | BLT | Less branch | Branch | 1010 | L = 1 |
   | LDR | Read memory | Register | 1011 | dest = mem[source] |
   | STR | Write memory | Register | 1100 | mem[source] = dest |
   | HLT | Stop | No args | 1101 | Stop program |

   v0=00, v1=01, v2=10, v3=11. CMP compares signed values. Math sets Z when its result is zero. CMP also sets L for less than. BLT uses L. Other math clears L. Math wraps at 12 bits. Memory uses addresses 0 to 255.

3. Answer:

a. What is the largest immediate value your format can encode?
b. How many operations could you support if you removed one register
   bit? Why did you choose the split you chose?
c. Did Mission 02's operand decision have to change to fit 12 bits?
   What changed and why?

   a. The largest signed immediate is 31. The smallest is -32.

   b. Four opcode bits allow 16 operations. Taking away a register bit would allow only two registers in that field.

   c. No. Two-address still fits. I used different formats for numbers and branches.

### Experiment (Constraint Change)

**What changed:** Your register field grows from 2 bits to 3 bits.

**What I expected:**

   - Less room for numbers.

**What actually happened:**

   - A register format becomes 4 + 3 + 3 + 2 bits. An immediate format becomes 4 + 3 + 5 bits. Signed immediates drop to -16 through 15.

**My interpretation:**

   - Giving bits to registers takes them away from other fields.

### Comprehension Questions

1. Why do real ISAs use multiple instruction formats instead of one?

   - Different jobs need different fields.

2. What is the advantage of keeping fields in the same bit position in
every format?

   - Keeping fields in one spot makes decoding easier.

3. Why would fixed-length instructions be easier to fetch and decode than
variable-length ones?

   - The CPU knows exactly where each instruction ends.

---

## Mission 04 · Registers

**Date completed:** 20261218

### Read First

Nandsmith guide, "Decision 3: registers."

### Big Idea

Registers are the fastest storage and the cheapest to name but every
register bit is one less bit somewhere else.

### Deliverables

1. Fill in your register table:

   | Number | Name | Purpose | Special behavior |
   |---|---|---|---|
   | 0 | v0 | General value | None |
   | 1 | v1 | General value | None |
   | 2 | v2 | General value | None |
   | 3 | v3 | General value | None |

2. State how many registers you chose and justify the number against the
12-bit budget.

   I chose four. Each register name needs only two bits.

3. Decide: do you have a hard-wired zero register? Explain why or why not.

   No. I want all four registers free. I can use SET v0, 0 when I need zero.

4. Identify every special-purpose register your machine needs (PC, flags,
stack pointer, link register, etc.) and explain what it does.

   The PC holds the next instruction address. Z and L are flags for branches. I do not need a stack pointer or link register.

### Experiment (Constraint Change)

**What changed:** Your register count drops to 4.

**What I expected:**

   - More moving values around.

**What actually happened:**

   - I already use four. sum_array uses all four for sum, address, count, and value.

**My interpretation:**

   - More registers help, but their names take more bits.

### Comprehension Questions

1. Why does "move" become "add with zero" if you have a zero register?

   - Adding zero leaves a value unchanged, so it can act like a move.

2. Why must the program counter be accessible to the control-flow
instructions?

   - The PC tells a jump where to go next.

3. What is the cost of saving many registers during a subroutine call?

   - Saving more registers takes memory and time.

---

## Mission 05 · Addressing Modes

**Date completed:** 20261218

### Read First

Nandsmith guide, "Decision 4: addressing modes."

### Big Idea

An instruction has to say where its data lives. The choice of addressing
modes decides whether arrays are natural or nightmarish.

### Deliverables

1. Choose one or two addressing modes for the M-12 and fill in this table:

   | Mode | Syntax example | Effective address calculation | Used for |
   |---|---|---|---|
   | Immediate | SET v0, 5 | No address; use 5 | Small numbers |
   | Register indirect | LDR v3, v1 | Address = v1 | Arrays |

2. Show how your ISA accesses element i of an array that starts at
address base. Write the relevant instructions for sum_array.

   For an array starting at 16, element i is at 16 + i. This loop reads addresses 16 to 23:
   ```asm
   SET v0, 0 ; sum
   SET v1, 16 ; address
   SET v2, 8 ; count
   loop:
   LDR v3, v1
   ADD v0, v3
   ADI v1, 1
   ADI v2, -1
   BNE loop
   HLT
   ```

3. Justify why you did not choose the other modes from the guide.

   Direct, indexed, and base-plus-offset modes need more address bits`. I kept it simple.

4. State the rule: what happens if your sum_array program must add 8
values? Is unrolling 8 copies acceptable, or does your ISA support a
loop over memory? Explain.

   I use a loop over memory. Eight copies could work, but the loop is shorter.

### Experiment (Constraint Change)

**What changed:** Your only addressing mode becomes direct (the
address is fixed inside the instruction).

**What I expected:**

   - Arrays would be harder.

**What actually happened:**

   - I would need eight fixed load addresses instead of one moving address. A 4-bit opcode and 8-bit address leave no register field.

**My interpretation:**

   - Register indirect works better for arrays.

### Comprehension Questions

1. What is the difference between immediate and direct addressing?

   - Immediate is the value itself. Direct gives a memory address.

2. Why is register-indirect addressing useful for arrays?

   - One register can point to many array elements as it changes.

3. Why is PC-relative addressing important for code that can be loaded
anywhere in memory?

   - Relative branches still work if the whole program moves.

---

## Mission 06 · Control Flow

**Date completed:** 20261218

### Read First

Nandsmith guide, "Decision 5: control flow."

### Big Idea

A machine that cannot decide is a calculator. Branches, loops, and calls
are what make it a computer.

### Deliverables

1. Choose your branch mechanism:

- Flags set by the ALU, then branch on a flag, or
- Compare two registers inside the branch instruction, or
- Something else (describe it precisely).

   I use flags. CMP sets Z for equal and L for signed less than. ADI and other math set Z when the result is zero.

2. Fill in your control-flow instruction table:

   | Mnemonic | Operation | Format | Opcode | Condition |
   |---|---|---|---|---|
   | JMP | Jump | Branch | 0111 | Always |
   | BEQ | Branch | Branch | 1000 | Z = 1 |
   | BNE | Branch | Branch | 1001 | Z = 0 |
   | BLT | Branch | Branch | 1010 | L = 1 |

3. Write the countdown target program in your ISA. Show the loop
structure, the decrement, and the exit condition.

   ```asm
   SET v0, 7
   loop:
   ADI v0, -1
   BNE loop
   HLT
   ```
   ADI updates Z, so the loop stops when v0 is zero.

4. If your ISA supports calls, describe how the return address is saved.
If it does not, explain why the target programs don't require calls.

   I did not add calls. None of the four programs needs them. A jump outside the code is an error.

### Experiment (Constraint Change)

**What changed:** Replace your branch mechanism with the other one (flags
become register-compare, or the reverse).

**What I expected:**

   - Less need for flags, but longer branches.

**What actually happened:**

   - The loop could use SET v1, 0 and BNE v0, v1, loop. Two register fields leave only four offset bits with a 4-bit opcode.

**My interpretation:**

   - Comparing in the branch avoids old flags, but costs bits.

### Comprehension Questions

1. Why does a loop require at least one backward branch?

   - A backward branch repeats earlier instructions.

2. What is the difference between a jump and a branch?

   - A jump always moves. A branch only moves if a test passes.

3. Why is a link register or return-address stack necessary for calls?

   - A call must save where to return.

---

## Mission 07 · The Assembler

**Date completed:** 20261218

### Read First

Nandsmith guide, "The assembler."

### Big Idea

Text labels and mnemonics are for humans. The assembler is the translator
that turns them into the bits your ISA promises to interpret.

### Deliverables

1. Define your assembly syntax rules:

   | Element | Syntax rule | Example |
   |---|---|---|
   | Instructions | Name, then operands | ADD v0, v1 |
   | Registers | v0 through v3 | v2 |
   | Immediates | Signed decimal | ADI v0, -1 |
   | Labels | Name with colon | loop: |
   | Comments | Semicolon | ; count down |

2. Define any data directives your assembler supports (`.word`, .byte,
etc.) and what they place in memory.

   .word puts one 12-bit value in memory. I do not need .byte.

3. Describe your assembler's two-pass algorithm:

- Pass 1: what does it record?
- Pass 2: what does it encode, and how are labels resolved?

   Pass 1 records label addresses. Pass 2 makes the machine code and replaces labels with offsets from the next instruction.

4. Write a small assembly program containing a forward reference (a
branch to a label defined later) and show the label resolution step.

   ```asm
   JMP done
   SET v0, 5
   done:
   HLT
   ```
   done is at address 2. At address 0, the offset is 2 - (0 + 1) = 1. The code for JMP is 0111 00000001.

### Experiment (Constraint Change)

**What changed:** Your assembler becomes one-pass.

**What I expected:**

   - Forward labels would be a problem.

**What actually happened:**

   - JMP done comes before the done label, so its address is not known yet.

**My interpretation:**

   - One pass would need to save a fix-up for later.

### Comprehension Questions

1. Why are two passes the classic solution for label resolution?

   - The first pass finds labels. The second can use them.

2. What is the difference between an instruction mnemonic and a data
directive?

   - A mnemonic is an instruction. A directive places data or gives assembler rules.

3. What should the assembler do when it sees an opcode that is not in
your opcode table?

   - It should show an error, not guess.

---

## Mission 08 · Validation

**Date completed:** 20261218
**Final checkpoint passed:** [Yes / No]

### Read First

No new reading. This mission proves the whole spec holds together.

### Big Idea

A design is only real when a program written in it can be encoded into
bits and executed by hand.

### Deliverables

1. Choose one target program that includes at least one branch
(`countdown` is recommended) and write it in your assembly language.

   I chose countdown:
   ```asm
   SET v0, 7
   loop:
   ADI v0, -1
   BNE loop
   HLT
   ```

2. Hand-assemble it. Produce a table with one row per instruction:

   | Address | Assembly | Machine code (binary) | Machine code (hex) |
   |---|---|---|---|
   | 0 | SET v0, 7 | 0000 00 000111 | 0x007 |
   | 1 | ADI v0, -1 | 0011 00 111111 | 0x33F |
   | 2 | BNE loop | 1001 11111110 | 0x9FE |
   | 3 | HLT | 1101 00000000 | 0xD00 |

   The branch offset is 1 - (2 + 1) = -2.

3. Hand-execute at least six instructions. Show the state after each
instruction:

   | Step | PC | Instruction executed | Registers changed | Memory changed | Notes |
   |---|---|---|---|---|---|
   | 1 | 0 | SET v0, 7 | v0 = 7 | None | Z=0 |
   | 2 | 1 | ADI v0, -1 | v0 = 6 | None | Z=0 |
   | 3 | 2 | BNE loop | None | None | Goes to 1 |
   | 4 | 1 | ADI v0, -1 | v0 = 5 | None | Z=0 |
   | 5 | 2 | BNE loop | None | None | Goes to 1 |
   | 6 | 1 | ADI v0, -1 | v0 = 4 | None | Z=0 |
   | 7 | 2 | BNE loop | None | None | Goes to 1 |
   | 8 | 1 | ADI v0, -1 | v0 = 3 | None | Z=0 |
   | 9 | 2 | BNE loop | None | None | Goes to 1 |
   | 10 | 1 | ADI v0, -1 | v0 = 2 | None | Z=0 |
   | 11 | 2 | BNE loop | None | None | Goes to 1 |
   | 12 | 1 | ADI v0, -1 | v0 = 1 | None | Z=0 |
   | 13 | 2 | BNE loop | None | None | Goes to 1 |
   | 14 | 1 | ADI v0, -1 | v0 = 0 | None | Z=1 |
   | 15 | 2 | BNE loop | None | None | Does not jump |
   | 16 | 3 | HLT | None | None | Stops |

4. State the final result and confirm it matches what the program should
do.

   The final value is v0 = 0. The loop went from 7 to 0.

### Consistency Checklist

Before submitting, verify:

- [x] Every mnemonic in my assembled program appears in my Mission 03 opcode table
- [x] Every register I used appears in my Mission 04 register table
- [x] Every addressing mode I used appears in my Mission 05 table
- [x] Every branch condition I used appears in my Mission 06 table
- [x] My hand-assembled binary matches my Mission 03 format diagrams
- [x] The hand-execution reaches the correct answer

### Experiment (Final Constraint Change)

**What changed:** Your instructor gives you a fifth target program:
`count_ones(x)` — count the number of 1 bits in a 12-bit value.

**What I expected:**

   - I would need a way to test bits.

**What actually happened:**

   - There is no AND or shift instruction. I would need to add one or use a long math method. I kept the original 14 instructions.

**My interpretation:**

   - New programs can show missing features. Real ISAs add extensions for this reason.

### Comprehension Questions

1. Which target program came closest to being impossible in your ISA? Why?

   - sum_array, since it needs memory and all four registers.

2. What is the single decision you would change if you started over?

   - I would consider a bit test or shift instruction.

3. What does "Turing complete" mean, and is the M-12 Turing complete?

   - Turing complete means it can run any computable task with enough memory and time. My M-12 has fixed memory, so it is not strictly Turing complete.

---

## Final Reflection

**Length:** 400–700 words total. Complete prose. No bullet points.

### Prompt 1: The Trade-Off Spiral

You made eight decisions, and later decisions kept forcing you to revisit
earlier ones. Describe the most important revision you made and why the
constraint forced it. What does this tell you about why real instruction
sets look the way they do?

### My Response

At first I thought making a small MIPS-like instruction set would be simple. I wanted short names like SET and ADI and registers named v0 through v3. The hard part was the 12-bit limit. Every time I gave bits to one thing, I had fewer bits for something else. I kept four registers because each one only needs two bits to name. I also kept two-address math so I would not need three register fields in one instruction. The biggest change was using more than one instruction format. A register ADD does not need the same fields as SET or JMP. Trying to force them all into one format would waste space. I also had to make branches relative to the PC so a label could fit into eight bits. This showed me that real instruction sets are not just lists of commands. The bit layout matters as much as the names.

### Prompt 2: From Lecture to Design

You studied ISAs in class before this project. What did you know about
instruction sets that turned out not to matter when you had to design one?
What did you not know that turned out to matter most?

### My Response

In class I used MIPS instructions that were already made. I knew registers held values and branches could make loops. I did not have to think about how many bits an opcode needed or where an immediate value would go. When I started this project, I thought I could just pick the instructions I liked and be done. That was not enough. I had to check that each instruction could really fit into 12 bits. I also had to decide what happens to the flags after math. Without that rule, my countdown loop might never stop. The array program was another good test. It needed a sum, an address, a count, and a value being read. That used all four registers. I learned that even a small program can push a small design pretty hard.

### Prompt 3: The Honest Limitation

You never built this machine. You never watched its datapath move or its
decoder fire. What could still be wrong with your ISA that paper design
cannot reveal? What would a real construction or simulator expose?

### My Response

I did not build the CPU or run a simulator. I only wrote the rules and stepped through one program by hand. I could still have mistakes in the rules that I did not notice. For example, a real decoder might treat unused bits the wrong way. A branch might use an old flag by mistake. A memory address could go outside the 256 words. Signed overflow is another problem, since 12-bit values only go from -2048 to 2047. The absolute value of -2048 cannot be positive in this format. A simulator would help test more values and catch these cases. Hardware would also show whether the design is easy to build. My paper design shows how it should work, but not that every case really works. I think the main thing I learned is that a small ISA still needs clear rules. If one rule is vague, two people could build different machines from the same plan.

---

## Submission Checklist

Before submitting, confirm:

- [x] All eight mission sections complete
- [x] Every mission has its required tables and diagrams
- [x] Every mission has a documented constraint-change experiment
- [x] Every mission's comprehension questions are answered in my own words
- [x] Mission 08 hand-assembly and hand-execution tables are complete
- [x] The Consistency Checklist in Mission 08 is checked
- [x] Final reflection is 400–700 words in complete prose
- [x] This file is committed and pushed to GitHub
- [ ] No secrets or tokens appear anywhere in this file ( super secret thingy )

---

## Final Note

> "If you can only read an instruction set, you read a spec. If you can
> justify why every bit is where it is, you designed one."
