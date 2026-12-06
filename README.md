# xmip-core-transport-canopen

CANopen (CAN in Automation's CiA 301) over a Controller Area Network (CAN) bus: one object in a node's object dictionary, an index and a subindex, is one Stream. A Receive Location reads it by a service data object (SDO) upload; a Send Location writes it by an SDO download, a Stream longer than four bytes segmented as a domain, seven bytes to a frame. A technology of [xmip-core-transport](https://github.com/xmip-io/xmip-core-transport).

A Location's address names the bus, `canopen://can0`, opened by the can-bus technology's `open_bus`: this crate rides its `Bus` and `Frame` and knows no wire of its own. A Send Location downloads to the object its `node`, `index` and `subindex` settings name: it sends to the empty target (`Configured::own_target`, `transport::destination::OWN`), read through `transport::destination::named`. A target naming another object wins, `canopen://<bus>/6/0x2000/1` or a bare `6/0x2000/1` (ADR-0064, amendment 2026-11-10); its `0x` numbers are read by `codec::hex::prefixed_number`, which refuses a sign. The origin URI names the bus, the node and the object the same way.

Besides the SDO protocol, its client and its server (`sdo`), the crate speaks the network management (NMT) commands and the first receive process data object (PDO) at its minimum; `Node` is a node on an in-process bus for tests and the loopback. The ethercat technology carries this SDO as CANopen over EtherCAT, and takes its `index` and `subindex` declarations from here.

## Acknowledgement

A receive is an SDO upload of the object, which consumes nothing at the node. Its verdict therefore has nothing to tell the node, whichever it is: a receive cycle that did not complete loses nothing, and the next upload reads the object again. The object's bytes arrive whole.

## Security

- **The wire.** The host's, both ways: the CAN bus the machine is wired to, reached through the kernel's SocketCAN. `xmip-service` links this transport on Linux alone (ADR-0015, amendment 2026-11-27).
- **What it presents.** Nothing. A Location naming a secret is refused as its node starts.
- **Not spoken yet.** Nothing: CANopen's standard defines no protection (open problem 278).

## The declaration

`src/declaration.rs` declares the settings and the scheme `canopen`, which `Configured` reads; the crate builds with its `declaration` feature alone, as the capability's guide says: [The declaration](https://github.com/xmip-io/xmip-core-transport/blob/main/doc/adding-a-transport.md#the-declaration). The default object, `STREAM_OBJECT` (0x2000, subindex 0, the first manufacturer-specific index), and the default wait, `TIMEOUT`, are declared there and read by the code; `INDEX` and `SUBINDEX` are declared once there for every technology reading such a dictionary, the ethercat technology's mailbox among them.

| setting | side | default | what it sets |
| --- | --- | --- | --- |
| `node` | both | required | the node, 1 to 127, whose dictionary is read or written |
| `index` | both | 0x2000 | where the object stands in the dictionary |
| `subindex` | both | 0 | which entry under that index |
| `timeout` | both | 1 s | how long a silent node is waited on |

## Verification

The included workflow is manual-only and calls the versioned shared workflow at
`xmip-io/.github@v1`.
