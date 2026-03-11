# C++ Container Selection Guide

## 0. Is the number of elements a fixed amount?

### Yes → 0a. Is all you're doing either pointing to and/or iterating over elements?

- **Yes (0aa):** Use an **array** (either static or dynamically-allocated).
- **No (0ab):** Can you change your data layout or processing strategy so that pointing to and/or iterating would be all you're doing?
  - **Yes (0aba):** Do that → go to **0aa**.
  - **No (0abb):** Go to **§1**.

### No → 0b. Is all you're doing inserting-to/erasing-from the back and pointing to elements and/or iterating?

- **Yes (0ba):** Do you know the largest possible maximum capacity, and is the lowest possible max not too far from that?
  - **Yes (0baa):** Use **`vector`** and `reserve()` the highest possible max capacity. Or use **`boost::static_vector`** for small stack-allocated amounts.
  - **No (0bab):** Use **`vector`** and `reserve()` the lowest possible or most common max capacity. Or **`boost::static_vector`**.
- **No (0bb):** Can you change your data layout or processing strategy so that back insertion/erasure and pointing/iterating would be all you're doing?
  - **Yes (0bba):** Do that → go to **0ba**.
  - **No (0bbb):** Go to **§1**.

---

## 1. Is the use of the container stack-like, queue-like, or ring-like?

- **Stack-like:** Use **`plf::stack`**.
- **Queue-like:** Use **`plf::queue`** (both are faster and configurable in terms of memory block sizes).
- **Ring-like:** Use **`ring_span`** or **`ring_span_lite`**.
- **None of the above:** Go to **§2**.

---

## 2. Does each element need to be accessible via a key? (Associative data)

### No → Go to **§3**.

### Yes → 2a. Is the number of elements small and the type `sizeof` not large?

#### Yes (small count, small type)

- **Is the value also the key? (2aa)**
  - **Yes (2aaa):** Use an **array** or **vector** of elements; sequentially scan for lookups. Benchmark vs `absl::` sets.
  - **No (2aab):** Use a **vector** or **array** of key/element structs; sequentially scan by key. Benchmark vs `absl::` maps.

#### No (large count or large type) → 2ab. Do the elements need to have an order?

##### Yes (ordered) → Is the value also the key?

- **Yes (2abaa):** Can multiple keys have the same value?
  - **Yes (2abaaa):** Use **`absl::btree_multiset`**.
  - **No (2abaab):** Use **`absl::btree_set`**.
- **No (2abab):** Can multiple keys have the same value?
  - **Yes (2ababa):** Use **`absl::btree_multimap`**.
  - **No (2ababb):** Use **`absl::btree_map`**.

##### No (unordered) → Is the value also the key?

- **Yes (2abba):** Can multiple keys have the same value?
  - **Yes (2abbaa):** Use **`std::unordered_multiset`** or **`absl::btree_multiset`**.
  - **No (2abbab):** Is pointer stability to elements necessary?
    - **Yes (2abbaba):** Use **`absl::node_hash_set`**.
    - **No (2abbabb):** Use **`absl::flat_hash_set`**.
- **No (2abbb):** Can multiple keys have the same value?
  - **Yes (2abbba):** Use **`std::unordered_multimap`** or **`absl::btree_multimap`**.
  - **No (2abbbb):** Is on-the-fly insertion and erasure common (as opposed to mostly lookups)?
    - **Yes (2abbbba):** Use **`robin-map`**.
    - **No (2abbbbb):** Is pointer stability to elements necessary?
      - **Yes (2abbbbba):** Use **`absl::flat_hash_map<Key, std::unique_ptr<Value>>`**. Use **`absl::node_hash_map`** if pointer stability to keys is also necessary.
      - **No (2abbbbbb):** Use **`absl::flat_hash_map`**.

> **Note:** If iteration over the associative container is frequent rather than rare, try the `std::` equivalents to the `absl::` containers or **`tsl::sparse_map`**.

---

## 3. Are stable pointers/iterators/references required after non-back insertion/erasure, and/or is there a need to sort non-movable/copyable elements?

### No → Go to **§4**.

### Yes → 3a. Is the order of elements important and/or is there a need to sort non-movable/copyable elements?

- **Yes (3aa):** Will this container often be accessed and modified by multiple threads simultaneously?
  - **Yes (3aaa):** Use **`forward_list`** (for its lowered side-effects when erasing and inserting).
  - **No (3aab):** Do you require range-based splicing between two or more containers?
    - **Yes (3aaba):** Use **`std::list`**.
    - **No (3aabb):** Use **`plf::list`**.
- **No (3ab):** Use **`hive`**.

---

## 4. Is the order of elements important?

### No → Go to **§5**.

### Yes → 4a. Are you almost entirely inserting/erasing to/from the back?

- **Yes (4aa):** Use **`vector`**, with `reserve()` if the max capacity is known in advance.
- **No (4ab):** Are you mostly inserting/erasing to/from the front?
  - **Yes (4aba):** Use **`deque`**.
  - **No (4abb):** Is insertion/erasure to/from the middle frequent compared to iteration or back erasure/insertion?
    - **Yes (4abba):** Is it mostly erasures (not insertions), and can processing of multiple erasures be delayed?
      - **Yes (4abbaa):** Try the **vector `erase_if` pairing approach** (see below) and benchmark against **`plf::list`**. Use **`deque`** with `erase_if` pairing if the number of elements is very large.
      - **No (4abbab):** Go to **§3aa**.
    - **No (4abbb):** Are elements large or is there a very large number of elements?
      - **Yes (4abbba):** Benchmark **`vector`** against **`plf::list`**, or **`deque`** vs **`plf::list`** for very large element counts.
      - **No (4abbbb):** Do you often need to insert/erase to/from the front?
        - **Yes (4abbbba):** Use **`deque`**.
        - **No (4abbbbb):** Use **`vector`**.

---

## 5. Is non-back erasure frequent compared to iteration?

### No → Go to **§6**.

### Yes → 5a. Is the non-back erasure always at the front?

- **Yes (5aa):** Use **`deque`**.
- **No (5ab):** Is the type large, non-trivially copyable/movable, or non-copyable/movable?
  - **Yes (5aba):** Use **`hive`**.
  - **No (5abb):** Is the number of elements very large?
    - **Yes (5abba):** Use **`deque`** with a **swap-and-pop** approach (swap the element to erase with the back element, then `pop_back()`). Benchmark vs **`hive`**.
    - **No (5abbb):** Use **`vector`** with a **swap-and-pop** approach. Benchmark vs **`hive`**.

---

## 6. Can non-back erasures be delayed until a later point in processing?

### No → Use **`hive`**.

### Yes → 6a. Is the type large or is the number of elements large?

- **Yes (6aa):** Use **`hive`**.
- **No (6ab):** Is consistent latency more important than lower average latency?
  - **Yes (6aba):** Use **`hive`**.
  - **No (6abb):** Try the **`erase_if` pairing approach** (below) with **`vector`**, or with **`deque`** if the number of elements is large. Benchmark against **`hive`**.

---

## Appendix: Vector `erase_if` Pairing Approach

Pair the type with a boolean in a vector, then mark the boolean for erasure during processing. Use `erase_if` with the boolean to remove multiple elements at once at the designated later point. Alternatively, if a condition in the element itself identifies it as needing erasure, use that directly with `erase_if` and skip the boolean pairing. If the maximum capacity is known in advance, use `vector` with `reserve()`.
