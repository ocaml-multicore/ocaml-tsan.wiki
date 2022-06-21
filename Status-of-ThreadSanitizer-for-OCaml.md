
Google is behind LLVM's ThreadSanitizer, an effective approach to locate data races in concurrent code bases. The goal of this work is
- to extend the approach to full OCaml 5.0 and
- to keep the run-time and instrumentation overhead as low as possible


Background
----------

There are two components to ThreadSanitizer (TSan):
1. **A run-time library** to track accesses to shared data and report races
2. **Compiler instrumentation** that emits calls to the run-time library

Internally the run-time library in 1. combines two existing approaches (described in more detail in the WBIA'09 paper):
- **locksets** - associated with each shared memory location (an empty lockset intersection indicates a potential race)
- **a happens-before (HB) relation** - to communicate event orderings that we are certain of

This information is maintained as a “shadow state” in a separate memory region, and updated at every (instrumented) memory access.
A data race is reported every time two memory accesses are made to overlapping memory regions, and:
- one of them is a write, and
- there is no established happens-before relation between them.

The run-time library is reusable across different programming languages (C,C++,Go, ...). Overall the task is therefore primarily no.2 above - and adjusting the effort to fit specifics of OCaml and its run-time system.

Status
------

For OCaml there have been two supplementary efforts - ideally these should be combined:

- Anmol's initial prototype extending the OCaml compiler to emit TSan instrumentation
- Sadiq has been running TSan on the OCaml runtime, investigating reported data races, and annotating the C run-time to reduce false positives

Briefly, Anmol's prototype
- add's a new `cmm`-based compiler pass adding instrumentation
- the new pass instruments
  - functions with `__tsan_func_entry` and `__tsan_func_exit`
  - loads and stores with `__tsan_readN` and `__tsan_writeN`
- as an optimization the pass currently doesn’t instrument 
  - immutable values (since they won't have races) or
  - initializing writes (since they are already protected by a barrier making sure they are visible to all threads)

Anmol's work has been taken up by Olivier (@OlivierNicole).

As of now, memory accesses are properly instrumented and running with ThreadSanitizer already allows to detect data races. The observed slowdown is about 6-7x.

Remaining pitfalls are:
- Backtrace reporting is tricky to implement correctly as it relies on the compiler inserting calls to `__tsan_func_entry()` and `__tsan_func_exit` at the right places, which is hard to do in the presence of tail calls, exceptions and effects. For this reason, for the moment those calls are not emitted except in the C runtime. The consequence is that in data race reports, the second backtrace show (the “previous” backtrace) is incomplete (only shows C locations) and may be incorrect.
- Some data race reports concern the runtime and not the responsability of the programmer. It is very hard to eliminate all the reports in the runtime (see [ocaml#11040](https://github.com/ocaml/ocaml/issues/11040)). For this reason, in the future we may want to silence these reports by default.


Work items
----------

- Get TSan running smoothly for pure OCaml code :heavy_check_mark: 
- Instrumentation of atomic variables :heavy_check_mark: 
- Address and/or decide on the below challenges
- Measure overhead of approach. We expect the overhead to be significantly lower than, e.g., Go or C/C++ where mutability is the default. :heavy_check_mark: *(Overhead has been evaluated to roughly 6-7x.*)
- Test approach on larger code bases (**in progress**)
- Extend to support TSan-instrumented C-code called through the FFI :heavy_check_mark: *(Works pretty much out of the box)*
- Extend with a suppression mechanism that disables tracking or silences warnings for selected parts of the code (similar to the C TSan)
- Extend to bytecode interpreter (not a priority ATM)

**Challenges**

- Anmol and Francois: In the OCaml run-time system values can change address which means that the run-time library looses track of any relations. If there is a race on such a value with two accesses happening before/after such an address change, this could mean that the race is not detected. This can be caused by a GC promotion from the minor to the major heap.
  - Sadiq: Since a global lock is taken during garbage collections, there should be no data race in this situation.
  - For TSan to take it into account, however, we will need to selectively instrument the runtime.
- Jan: What happens when a heap memory location is reclaimed and reused for a new value? Does this potentially cause false alarms?
  - Olivier: Not as long as TSan can establish a happens-before relation between accesses to the old value and accesses to the new value. For this we need to make sure that TSan considers collections as a synchronization event.
- Instrumentation is based on `__tsan_func_entry` and `__tsan_func_exit`. Do tail-calls require special TSan treatment?
- `Lazy` values gets special treatment in the compiler: they have internal state and are short-circuited once they have been forced. Do they need special TSan treatment?
- TSan may report false positives when the synchronization falls outside the synchronization primitives that the race detector understands (see, e.g., ThreadSanitizer paper sec.6.4). We should therefore make sure that OCaml 5.0's most common synchronization primitives are understood.
  **Example:** TSan correctly reports no data race on this code:
  ```ocaml
  type t = { mutable x : int }

  let v = { x = 0 }

  let sem = Semaphore.Binary.make false

  let _ =
    let t1 = Domain.spawn (fun () ->
      v.x <- 10;
      Semaphore.Binary.release sem;
      Unix.sleep 1)
    in
    let t2 =
      Domain.spawn (fun () ->
          (*Semaphore.Binary.acquire sem;*)
          ignore (Sys.opaque_identity v.x);
          Unix.sleep 1)
    in
    ignore @@ List.map Domain.join [t1; t2]
  ```
  but incorrectly reports one on the same code, synchronized using an atomic boolean:
  ```ocaml
  type t = { mutable x : int }

  let v = { x = 0 }

  let v_modified = Atomic.make false

  let _ =
    let t1 = Domain.spawn (fun () ->
      v.x <- 10;
      Atomic.set v_modified true;
      Unix.sleep 1)
    in
    let t2 =
      Domain.spawn (fun () ->
          while not (Atomic.get v_modified) do () done;
          ignore (Sys.opaque_identity v.x);
          Unix.sleep 1)
    in

    ignore @@ List.map Domain.join [t1; t2]
  ```
  This is because to establish the happens-before relation between the write and read to `v`, one needs to observe that `v` is only read when `v` becomes true, which happens only after the write. But TSan instrumentation only knows about the memory locations, not about their contents nor about conditions in the program.

Caveats
-------

- A pure HB-based race-detector depends on scheduling and may thus miss races. For this reason TSan combines the two approaches.
- TSan may still yield false alarms though, as some coordination using variables is not representable using only locksets and the HB-relation (sec.6.4 of WBIA'09 paper).
- TSan investigates *a particular execution* and may also miss races - even using the combined mode.


Resources
---------

- Repositories and PRs
  - Anmol's repo: https://github.com/anmolsahoo25/ocaml/tree/multicore-pr+tsan
  - Olivier's repo (state of current work): https://github.com/OlivierNicole/ocaml/tree/tsan
  - ocaml/ocaml#11040 issue https://github.com/ocaml/ocaml/issues/11040
  - ocaml/ocaml#11110 PR https://github.com/ocaml/ocaml/pull/11110
- Anmol's blog post: https://anmolsahoo25.github.io/blog/thread-sanitizer-ocaml/
- Clang/LLVM TSan documentation: https://clang.llvm.org/docs/ThreadSanitizer.html
- Google Sanitizer wiki:
  - TSan C/C++ Manual: https://github.com/google/sanitizers/wiki/ThreadSanitizerCppManual
  - TSan Algorithm: https://github.com/google/sanitizers/wiki/ThreadSanitizerAlgorithm
- Slides from GCC Cauldron 2012: https://gcc.gnu.org/wiki/cauldron2012?action=AttachFile&do=get&target=kcc.pdf
- Papers
  - Serebryany and Iskhodzhanov: *ThreadSanitizer – data race detection in practice*, WBIA'09 https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/35604.pdf
  - Chabby and Ramanathan: *A Study of Real-World Data Races in Golang*, PLDI'22 https://arxiv.org/pdf/2204.00764.pdf
  - Ahmad et al.: *Kard: Lightweight Data Race Detection with Per-Thread
Memory Protection*, ASPLOS'21 https://web.ics.purdue.edu/~ahmad37/papers/ahmad-kard.pdf
- ThreadSanitizer Google group: https://groups.google.com/g/thread-sanitizer