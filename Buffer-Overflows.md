## Important Registers

```text
Register    Name                            Function
-------------------------------------------------------------------------------
ESP         Extended Stack Pointer          Marks the top of the stack.
EIP         Extended Instruction Pointer    Marks the location of the next instruction.
EBP         Extended Base Pointer           Marks the base of the stack.
```

## Tools

```text
Tool                        Purpose
-------------------------------------------------------------------------------
Immunity Debugger           A BOFers best friend.
Mona.py                     ???
                            !mona findsmp
                            !mona compare -a esp -f c:\badchar_test.bin
                            !mona jmp -r esp -cpb "\x00\x0A"
IDA
Pattern Create              Create random bytes to identify the offset to the Saved Return Pointer.
                            /usr/share/metasploit-framework/tools/exploit/pattern_create.rb -l LENGTH
Pattern Offset              Find the offset of a pattern created from pattern create.
                            /usr/share/metasploit-framework/tools/exploit/pattern_offset.rb -q 39654138
msfvenom                    Generate a payload.
```

## Resources

[dobufferoverflowgood](https://github.com/justinsteven/dostackbufferoverflowgood) - _Justin Steven_

[Finding Bad Characters](https://bulbsecurity.com/finding-bad-characters-with-immunity-debugger-and-mona-py/) - _Bulb Security (Georgia Weidman)_