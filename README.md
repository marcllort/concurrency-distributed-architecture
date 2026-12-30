# Concurrency in sorting and search

This exercise compares sequential algorithms with threaded implementations. It also examines how the direction of a search affects the number of elements visited.

Read the [exercise brief](Exercici2.pdf) alongside the [implementations](src/). When comparing runs, keep the input size and ordering fixed. Measure thread startup separately and check that each version produces the same result before comparing elapsed times.

## Compile and run

Use a JDK. [Main.java](src/Main.java) requires an exercise number.

```sh
mkdir -p out
javac -d out src/*.java
java -cp out Main 2
```

Choose `1` for the two-direction search, `2` for parallel search, and `3` for the shared-memory example. Choices `4` and `5` run the threaded and sequential merge sorts. The compilation and the parallel search example were verified with JDK 17. Timings are illustrative, since the exercises generate their own inputs.
