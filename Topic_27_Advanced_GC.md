# Topic 27 – Advanced Garbage Collection in .NET

## GC roots and reachability
The GC starts from roots such as active managed references, static fields, registers and runtime handles. It traverses the object graph. Reachable objects remain alive; unreachable objects can be reclaimed. Eligibility does not mean immediate collection.

## Generations
- **Gen 0:** Newly allocated small objects; collected frequently.
- **Gen 1:** Intermediate generation for objects surviving Gen 0 collections.
- **Gen 2:** Long-lived objects; collection can involve a larger portion of the heap.
Surviving objects may be promoted. Exact timing is runtime-controlled.

```csharp
var student = new Student();
Console.WriteLine(GC.GetGeneration(student));
```

## LOH – Large Object Heap
Large allocations, generally around 85,000 bytes or more in current .NET implementations, are typically allocated on the LOH. It is associated with Gen 2 collection behavior; it is not a separate generation. Repeated large allocations can increase memory pressure.

```csharp
byte[] buffer = new byte[100_000];
```

`ArrayPool<T>` can reduce repeated allocations:
```csharp
using System.Buffers;
byte[] rented = ArrayPool<byte>.Shared.Rent(100_000);
try { /* use rented buffer */ }
finally { ArrayPool<byte>.Shared.Return(rented, clearArray: true); }
```
Never use a rented array after returning it.

## POH – Pinned Object Heap
POH was introduced in .NET 5 for pinned allocations. Pinning prevents an object from moving while a stable address is required. LOH concerns allocation size; POH concerns pinning.

## Compaction and fragmentation
Compaction moves live objects together to create larger contiguous free regions. The GC updates managed references when objects move. Not every collection compacts every heap region. The LOH is normally swept rather than compacted during ordinary collections, though LOH compaction can be requested in supported scenarios.

## GC modes
- **Workstation GC:** Commonly used for client applications; balances responsiveness and memory-management overhead.
- **Server GC:** Designed for server workloads; can use multiple GC heaps and dedicated GC threads.
- **Background GC:** Allows much of a Gen 2 collection to run concurrently with application threads, while still requiring coordination pauses.

## Finalization vs Dispose
A finalizer is nondeterministic. When a finalizable object becomes unreachable, the runtime schedules its finalizer; memory is generally reclaimed in a later collection if it remains unreachable. Prefer `IDisposable`, `using`, and `SafeHandle` for deterministic cleanup.

## Memory leaks in managed .NET
A managed leak often means an object is retained by references even though the application no longer needs it. Common causes: unbounded static collections, event handlers not removed, caches without eviction, and unbounded queues.

## Should we call GC.Collect()?
Usually no. The runtime chooses collection timing based on allocation behavior and memory pressure. Manual collection can cause pauses and disrupt the generational strategy. Measure before changing GC behavior.

## Interview answers
**Q1. How does GC identify unused objects?** It starts from GC roots and traverses references. Reachable objects are retained; unreachable objects can be reclaimed.

**Q2. Explain Gen 0, Gen 1 and Gen 2.** Gen 0 contains new short-lived objects and is collected frequently. Survivors may be promoted to Gen 1, an intermediate generation. Longer-lived survivors may reach Gen 2. This focuses collection effort on short-lived objects.

**Q3. What is LOH?** LOH stores large managed allocations, generally around 85,000 bytes or more. It is associated with Gen 2 collection behavior. Pooling or streaming may help when profiling shows allocation pressure.

**Q4. What is POH?** POH is designed for pinned allocations that must not move while pinned. LOH is about size; POH is about pinning.

**Q5. Can memory leaks occur in .NET?** Yes. GC only reclaims unreachable objects. Static lists, event subscriptions, and unbounded caches can keep objects reachable.

**Q6. Why avoid unnecessary GC.Collect()?** It can introduce pauses and disrupt generational collection. The runtime normally manages collection more effectively than arbitrary manual calls.

**Q7. What happens to 100 Student objects if 20 remain reachable and 80 are unreachable during Gen 0 collection?** Assuming ordinary Gen 0 objects, the 80 unreachable objects can be reclaimed. The 20 reachable objects survive and may be promoted to Gen 1. Exact behavior is runtime-controlled.

## Revision checklist
- [ ] GC roots and reachability
- [ ] Generations and promotion
- [ ] LOH vs POH
- [ ] Compaction and fragmentation
- [ ] Workstation, Server and Background GC
- [ ] Dispose vs finalization
- [ ] Memory leaks and GC.Collect()
