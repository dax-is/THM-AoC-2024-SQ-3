# THM AoC 2024 SideQuest 3

> I'm writing this explaination almost 2 years since I actually tackled the challenge, so some details may be a bit fuzzy. For an actual good writeup check out [Jaxafed's writeup](https://jaxafed.github.io/posts/tryhackme-aoc2024_sidequest_three/).

This is my solution for the third challenge in TryHackMe's Advent of Cyber 2024. This is my first rodeo when it comes to memory exploitation and it was a blast learning about all the techniques (the houses) used to perform heap buffer overflow exploitation in libc.

The exploit script contains all my attempts at cracking the vulnerable application. It does not have a 100% success rate, and I could not reproduce the exploit when the vulnerable application was running on my own machine (Arch Linux), even though it was using the same version of libc.

# How it works

The application in question is a Linux application, and it's using libc, meaning that memory allocation is handled by libc. Asking the kernel for memory using `mmap` is slow, so during a `malloc` what libc does is ask for a (much) larger block of memory from the kernel. This way subsequent calls to `alloc`, if it fits within the previous page, will not actually require a `syscall`.

To keep track of what memory is being used, libc attaches some metadata at the end of `malloc`'ed memory. This is something we can overwrite, as it's just barely available right after our chunk.

---

So what is our end goal here exactly? Well, a shell. We need to trick the application into somehow executing `system("/bin/sh")`. So how do we do this?

First of all we need addresses for the `system` function and the `"/bin/sh"` literal. Luckily these are both available in the libc module, and we have a copy of the exact libc module used by the vulnerable application. So if we know `libc`'s base address, we can calculate the actual addresses of `system` and `"/bin/sh"` in the target application's memory space.

To get started with leaking `libc`'s address we first have to somehow make this application perform a `free`. The problem however is that we do not have the option to free anything, we can only allocate and edit. Luckily we can borrow a technique used in House of Orange to force a free: allocating more memory than we have available in this chunk.

To force our first free call, we have to first make `libc` think that our initial chunk is much smaller than it actually is. We can do that by simply sending a bunch of nonsense data, filling up our first buffer, and then immediately writing a small 8-byte number after (which we can do because of the 16-byte buffer overflow).

When we now allocate a memory block larger than the top chunk size we had overidden, `libc` will silently free the previous chunk. If we now make another smaller allocation, we can directly leak a memory address which resides in `libc`. In my case the leaked address was always exactly located at `libc.main_arena+0x64a`, so by subtracting both 0x64a and the address of `libc.main_arena` we have the base address for `libc`. We can now also find the exact address for the `/bin/sh` string and `system` function in the target application, using our local copy of `libc`. We also leak the current heap address since we're going to be needing that later as well.

---

Next up is tcache corruption. Unfortunately because I did this challenge so long ago I do not recall how this works exactly, but I can give a short summary.

The actual goal of tcache corruption is to allow us to allocate memory at addresses we control. For example, if we know that our application has a known way of calling `system`, we could "allocate" memory at the address where the first parameter is stored, and replace it with our own value.

In my exploit, I use tcache corruption multiple times to overwrite both the `__exit_funcs` table, and the `pointer_guard`. We can use `__exit_funcs` to make the application execute `/bin/sh` on exiting, however it is protected by the aforementioned pointer guard. For this reason we also corrupt the `pointer_guard` and replace it with zeroes, meaning we can now encrypt our new pointers to `__exit_funcs` properly, allowing us to pop a shell once we tell the application to exit.

---

Seeing the shell pop for the first time on my testing machine, and then eventually on the actual challenge machine, was incredible to see. I had never done memory exploitation before, let alone memory exploitation on a relatively "new" libc version, where most of the information on the internet alone was not enough to actually solve the challenge. I'm also super exstatic about the fact that I was able to solve this all on my own (with research of course), as at multiple points I was super ready to give up.
