A reusable and customizable data stack implementation for Siemens PLCs, developed in SCL (Structured Control Language) using a custom UDT and Function Block (FB).

The FB manages a structured array of data entries, supporting push operations, indexed item removal, automatic data shifting, capacity management and stack status monitoring. When the stack reaches its maximum capacity, the oldest entry is automatically discarded to make room for the newest one.

**Customization and configuration:**
- Modify the `UDT_Stack` to define the data structure required by your application, adding, removing or changing fields and data types as needed.
- Adapt the `Items` array dimensions to match the desired maximum capacity. (Variable Array 1..X Instance on de FB & Variable Array 1..X on the Global DB)
- Configure the `MaxStack` input to define the effective stack capacity. (Input of the FB)

The implementation is designed to be reusable across different industrial automation applications, providing a flexible way to store and manage custom structured data within a Siemens PLC.
