# RJ45 Serial port pinout

| Function | DEC    | Cisco A | Cisco B | Cyclades |
|----------|--------|---------|---------|----------|
| RTS      | 5 bl/w | 1 or/w  | 8 br    | 1 or/w   |
| DTR      | 7 br/w | 2 or    | 7 br/w  | 2 or     |
| TXD      | 6 gr   | 3 gr/w  | 6 gr    | 3 gr/w   |
| GND      | 3 gr/w | 4 bl    | 5 bl/w  | 4 bl     |
| GND      | 1 or/w | 5 bl/w  | 4 bl    |          |
| RXD      | 2 or   | 6 gr    | 3 gr/w  | 6 gr     |
| DSR      | 8 br   | 7 br/w  | 2 or    | 8 br     |
| CTS      | 4 bl   | 8 br    | 1 or/w  | 5 bl/w   |

* Cisco A: -9v = gr/w
* DEC: -5v = gr

# Converter from DEC to Cisco A

| Function | DEC | COLOR | Cisco A | Function |
|----------|:---:|-------|:-------:|----------|
| CTS      | 4   | bl    | 1       | RTS      |
| DSR      | 8   | br    | 2       | DTR      |
| RXD      | 2   | or    | 3       | TDX      |
| RXGND    | 1   | or/w  | 4       | TXGND    |
| TXGND    | 3   | gr/w  | 5       | RXGND    |
| TXD      | 6   | gr    | 6       | RXD      |
| DTR      | 7   | br/w  | 7       | DSR      |
| RTS      | 5   | bl/w  | 8       | CTS      |