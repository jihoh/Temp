---
applyTo: "**/oms/**/*.java,**/sor/**/*.java,**/strategy/**/*.java,**/marketdata/**/*.java,**/risk/**/*.java"
description: Mandatory low-latency rules for Java code on the trading hot path (event processing for orders, market data, routing, risk).
---

# Hot-Path Rules (HFT Java)

These rules apply to any code that runs on the **event-processing path**: everything executed per order, per execution report, per market data tick, per routing or risk decision. That includes code this path calls.

Code that runs only at startup, during configuration, in admin or ops commands, or in tests is **not** hot path. Normal Java is fine there, but it must still not hand allocations to the hot path.

If you can't tell whether code is on the hot path, **treat it as hot path**.

The goals, in this order:

1. Zero allocation per event in steady state.
2. Predictable latency: no locks, blocking or hidden work.
3. Determinism.

## 1. Allocation

Steady-state processing must allocate **zero bytes per event**. Do not rely on escape analysis to remove allocations.

**Never on the hot path:**

- `new` of any object or array. Preallocate at construction and reuse.
- Autoboxing. See section 2 for the hidden sources.
- Varargs calls, including `String.format`, `List.of`, `Arrays.asList`, `Objects.hash` and logger varargs.
- `Optional`, `Stream`, `Collectors`, records or DTOs created per event, and `Iterator` (including for-each over collections).
- `Enum.values()`. It clones the array each call. Cache it in a `static final` array.
- String creation of any kind: concatenation, `toString()`, `String.valueOf`, `substring` or `new String(bytes)`.
- `java.time` types (`Instant`, `LocalDateTime`, `Duration`). Use `long` epoch-nanos or epoch-millis.
- Collections growing or resizing. Pre-size every collection to its maximum expected capacity.

**Do instead:**

- Use **flyweights** over buffers to read and write messages, for example SBE or Agrona `DirectBuffer`.
- **Pool** objects and reuse them. On release, reset every field. A pooled object has exactly one owner at a time.
- **Never retain a reference** to a ring buffer slot, a pooled event or a flyweight after the handler returns. Copy the primitive fields you need.

## 2. Numbers

- **No `BigDecimal` or `BigInteger`.** These are banned anywhere on the hot path.
- **No boxed types:** no `Long`, `Integer`, `Double`, `Boolean` and so on. Use primitives only.
- Watch for hidden boxing:
  - generic collections keyed or valued by numbers (`Map<Long, …>`, `List<Integer>`)
  - `equals` on wrappers
  - logging parameters
  - ternaries that mix primitives and wrappers
  - lambdas over generic functional interfaces (`Function<Long, …>`); use primitive specializations, or better, no lambda at all
- **Prices and quantities are `long` fixed-point**, using one documented scale per instrument type. Examples: price in the smallest tick unit (for example 1/256ths of a 32nd), and quantity in face-value units. Write the unit in the field name or Javadoc.
- **No `double` for any price or quantity that drives an order, a comparison or a risk check.** `double` may appear only inside analytics, such as yield or DV01 math. Convert to fixed-point at the boundary with explicit, documented rounding.
- **Never compare `double` with `==`.**
- **Fixed-point overflow:** multiplication of two scaled values must be proven not to overflow, or checked with a branch. Do not use `Math.multiplyExact` with an exception for control flow on the hot path.
- **Convert fractional and 32nds formats only at the edges:** venue adapters and display. Internally, everything is in ticks.

## 3. Lambdas, method references and functional style

- **Do not create lambdas or method references on the hot path.**
  - Capturing lambdas allocate on every evaluation.
  - Bound method references such as `this::onFill` allocate on every evaluation.
- If a callback is needed, create it **once** at construction, store it in a `final` field and reuse it.
- **No Streams API.** No `forEach(lambda)` on collections. Use plain indexed `for` loops.
- **No `Optional`.** Use sentinel values such as `-1` or `NULL_ID`, and document them.

## 4. Collections and data structures

- **No `java.util` collections keyed or valued by primitives.** `HashMap<Long, V>`, `ArrayList<Integer>` and similar box their contents.
- Use primitive collections that don't allocate: Agrona `Long2ObjectHashMap`, `Long2LongHashMap`, `Int2ObjectHashMap` and similar. Configure them so their iterators are cached and reused, or use the project's own open-addressing maps.
- **Prefer arrays and struct-of-arrays layouts** for hot data. Iterate arrays with an index.
- **No sorting of objects on the hot path.** TimSort allocates. Keep structures ordered on insert, or sort primitive arrays.
- **No `LinkedList` or other node-per-element structures.**
- Size everything at startup. If capacity runs out, that is a defined error path that is logged off the hot path. It must never be a silent resize.

## 5. Strings, text and logging

- **No `String` for identifiers on the hot path.**
  - Use `long` IDs, or a reusable `MutableAsciiBuffer` or `CharSequence` flyweight.
  - Map external string IDs to `long`s at the edge.
- **No regex, `String.split`, `String.format`, `StringBuilder` per event, `intern()` or `String` switch on the hot path.**
- **Logging must be garbage-free and non-blocking.**
  - Use the project's async, binary or preallocated logger, with primitive parameters only.
  - Never build a log message string on the hot path.
  - Never log inside a tight loop.
- Never call `System.out` or `System.err`.

## 6. Exceptions and error handling

- **Exceptions are not control flow.** Return status codes or enum results for expected outcomes such as rejects, validation failures, not found or capacity full.
- Throw only for programming errors or truly unrecoverable states. If an exception must be thrown on the hot path, it must be preallocated and have no stack trace.
- **An exception must never escape an event handler and kill the event loop.** The top-level handler catches, records the error and leaves state consistent.
- **Validate first, then mutate.** Never leave state half-updated on an error path.

## 7. Concurrency

- **Single-writer principle.** Each piece of mutable state is owned and written by exactly one thread. Document the owning thread.
- **No `synchronized`, `ReentrantLock`, `wait`/`notify`, `Thread.sleep`, blocking queues or `CompletableFuture` on the hot path.**
- Pass data between threads only through the established mechanism: the Disruptor or ring buffers, or `VarHandle`/`volatile` with an explicit happens-before relationship.
- No `ConcurrentHashMap` or `Atomic*` on the hot path unless the cross-thread access is explicitly designed and documented.
- Pad or `@Contended`-isolate hot fields written by different threads, to avoid false sharing.
- **No creating threads, executors or timers at runtime.** All threads are created at startup, with affinity configured.

## 8. Time

- **Never call `System.currentTimeMillis()`, `System.nanoTime()` or `Instant.now()` directly in business logic.** Use the injected clock interface, so the code is testable and replay is deterministic.
- Use monotonic time (nanos) for intervals and timeouts. Use wall-clock time only for timestamps sent to venues or recorded in logs.
- **No `java.time` or `TimeZone` conversions on the hot path.** Precompute session boundaries and day rollover at startup or on a timer.

## 9. I/O and system calls

- **No file, network, database or JNDI calls on the hot path,** other than the designated non-blocking venue and market-data transports.
- **No reflection, dynamic class loading, `ServiceLoader`, serialization (`ObjectOutputStream`, JSON libraries) or `System.getProperty`/`getenv` per event.** Read all configuration at startup into final primitive fields.

## 10. JIT- and CPU-friendly code

- **Keep hot methods small,** so they stay under JIT inlining limits.
- **Avoid megamorphic call sites** in the tightest loops. Three or more implementations seen at one interface call site is megamorphic. Prefer `final` classes, or a `switch` on a type or state enum.
- **Prefer explicit state enums with `switch`** over chains of boolean flags or polymorphic state objects created per event.
- **Keep data that is accessed together in contiguous memory.** Avoid pointer chasing across many small objects.
- Don't trade clarity for micro-optimizations without a benchmark that shows the gain.

## 11. Dependencies

- **No new libraries on the hot path without approval.**
- **Approved for the hot path:** the JDK subset these rules allow, plus the project's existing low-latency libraries (for example Agrona, the Disruptor, SBE). Check `pom.xml` for the current list.
- Never use Guava, Apache Commons or Jackson on the hot path.

## 12. Exceptions to these rules

If a rule truly cannot be followed:

- Mark the line with `// HOTPATH-EXCEPTION: <reason, and why it is safe or rare>`.
- Say so explicitly in your response.

Unmarked violations are bugs.

## 13. Verification

When you write or change hot-path code:

- **Add or extend an allocation test** for the changed handler. Drive it with representative events after warm-up, and assert zero bytes allocated per event, using the project's allocation harness or JMH `-prof gc`.
- **Keep the static checks green:** forbiddenapis and ArchUnit rules for hot-path packages.
- **For latency-sensitive changes,** run the relevant JMH benchmark and report before and after numbers.
- **Tests must be deterministic:** injected clock and IDs, no sleeps.