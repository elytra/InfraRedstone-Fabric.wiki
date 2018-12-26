InfraRedstone is designed to be simpler than vanilla redstone, yet more capable than other alternatives like Project:Red and EnderIO redstone conduits.

=== Components ===
InfraRedstone components fit into two categories: Modules and Cables. Modules accept and/or give out an infra-redstone signal, and cables transfer a signal between modules. Cables can transfer a signal up to 64 blocks, and have no signal decay.

=== Signal ===
Infra-redstone signals are not based on a strength system, like in vanilla redstone. A signal of 32 won't override a signal of 16. Instead, signals are a value from 0-63 based on six bits. If you don't understand binary, [https://whatis.techtarget.com/definition/binary here] is a good primer. Infra-redstone signals are combined in a [https://computer.howstuffworks.com/boolean1.htm bitwise OR] system, so a signal of <code>0b10_0000 (32)</code> and a signal of <code>0b01_0000 (16)</code> will combine into a single signal of <code>0b11_0000 (48)</code>.

=== Connectivity ===
Vanilla redstone has a concept called "[http://bbkr.space/assets/infraredstone/Strong_Power.png strong power (image)]", where redstone signal can transfer from wires, repeaters, and comparators through solid blocks. This can lead to unexpected and often unhelpful behavior, and is likely a reason many beginners get confused by redstone. InfraRedstone has [http://bbkr.space/assets/infraredstone/Strong_Power_2.png no strong power (image)]. While modules can be ''affected'' by strong power, they will not produce it.
When searching for a connection, modules will only search [http://bbkr.space/assets/infraredstone/Connectivity_1.png directly behind (image)], [http://bbkr.space/assets/infraredstone/Connectivity_2.png behind and down (image)], or [http://bbkr.space/assets/infraredstone/Connectivity_3.png behind and up (image)].

=== Redstone ===
Since not every mod will support infra-redstone, the [[Diode]] will output a redstone signal strength of 15 for any infra-redstone signal it receives, and any module will take any redstone value as an input of an infra-redstone value of <code>0b00_0001 (1)</code>. Because of this, diodes outputting into a block will exhibit strong power, but only in that scenario.