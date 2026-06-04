# Stage 3 — Bit Manipulation

**Module:** stage3/bit-manipulation.md  
**Goal:** Master bitwise operations — they show up in competitive coding rounds and embedded/DevOps contexts.  
**Prerequisites:** Stage 1 (Big-O), Python 101.1 (integers).

---

## 1. Binary Basics

Computers store integers in binary. Bit manipulation operates directly on those bits.

```
Decimal 13 → Binary 1101
8 + 4 + 0 + 1 = 13

Bit positions (0-indexed from right):
position:  3   2   1   0
value:    8   4   2   1
bits:     1   1   0   1

Python shows binary with 0b prefix:
print(bin(13))   # 0b1101
```

### Python Bit Operations

```python
# Basic operations
a = 12     # 0b1100
b = 10     # 0b1010

print(a & b)    # 8   (0b1000)  — AND: 1 only if both bits are 1
print(a | b)    # 14  (0b1110)  — OR: 1 if either bit is 1
print(a ^ b)    # 6   (0b0110)  — XOR: 1 if bits differ
print(~a)       # -13           — NOT: flip all bits (two's complement)
print(a << 2)   # 48  (0b110000) — shift left: multiply by 2^n
print(a >> 2)   # 3   (0b11)     — shift right: divide by 2^n
```

### Go Bit Operations

```go
package main

import "fmt"

func main() {
    a, b := 12, 10

    fmt.Printf("a=%d, b=%d\n", a, b)
    fmt.Printf("a & b  = %d (0b%b)\n", a&b, a&b)
    fmt.Printf("a | b  = %d (0b%b)\n", a|b, a|b)
    fmt.Printf("a ^ b  = %d (0b%b)\n", a^b, a^b)
    fmt.Printf("^a     = %d (0b%b)\n", ^a, ^a)
    fmt.Printf("a << 2 = %d (0b%b)\n", a<<2, a<<2)
    fmt.Printf("a >> 2 = %d (0b%b)\n", a>>2, a>>2)
}
```

---

## 2. Two's Complement — Negative Numbers

Computers represent negative numbers using **two's complement**: invert all bits, add 1.

```
For 8-bit:
  13 = 00001101

  Invert: 11110010
  Add 1:  11110011 = -13

Verification:
  13 + (-13) = 0
  00001101 + 11110011 = 100000000 → overflow, bottom 8 bits = 00000000 ✓
```

**Why two's complement?**
- Only one representation for zero
- Addition works naturally
- Range for 8-bit: -128 to 127; for 32-bit: -2^31 to 2^31-1

```python
# Python handles arbitrarily large integers, so negatives look different
print(bin(-13))       # -0b1101
print(bin(~13))       # -0b1110 (bitwise NOT = -14)
print(-13 & 0xFF)     # 243 (0b11110011) — shows two's complement in 8 bits
```

---

## 3. Common Patterns

### 3A — Get the ith Bit

```python
def get_bit(num: int, i: int) -> int:
    """Return the i-th bit (0-indexed from right)."""
    return (num >> i) & 1

print(get_bit(12, 0))   # 0  (12 = 0b1100)
print(get_bit(12, 1))   # 0
print(get_bit(12, 2))   # 1
print(get_bit(12, 3))   # 1
```

### 3B — Set the ith Bit to 1

```python
def set_bit(num: int, i: int) -> int:
    """Set the i-th bit to 1, return new number."""
    return num | (1 << i)

print(set_bit(12, 1))   # 14 (0b1110) — set bit 1 to 1
print(set_bit(12, 4))   # 28 (0b11100) — set bit 4 to 1
```

### 3C — Clear (Reset) the ith Bit to 0

```python
def clear_bit(num: int, i: int) -> int:
    """Clear the i-th bit (set to 0)."""
    return num & ~(1 << i)

print(clear_bit(12, 2))  # 8 (0b1000) — clear bit 2
```

### 3D — Update (Set or Clear) the ith Bit

```python
def update_bit(num: int, i: int, bit: int) -> int:
    """Set the i-th bit to `bit` (0 or 1)."""
    mask = ~(1 << i)
    return (num & mask) | (bit << i)

print(update_bit(12, 2, 0))  # 8  (clear bit 2)
print(update_bit(12, 2, 1))  # 12 (bit already was 1)
print(update_bit(12, 1, 1))  # 14 (set bit 1)
```

### 3E — Check if a Number is Even or Odd

```python
def is_even(n: int) -> bool:
    return (n & 1) == 0

print(is_even(4))   # True
print(is_even(7))   # False
# n & 1 = 0 means LSB is 0 → even
```

### 3F — Swap Two Numbers Without Temp Variable

```python
def swap(a: int, b: int) -> tuple[int, int]:
    a = a ^ b
    b = a ^ b  # b = (a^b)^b = a
    a = a ^ b  # a = (a^b)^a = b
    return a, b

print(swap(5, 9))   # (9, 5)
```

### 3G — Count Number of Set Bits

```python
def count_bits(n: int) -> int:
    """Count set bits (1s) in binary representation."""
    count = 0
    while n:
        count += n & 1
        n >>= 1
    return count

# Faster: n & (n-1) clears the lowest set bit each time
def count_bits_fast(n: int) -> int:
    count = 0
    while n:
        n &= (n - 1)  # clear lowest set bit
        count += 1
    return count

print(count_bits(12))     # 2  (0b1100)
print(count_bits(255))    # 8  (0b11111111)
print(count_bits_fast(12)) # 2
```

### 3H — Power of Two Check

```python
def is_power_of_two(n: int) -> bool:
    """n is power of two iff n > 0 and n & (n-1) == 0."""
    return n > 0 and (n & (n - 1)) == 0

print(is_power_of_two(8))   # True
print(is_power_of_two(6))   # False
print(is_power_of_two(0))   # False
print(is_power_of_two(1))   # True
```

---

## 4. Bit Manipulation in DSA Problems

### 4A — Single Number (Find Element That Appears Once)

All other elements appear twice. Find the one that appears once.

```python
def single_number(nums: list[int]) -> int:
    """
    XOR all elements. Duplicates cancel out (a ^ a = 0).
    Result = the unique number.
    O(n) time, O(1) space.
    """
    result = 0
    for num in nums:
        result ^= num
    return result

print(single_number([2, 3, 2, 4, 4]))  # 3
print(single_number([4, 1, 2, 1, 2]))  # 4

# Trace: 2 ^ 3 ^ 2 ^ 4 ^ 4
# = 2 ^ 2 ^ 3 ^ 4 ^ 4
# = 0 ^ 3 ^ 0
# = 3 ✓
```

### 4B — Missing Number

Given array of n numbers from 0 to n, one is missing. Find it.

```python
def missing_number(nums: list[int]) -> int:
    """
    XOR all indices and all values. Missing number's index won't be cancelled.
    O(n) time, O(1) space.
    """
    result = len(nums)  # include n in the XOR
    for i, num in enumerate(nums):
        result ^= i ^ num
    return result

print(missing_number([3, 0, 1]))     # 2
print(missing_number([0, 1]))          # 2
print(missing_number([9, 6, 4, 2, 3, 5, 7, 0, 1]))  # 8
```

### 4C — Reverse Bits

```python
def reverse_bits(n: int) -> int:
    """
    Reverse 32-bit integer.
    O(1) time and space.
    """
    result = 0
    for i in range(32):
        result <<= 1       # shift result left
        result |= (n >> i) & 1  # add current LSB to result
    return result

print(reverse_bits(0b00000010100101000001110010011100))  # 964176192 (0b00111001011110000010100101000000)
```

### 4D — Sum of Two Integers (No + Operator)

```python
def sum_no_plus(a: int, b: int) -> int:
    """
    Add two integers using bit manipulation.
    XOR gives sum without carries.
    AND << 1 gives carries.
    Repeat until no carries remain.
    O(log max(a,b)) time.
    """
    while b != 0:
        carry = a & b          # bits where both are 1
        a = a ^ b              # sum bits (1 if different)
        b = carry << 1         # shift carries to add in next position
    return a

print(sum_no_plus(3, 5))    # 8
print(sum_no_plus(10, 20))  # 30
print(sum_no_plus(-3, 5))   # 2
```

### 4E — Subsets (Power Set)

Generating all subsets of a set — bit representation is elegant.

```python
def subsets(nums: list[int]) -> list[list[int]]:
    """
    Generate all subsets using bit masks.
    For n elements, there are 2^n subsets.
    For each mask from 0 to 2^n-1, include nums[i] if mask has bit i set.
    O(n * 2^n) time.
    """
    n = len(nums)
    result = []

    for mask in range(1 << n):  # 0 to 2^n - 1
        subset = []
        for i in range(n):
            if mask & (1 << i):  # if bit i is set
                subset.append(nums[i])
        result.append(subset)

    return result

print(subsets([1, 2, 3]))
# [[], [1], [2], [1, 2], [3], [1, 3], [2, 3], [1, 2, 3]]
```

---

## 5. Common Bit Mask Constants

```python
# Useful masks
BIT_0 = 1
BIT_1 = 1 << 1    # 2
BIT_2 = 1 << 2    # 4
ALL_SET = ~0      # all bits set (Python: infinite precision, use mask)

# Check common properties
def is_power_of_4(n: int) -> bool:
    """n is power of 4 iff it's a power of 2 and (n-1) has bits 0 pattern."""
    return n > 0 and (n & (n - 1)) == 0 and (n & 0x55555555) != 0

# Isolate rightmost 1 bit
def rightmost_one(n: int) -> int:
    return n & (-n)

# Isolate rightmost 0 bit
def rightmost_zero(n: int) -> int:
    return ~n & (n + 1)
```

---

## 6. Go — Bit Manipulation

```go
package main

import "fmt"

func getBit(n, i int) int {
    return (n >> i) & 1
}

func setBit(n, i int) int {
    return n | (1 << i)
}

func clearBit(n, i int) int {
    return n & ^(1 << i)
}

func countBits(n int) int {
    count := 0
    for n > 0 {
        count += n & 1
        n >>= 1
    }
    return count
}

func isPowerOfTwo(n int) bool {
    return n > 0 && (n & (n-1)) == 0
}

func singleNumber(nums []int) int {
    result := 0
    for _, n := range nums {
        result ^= n
    }
    return result
}

func main() {
    fmt.Println("Bit operations:")
    fmt.Printf("getBit(12, 0) = %d\n", getBit(12, 0))
    fmt.Printf("setBit(12, 1) = %d\n", setBit(12, 1))
    fmt.Printf("clearBit(12, 2) = %d\n", clearBit(12, 2))
    fmt.Printf("countBits(12) = %d\n", countBits(12))
    fmt.Printf("isPowerOfTwo(8) = %v\n", isPowerOfTwo(8))
    fmt.Printf("isPowerOfTwo(6) = %v\n", isPowerOfTwo(6))
    fmt.Println("Single number:", singleNumber([]int{2, 3, 2, 4, 4}))
}
```

---

## 7. DevOps Angle

| Use Case | Example |
|----------|---------|
| **File permissions (Unix)** | `chmod 755` — 3 bits each for owner/group/other (rwx = 111 = 7) |
| **IPv4 addresses** | 32-bit integer, CIDR mask operations |
| **Subnets** | Network mask `255.255.255.0` = `0xFFFFFF00` = bit operations |
| **Docker build cache key** | XOR of layer hashes to detect changes |
| **Config flags as bits** | Compact flags in Kubernetes resource versions |
| **Error codes** | HTTP status codes as bit fields |
| **Network packet flags** | TCP flags (SYN, ACK, FIN) as bit positions |
| **Consistent hashing** | Virtual nodes mapped via bit rotation |
| **Load balancer health bits** | Bit mask of healthy backends — O(1) update |

```python
# Example: Unix permission check
def can_read(permission_bits: int) -> bool:
    """Check if 'other' has read permission (bit 0 = read for others in chmod)."""
    return (permission_bits & 0o444) != 0

# 755 = rwxr-xr-x = 0b111101101
print(oct(0o755))  # 0o755

# Example: Parse IPv4 as integer
import struct

def ip_to_int(ip: str) -> int:
    """Convert '192.168.1.1' to 32-bit integer."""
    octets = [int(x) for x in ip.split('.')]
    return (octets[0] << 24) | (octets[1] << 16) | (octets[2] << 8) | octets[3]

def int_to_ip(n: int) -> str:
    """Convert 32-bit integer back to dotted IP."""
    return f"{(n >> 24) & 0xFF}.{(n >> 16) & 0xFF}.{(n >> 8) & 0xFF}.{n & 0xFF}"

ip = ip_to_int("192.168.1.1")
print(ip)                    # 3232235777
print(bin(ip))               # 0b11000000101010000000000100000001
print(int_to_ip(ip))         # 192.168.1.1

# Subnet mask check
def is_private_ip(ip: str) -> bool:
    """Check if IP is in private range 10.0.0.0/8."""
    n = ip_to_int(ip)
    return (n >> 24) == 10  # 10.x.x.x

print(is_private_ip("10.0.0.1"))   # True
print(is_private_ip("8.8.8.8"))   # False
```

---

## 8. Exercises

### Exercise 1: Bit Basics

```python
# What is 0b1101 ^ 0b1001?
# Answer: 0b0100 = 4

# What is 14 << 2?
# Answer: 56 (14 * 4)

# What is 48 >> 3?
# Answer: 6 (48 / 8)
```

### Exercise 2: Count Set Bits

```python
def count_bits(n: int) -> int:
    # Implement using n &= (n-1) approach
    pass

assert count_bits(12) == 2   # 12 = 0b1100
assert count_bits(7) == 3    # 7 = 0b111
assert count_bits(0) == 0
```

### Exercise 3: Single Number II

```python
def single_number_ii(nums: list[int]) -> int:
    """
    Every element appears 3 times except one. Find it.
    Hint: Count bits across all numbers. If bit i appears % 3 == 1, it belongs to the answer.
    O(n) time, O(1) space.
    """
    result = 0
    for i in range(32):  # for 32-bit integers
        bit_count = 0
        for num in nums:
            if (num >> i) & 1:
                bit_count += 1
        if bit_count % 3 == 1:
            result |= (1 << i)
    return result

print(single_number_ii([2, 2, 3, 2]))  # 3
print(single_number_ii([0, 1, 1, 1, 2, 1, 0]))  # 2
```

### Exercise 4: Subsets Using Bit Masks

```python
# Generate all subsets of [1, 2, 3] using bit masks
# 0b000 = [] → []
# 0b001 = bit 0 set → [3]
# 0b010 = bit 1 set → [2]
# 0b011 = bits 0,1 set → [2, 3]
# ... verify against expected
```

### Exercise 5: Go — Reverse Bits

```go
func reverseBits(n uint32) uint32 {
    // Return the bits of n in reverse order
    // 0b00000010100101000001110010011100 → 0b00111001011110000010100101000000
}
```