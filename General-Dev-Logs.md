# 2024

## March

### A Tangent on Optimization, and ECS
March 1st, 2024

As with anyone interested in coding/software development/computer science is familiar with, I got into a bit too into compulsive optimization. While by the time that I go into the bulk of the coding I stopped, before I started I got very interested in Cache optimizations. Part of this is due to the fact that I'm currently taking a CS course on parallel programming which started with optimizing synchronous algorithms. The low hanging fruit is Cache optimizations.

Prior to this I didn't really understand how the memory architecture works in a computer. I knew the basics of RAM, Storage, and a magical, low capacity bit of memory built into a CPU called the Cache that supposedly makes stuff faster.

Well the first part of this CS course focusing on optimizing synchronous algorithms talked about this.

For those unaware, accessing memory is SLOW. For most programming use cases this doesn't matter, but for stuff like games, or what the course is targeting, scientific computing, this memory access time becomes quite a significant bottleneck. That's where cache comes in.

At it's most basic level, when the CPU reads something from RAM, it doesn't just read a single piece, it grabs all the neighboring pieces at the same time. This is so that when you iterate through a chunk of memory performing computations. Think of memory like a filing cabinet with neat files inside. Say you need something in it and you grab an entire folder. That's sort of what caching does. Although you only at that moment needed to read something from one piece of paper, when you're doing intensive work chances are, you need more than just that paper, you need the next page, an image associated, etc. Luckily for you, everything was inside of that folder so you don't need to go back to the cabinet, open it, and grab another folder. Or at least that would be the best case.

If your algorithm is a bit wonky, that might not happen. Although the actual hardware algorithm that exists in CPUs to manage this cache is quite advanced, it's not black magic, no matter how much it seems to be so, there are limits to what it can do. In general, the "chunk" that the cache grabs at once is actually just a "line", however many sequential bytes that is. For the supercomputers that the course has us doing all of our homework on, this cache line was 64 bytes

Let's consider iterating through a multi-dimensional array. In memory, this array is just a linear array, and depending on what language you're using it might have some fancy syntax sugar to automatically convert your multi-dimension indices into a linear index. When you think about this though, it means that although in it's multi-dimensional representation, an element can have multiple neighbors, in the actual memory of your computer, it only has the 2 elements next to it. This means that if you iterate through the array in the wrong order, you end up skipping through chunks of memory at a time, and because the caching algorithms are at it's core, just grabbing a "cache line", depending on the size of this array, you are hopping beyond the range of this single line, which means instead just grabbing the next element that's stored in your CPU's cache, it's figuratively going back to that filing cabinet and grabbing another folder.

So how does this tie into Unity?

As it turns out, Unity uses C#, and more specifically it uses a fork of .NET from all the way back when the main implementation of it was Mono. A common criticism of C# and it's cousin Java is that memory used by runtimes of these languages are managed. You the programmer has limited control over it and instead a runtime garbage collector exists to manage it. For developers this is great, while they're not free from memory leaks, it's much harder to cause one and no more pesky pointers, stacks, heaps, etc.

However, it's not all sunshine, both these languages are quite old and back when C# was first created by Microsoft, 100 bucks got you a whopping 64 MB of memory, for this reason the garbage collector's primary role is to optimize memory usage, not performance (though it is still a goal). This means that the garbage collector would grab chunks of memory and move them around to pack them together as tightly as possible. While it worked great, it meant that it's possible you get two objects located on the opposite sides of allocated memory, which means random and not sequential reads, which meant you had cache misses. 

Although the garbage collector has gotten much better, it's still prone to producing these issues especially if different objects weren't declared at the same time. So how can we solve this? Structs.

In C#, Structs are value types, this means that if you had an array of structs, the an element of that array would actually be the struct, whereas an array of Objects was actually an array of pointers to those objects. So, a sort of hacky way I could do things is to allocate arrays of structs at a time, and "enable" them when I need them. This keeps them closely packed together as the Garbage Collector would move the entire array when shifting memory around.

So I got to working setting this up, and you can find the code as the class ```StructAllocator``` (note, this class is not thread safe). However, as I was doing this, I very quickly realized that Unity has been doing the same thing, pushing their "Data Oriented Tech Stack", which revolves around their Entity Component System.

Realizing this, and then also realizing that my use case will likely require me to use the (potentially) more configurable Unity Physics, which is available only with ECS, I figured that once I'm done with setting up the basics for Object Zoning, I shall get familiar with DOTS.