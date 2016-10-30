# Developer's Note

## Research

### InputStream and OutputStream

How they are implemented?

- [InputStream.read(_ buffer: UnsafeMutablePointer<UInt8>, maxLength len: Int)-> Int](https://developer.apple.com/reference/foundation/inputstream/1411544-read)
  - see `dataRead()` in [CFConcreteStreams.c](https://opensource.apple.com/source/CF/CF-476.17/CFConcreteStreams.c)
- [OutputStream.write(_ buffer: UnsafePointer<UInt8>, maxLength len: Int) -> Int](https://developer.apple.com/reference/foundation/outputstream/1410720-write)
  - see `dataWrite()` in [CFConcreteStreams.c](https://opensource.apple.com/source/CF/CF-476.17/CFConcreteStreams.c)

I see. These use 'memmove()'.
