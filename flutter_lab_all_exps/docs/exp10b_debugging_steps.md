# Experiment 10 (b) — Use Flutter Debugging Tools

Walkthrough of introducing a bug, identifying it with Flutter
debugging tools, and fixing it.

```dart
// 1. Introduce a bug
void incrementCounter() {
  setState(() {
    counter = counter; // Intentional bug - does not change counter
  });
}

// 2. Run tests - they fail
//    $ flutter test
//    Expected: exactly one matching candidate
//    Actual:   Found 0 widgets with text "1"

// 3. Debug steps in VS Code:
//    a. Add a breakpoint next to `counter = counter;`
//    b. Press F5 to start debugging (Run and Debug)
//    c. Tap Increment in the running app
//    d. Inspect the `counter` variable in the Variables panel
//       - It stays the same after the line executes -> bug confirmed
//    e. Use the Debug Console to print runtime info
//    f. Open Flutter DevTools -> Inspector to view the widget tree
//       and Debugger to inspect application state

// 4. Fix the bug
void incrementCounter() {
  setState(() {
    counter++;  // Correct fix
  });
}
```

## Expected output

```
C:\Users\tsesh\Desktop\flutter\widgets_concept> flutter test
00:02 +1 -1: Counter increments when button is pressed [E]
Expected: exactly one matching candidate
Actual:   _TextWidgetFinder:<Found 0 widgets with text "1": []>

// after fix:
C:\Users\tsesh\Desktop\flutter\widgets_concept> flutter test
00:04 +3: All tests passed!
```
