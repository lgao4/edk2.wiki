1. Define C Structure in Header file.

    Example in Test.h:
`typedef struct {`
  `BOOLEAN  Bool;  `
  `UINT8    A:4; `
  `UINT8    B:4;`
  `UINT32   Unaligned32;`
  `UINT16   C;`
  `UINT16   D;`
  `UINT8    E[10];`
  `union {`
    `UINT8   Foo[8];`
    `UINT64  Bar;   `
  `} Array[0x8];`
  `UINT8    Guid[16];`
  `UINT8    Array2[2];`
  `UINT8    FlexibleArray[];`
`} TEST;`

