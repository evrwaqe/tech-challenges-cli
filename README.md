# Tech Challenges CLI

[Português](./README.pt-br.md)

This repository contains a collection of programming challenges focused on logic and algorithms, commonly used in selection processes. The goal is to provide a simple, language-agnostic environment to practice and test your skills.

## How to use

1. **Clone the repository:**

   ```bash
   git clone git@github.com:evrwaqe/tech-challenges-cli.git
   cd tech-challenges-cli
   ```

2. **Run the setup script:**
   This script will set up the environment for the desired language (currently only JavaScript is available).

   ```bash
   bash setup.sh
   ```

3. **Run a challenge:**
   Use the language-specific execution script, passing the difficulty level and challenge number.

   ```bash
   # Example for running JavaScript Entry #1 challenge
   bash run-js.sh entry 1
   ```

---

## Available Challenges

### JavaScript

#### Entry Level

1. **Sum of Two Numbers:** Create a function that receives two numbers as arguments and returns their sum.
2. **Palindrome Checker:** Create a function that checks if a string is a palindrome (it reads the same backwards, disregarding spaces and upper/lower case).

#### Mid Level

1. **FizzBuzz:** Write a function that prints the numbers 1 to 100. For multiples of three, print "Fizz" instead of the number. For multiples of five, print "Buzz". For numbers that are multiples of both three and five, print "FizzBuzz".
2. **Find the Anagram:** Create a function that receives two strings and checks if they are anagrams of each other (have the same letters in the same quantity).

#### Senior Level

1. **Debounce:** Implement a `debounce` function. It must receive a function and a timeout (in milliseconds). The `debounce` function must return a new function that, when called, delays the execution of the original function until the timeout has passed without being called again.
2. **LRU Cache (Least Recently Used Cache):** Create a class or object that implements an LRU cache. It must have a maximum capacity and the following methods: `get(key)` to get the value of a key (or -1 if none exists) and `put(key, value)` to insert or update a value. When the cache reaches its capacity, `put` must remove the least recently used item before inserting the new one.
