```rust
loop {
  // statement
  if <condition {
    break; // breaks the loop
  }
}

# condition is evaluated at run time - slow 
# I assume this acts exactly the same as a `loop`
while <condition> {
  // statement
}

# for loops iterate over collections
for <item> in <collection> {
  // statement
}

# eg
for n in 1 .. 5 {
  println!("{}", n);  // 1, 2, 3, 4
}
```
