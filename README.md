## 🧠 Java 8 Stream API — Practice Exercises on `List<String>`

A complete set of Java 8 Stream operations you can apply to a `List<String>`, grouped by **difficulty level** and **concept type**.
Each example includes **concise code** and **brief comments** for revision.

---

### ✅ 1. Basic Level — Stream Fundamentals

```java
List<String> list = Arrays.asList("apple", "banana", "mango", "avocado", "grape", "apple", "berry");
```

---

#### 1️⃣ Print all strings

```java
list.stream().forEach(System.out::println); // forEach = terminal operation to process each element
```

---

#### 2️⃣ Print all strings in uppercase

```java
list.stream()
    .map(String::toUpperCase) // map = transforms each element
    .forEach(System.out::println);
```

---

#### 3️⃣ Print all strings whose length > 3

```java
list.stream()
    .filter(e -> e.length() > 3) // filter = keeps only matching elements
    .forEach(System.out::println);
```

---

#### 4️⃣ Count how many strings start with 'A'

```java
long count = list.stream()
    .filter(e -> e.startsWith("a")) // case-sensitive
    .count(); // count = terminal operation returning long
System.out.println("Count: " + count);
```

---

#### 5️⃣ Collect all strings converted to lowercase

```java
List<String> lowerCaseList = list.stream()
    .map(String::toLowerCase)
    .collect(Collectors.toList()); // collect = terminal operation to gather results
lowerCaseList.forEach(System.out::println);
```

---

#### 6️⃣ Sort strings alphabetically

```java
list.stream()
    .sorted() // natural ordering
    .forEach(System.out::println);
```

---

#### 7️⃣ Remove duplicates

```java
list.stream()
    .distinct() // removes duplicates
    .forEach(System.out::println);
```

---

#### 8️⃣ Find the longest string

```java
String longest = list.stream()
    .max(Comparator.comparing(String::length)) // max = terminal operation with comparator
    .orElse("");
System.out.println("Longest: " + longest);
```

---

#### 9️⃣ Find the shortest string

```java
list.stream()
    .min(Comparator.comparing(String::length))
    .ifPresent(s -> System.out.println("Shortest: " + s));
```

---

#### 🔟 Check if any string contains “java”

```java
boolean found = list.stream()
    .anyMatch(e -> e.contains("java")); // anyMatch = returns boolean
System.out.println("Contains 'java': " + found);
```

---

### ⚙️ 2. Intermediate Level — Collectors & Grouping

---

#### 1️⃣ Join all strings with commas

```java
String joined = list.stream()
    .collect(Collectors.joining(",")); // joining = concatenates with delimiter
System.out.println(joined);
```

---

#### 2️⃣ Create a map (key = string, value = length)

```java
Map<String, Integer> map = list.stream()
    .collect(Collectors.toMap(e -> e, String::length, (a, b) -> a)); 
// (a,b)->a handles duplicate keys
System.out.println(map);
```

---

#### 3️⃣ Group strings by their first character

```java
Map<String, List<String>> grouped = list.stream()
    .filter(e -> !e.isEmpty())
    .collect(Collectors.groupingBy(e -> String.valueOf(e.charAt(0)))); 
System.out.println(grouped);
```

---

#### 4️⃣ Partition strings based on length > 5

```java
Map<Boolean, List<String>> partitioned = list.stream()
    .collect(Collectors.partitioningBy(e -> e.length() > 5));
System.out.println("Length > 5: " + partitioned.get(true));
System.out.println("Length <= 5: " + partitioned.get(false));
```

---

#### 5️⃣ Join all strings with " | "

```java
String result = list.stream()
    .collect(Collectors.joining(" | "));
System.out.println(result);
```

---

#### 6️⃣ Find the first string whose length > 4

```java
String first = list.stream()
    .filter(e -> e.length() > 4)
    .findFirst() // returns Optional
    .orElse("No match found");
System.out.println(first);
```

---

#### 7️⃣ Find all distinct string lengths and print them sorted

```java
list.stream()
    .map(String::length)
    .distinct()
    .sorted()
    .forEach(System.out::println);
```

---

#### 8️⃣ Find the average length of strings

```java
double avgLength = list.stream()
    .mapToInt(String::length) // converts to IntStream for numeric ops
    .average()
    .orElse(0.0);
System.out.println("Average length: " + avgLength);
```

---

### 🚀 3. Advanced Level — Flattening & Aggregations

---

#### 1️⃣ Flatten comma-separated strings into a single list

```java
List<String> list = Arrays.asList("a,b,c", "d,e", "f,g,h");

list.stream()
    .flatMap(s -> Arrays.stream(s.split(","))) // flatMap = flattens multiple streams into one
    .forEach(System.out::println);
```

---

#### 2️⃣ Find the frequency of each string

```java
Map<String, Long> freqMap = list.stream()
    .collect(Collectors.groupingBy(Function.identity(), Collectors.counting())); 
// groupingBy + counting = frequency map
System.out.println(freqMap);
```

---

#### 3️⃣ Find the most frequent string(s)

```java
Map<String, Long> freqMap = list.stream()
    .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));

long maxFreq = freqMap.values().stream()
    .mapToLong(Long::longValue)
    .max()
    .orElse(0);

freqMap.entrySet().stream()
    .filter(e -> e.getValue() == maxFreq)
    .forEach(e -> System.out.println("Most frequent: " + e.getKey() + " -> " + e.getValue()));
```

---

#### 4️⃣ Sort strings by their length (ascending)

```java
list.stream()
    .sorted(Comparator.comparing(String::length))
    .forEach(System.out::println);
```

---

#### 5️⃣ Sort strings by their length (descending)

```java
list.stream()
    .sorted(Comparator.comparing(String::length).reversed())
    .forEach(System.out::println);
```

---

#### 6️⃣ Convert all strings to a Set of unique lengths

```java
Set<Integer> lengths = list.stream()
    .map(String::length)
    .collect(Collectors.toSet());
System.out.println(lengths);
```

---

#### 7️⃣ Count total characters in all strings combined

```java
int totalChars = list.stream()
    .mapToInt(String::length)
    .sum(); // sum() = total of numeric stream
System.out.println("Total characters: " + totalChars);
```

---

#### 8️⃣ Filter, sort, and collect to new List

```java
List<String> filteredSorted = list.stream()
    .filter(e -> e.length() > 4)
    .sorted()
    .collect(Collectors.toList());
System.out.println(filteredSorted);
```

---

## 🧩 Concepts Recap

| Concept                            | Description                                                   |
| ---------------------------------- | ------------------------------------------------------------- |
| **Stream**                         | A sequence of elements supporting functional-style operations |
| **Intermediate ops**               | `filter`, `map`, `sorted`, `distinct`, `flatMap`              |
| **Terminal ops**                   | `forEach`, `collect`, `reduce`, `count`, `findFirst`          |
| **map()**                          | Transforms each element                                       |
| **flatMap()**                      | Flattens nested structures                                    |
| **filter()**                       | Keeps elements that match a condition                         |
| **collect()**                      | Gathers results (List, Map, Set)                              |
| **groupingBy()**                   | Groups elements by key                                        |
| **partitioningBy()**               | Splits stream into two groups (boolean condition)             |
| **reduce()**                       | Combines elements into one result                             |
| **mapToInt() / average() / sum()** | Numeric stream operations                                     |
