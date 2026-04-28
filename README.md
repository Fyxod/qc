# Quantum Circuits (OPENQASM)

---

## Phi−

<button onclick="copyCode('phi_minus')">Copy</button>

```qasm
OPENQASM 2.0;
include "qelib1.inc";

qreg q[3];
creg c[3];

h q[0];
cx q[0], q[1];
z q[0];
```

---

## Phi+

<button onclick="copyCode('phi_plus')">Copy</button>

```qasm
OPENQASM 2.0;
include "qelib1.inc";

qreg q[3];
creg c[3];

h q[0];
cx q[0], q[1];
```

---

## Psi+

<button onclick="copyCode('psi_plus')">Copy</button>

```qasm
OPENQASM 2.0;
include "qelib1.inc";

qreg q[3];
creg c[3];

h q[0];
cx q[0], q[1];
x q[1];
```

---

## Psi−

<button onclick="copyCode('psi_minus')">Copy</button>

```qasm
OPENQASM 2.0;
include "qelib1.inc";

qreg q[3];
creg c[3];

h q[0];
cx q[0], q[1];
x q[1];
z q[0];
```

---

## GHZ

<button onclick="copyCode('ghz')">Copy</button>

```qasm
OPENQASM 2.0;
include "qelib1.inc";

qreg q[3];
creg c[3];

h q[0];
cx q[0], q[1];
cx q[1], q[2];
measure q -> c;
```

---

## Half Adder

<button onclick="copyCode('half_adder')">Copy</button>

```qasm
OPENQASM 2.0;
include "qelib1.inc";

qreg q[3];
creg c[2];

ccx q[0], q[1], q[2];
cx q[0], q[1];

measure q[1] -> c[0];
measure q[2] -> c[1];
```

---

## Full Adder

<button onclick="copyCode('full_adder')">Copy</button>

```qasm
OPENQASM 2.0;
include "qelib1.inc";

qreg q[4];   // q[0]=A, q[1]=B, q[2]=Cin, q[3]=Carry out
creg c[2];   // c[0]=Sum, c[1]=Carry

// Full Adder
ccx q[0], q[1], q[3];   // Carry from A,B
cx  q[0], q[1];         // Partial sum A XOR B
ccx q[1], q[2], q[3];   // Carry from (A XOR B), Cin
cx  q[1], q[2];         // Final Sum = A XOR B XOR Cin
cx  q[0], q[1];         // Restore q[1]

measure q[2] -> c[0];   // Sum
measure q[3] -> c[1];   // Carry out
```

---

<script>
function copyCode(id) {
  const blocks = {
    phi_minus: `OPENQASM 2.0;
include "qelib1.inc";

qreg q[3];
creg c[3];

h q[0];
cx q[0], q[1];
z q[0];`,

    phi_plus: `OPENQASM 2.0;
include "qelib1.inc";

qreg q[3];
creg c[3];

h q[0];
cx q[0], q[1];`,

    psi_plus: `OPENQASM 2.0;
include "qelib1.inc";

qreg q[3];
creg c[3];

h q[0];
cx q[0], q[1];
x q[1];`,

    psi_minus: `OPENQASM 2.0;
include "qelib1.inc";

qreg q[3];
creg c[3];

h q[0];
cx q[0], q[1];
x q[1];
z q[0];`,

    ghz: `OPENQASM 2.0;
include "qelib1.inc";

qreg q[3];
creg c[3];

h q[0];
cx q[0], q[1];
cx q[1], q[2];
measure q -> c;`,

    half_adder: `OPENQASM 2.0;
include "qelib1.inc";

qreg q[3];
creg c[2];

ccx q[0], q[1], q[2];
cx q[0], q[1];

measure q[1] -> c[0];
measure q[2] -> c[1];`,

    full_adder: `OPENQASM 2.0;
include "qelib1.inc";

qreg q[4];
creg c[2];

ccx q[0], q[1], q[3];
cx  q[0], q[1];
ccx q[1], q[2], q[3];
cx  q[1], q[2];
cx  q[0], q[1];

measure q[2] -> c[0];
measure q[3] -> c[1];`
  };

  navigator.clipboard.writeText(blocks[id]);
  alert("Copied!");
}
</script>
