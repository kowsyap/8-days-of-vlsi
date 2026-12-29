# CMOS Inverter

> Sample page for testing the site. The real notes are coming soon.

## Truth table

| A | Y |
|:--:|:--:|
| 0 | 1 |
| 1 | 0 |

## In Verilog

```verilog
module inverter (
  input  wire a,
  output wire y
);
  assign y = ~a;
endmodule
```

## Dynamic power

```
P = α × C × VDD² × f
```
