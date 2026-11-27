[Official Website Docs...](https://learn.microsoft.com/en-us/azure/quantum/qsharp-overview)

# Structure of a Q# program

```qs
namespace Superposition {
    @EntryPoint()
    operation MeasureOneQubit() : Result {
        // Allocate a qubit. By default, it's in the 0 state.
        use q = Qubit();
        // Apply the Hadamard operation, H, to the state.
        // It now has a 50% chance of being measured as 0 or 1.
        H(q);
        // Measure the qubit in the Z-basis.
        let result = M(q);
        // Reset the qubit before releasing it.
        Reset(q);
        // Return the result of the measurement.
        return result;
    }
}
```

#### Namespaces - [Read More](https://learn.microsoft.com/en-us/azure/quantum/qsharp-overview#user-namespaces)

```qs
namespace Superposition {
    // Your code goes here.
}
```

#### Entry points - [Read More](https://learn.microsoft.com/en-us/azure/quantum/qsharp-overview#entry-points)

```qs
@EntryPoint()
operation MeasureOneQubit() : Result {
    ...
}
```

#### Types - [Read More](https://learn.microsoft.com/en-us/azure/quantum/qsharp-overview#types)

```qs
// The operation definition returns a Result type.
operation MeasureOneQubit() : Result {
    ...
    // Measure the qubit in the Z-basis, returning a Result type.
    let result = M(q);
    ...
}
```

#### Allocating qubits - [Read More](https://learn.microsoft.com/en-us/azure/quantum/qsharp-overview#allocating-qubits)

```qs
// Allocate a qubit.
use q = Qubit();
```

```qs
use qubits = Qubit[2]; // Allocate two qubits.
H(qubits[0]); // Apply H to the first qubit.
X(qubits[1]); // Apply X to the second qubit.
```

#### Quantum operations - [Read More](https://learn.microsoft.com/en-us/azure/quantum/qsharp-overview#quantum-operations)

```qs
operation MeasureOneQubit() : Result {
    ...
}
```

```qs
operation SayHelloQ() : Unit {
    Message("Hello quantum world!");
}
```

#### Measuring qubits - [Read More](https://learn.microsoft.com/en-us/azure/quantum/qsharp-overview#measuring-qubits)

```qs
// Measure the qubit in the Z-basis.
let result = M(q);
```

#### Resetting qubits - [Read More](https://learn.microsoft.com/en-us/azure/quantum/qsharp-overview#resetting-qubits)

```qs
// Reset a qubit.
Reset(q);
```

### Standard library namespaces - [Read More](https://learn.microsoft.com/en-us/azure/quantum/qsharp-overview#standard-library-namespaces)

```qs
Std.Intrinsic.Message("Hello quantum world!");
```

```qs
// imports all functions and operations from the Std.Intrinsic namespace.
import Std.Intrinsic.*;
Message("Hello quantum world!");

// imports just the `Message` function from the Std.Intrinsic namespace.
import Std.Intrinsic.Message;
Message("Hello quantum world!");
```

```qs
// Import the namespace for the MResetZ operation.
import Std.Measurement.*;

@EntryPoint()
operation MeasureOneQubit() : Result {
    // Allocate a qubit. By default, it's in the 0 state.
    use q = Qubit();
    // Apply the Hadamard operation, H, to the state.
    // It now has a 50% chance of being measured as 0 or 1.
    H(q);
    // Measure and reset the qubit, and then return the result value.
    return MResetZ(q);
}
```
