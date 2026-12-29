# PVT Variation

> Sample page for testing the site. The real notes are coming soon.

**PVT:** Process, Voltage, Temperature

## Process corners

The first letter is the NMOS and the second is the PMOS.

| Corner | NMOS | PMOS |
|:--:|---|---|
| TT | Typical | Typical |
| FF | Fast | Fast |
| SS | Slow | Slow |
| FS | Fast | Slow |
| SF | Slow | Fast |

## Example code block

```verilog
module inverter (
  input  wire a,
  output wire y
);
  assign y = ~a;
endmodule
```
