![image](https://user-images.githubusercontent.com/69865283/193173995-8fe34099-5109-4254-a716-2330f12d2d23.png)

Not all tasks can be parallelized

![image](https://user-images.githubusercontent.com/69865283/193174588-2fa51ea8-e7f4-4e66-bcb3-da06f521ad1f.png)

![image](https://user-images.githubusercontent.com/69865283/193175794-7cc5f01f-4d93-4828-9186-1b21d7869475.png)


# Concurrent

![image](https://user-images.githubusercontent.com/69865283/193176514-6672c513-e0bf-41b8-b397-73a988533cac.png)

![image](https://user-images.githubusercontent.com/69865283/193176660-e12d8755-50a6-4e70-91c0-c9b20118a965.png)

![image](https://user-images.githubusercontent.com/69865283/193177188-4a095eaa-d91a-41dc-a564-afa233a599d7.png)

![image](https://user-images.githubusercontent.com/69865283/193177227-1510e47e-cc9b-4444-8e5c-861531061615.png)

# Process

![image](https://user-images.githubusercontent.com/69865283/193287362-695306fc-c001-4ff3-ba30-4d39701c7807.png)

# OS

![image](https://user-images.githubusercontent.com/69865283/193288845-80aa36b3-5e0f-47e7-846c-cf192ca486d6.png)

![image](https://user-images.githubusercontent.com/69865283/193289381-927906a4-7250-4a54-bef6-84be2eac6db6.png)

# Scheduling Processes

![image](https://user-images.githubusercontent.com/69865283/193289909-3ed354eb-ab39-4bbd-bf8f-3f7a3c16cc51.png)

# Context Switching

![image](https://user-images.githubusercontent.com/69865283/193291178-44206e08-b6e8-41e8-85b1-01dfab17c0aa.png)

# Threads

![image](https://user-images.githubusercontent.com/69865283/193292298-8ca9a770-6d3a-4ea5-b569-ec8c94bef959.png)

**Switching between the threads in a process is much faster than switching the Process. Since the Process has large context(state) to store and switch between Process by the OS**


# Goroutines

![image](https://user-images.githubusercontent.com/69865283/193292500-5f32caaf-b742-49c5-bc5d-706993fff5a1.png)

**The OS will start the main thread, the switching between the Goroutines is handled by the Go Runtime scheduler**

![image](https://user-images.githubusercontent.com/69865283/193293204-286f4de3-4631-4093-9318-6d614b10479b.png)


# Interleaving

**Leaving the execution of one task and jumps to execute next task.** We never know at which point(instruction) the switch happens.

![image](https://user-images.githubusercontent.com/69865283/193294693-f2855803-4588-4912-9f9f-b19876d1f312.png)

![image](https://user-images.githubusercontent.com/69865283/193295097-62aabff2-5948-4abc-a033-2c84798d99b6.png)

# Race Condition

**Simply, when multiple threads tries to access a resource at the same time the race condition occurs. Technically not same time since Concurrent executes one at a time, race condition occurs when one thread works with one data and before completing that work with that data the next thread started (context switching happened) and the new thread tries to modify/work with that data, again context switch happens now the old task continues its work but the shared data is altered/modified. This condition is race condition**


![image](https://user-images.githubusercontent.com/69865283/193295946-be3628ba-12f1-4e01-b4b6-ed8908e0b207.png)


![image](https://user-images.githubusercontent.com/69865283/193306418-7564e37b-963a-42c8-b98f-866f9c58ab23.png)

![image](https://user-images.githubusercontent.com/69865283/193306458-3cb41967-fc9f-49c9-8ddf-77617d7a2984.png)

![image](https://user-images.githubusercontent.com/69865283/193306495-0f935296-e66b-4a8e-884b-bc8ce03d7865.png)

![image](https://user-images.githubusercontent.com/69865283/193306544-c5433f74-328a-4a2e-a044-b2815a3e4bf0.png)









