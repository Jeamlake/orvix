# ORVIX Architecture

## Logical Architecture

```text
Physical Camera
      |
      v
Operating-system camera driver
      |
      v
Native capture backend
      |
      v
ORVIX Capture
C++20
      |
      v
ORVIX Bridge
Shared Memory
      |
      v
ORVIX Vision
Python / NumPy / OpenCV
      |
      +------------------+
      |                  |
      v                  v
Processed Video     ORVIX Insight
                    Metrics / SQLite
```

## Data Plane

Large frame payloads move through shared memory. Bridge uses a configurable
ring with three slots by default and a generation counter per slot. Capture publishes without waiting for Vision;
Vision copies only a stable frame, acknowledges the consumed sequence and
converts the payload with NumPy according to its format and stride.

```text
Native or synthetic FrameReader
            |
            v
ContinuousFrameCapture -> SharedMemoryPublisher
                              |
                         ORVX protocol v1
                              |
                              v
                    SharedMemoryReader (Python)
                              |
                         NumPy + OpenCV
```

## Control Plane

[The Qt controller](../../../src/orvix/ui/capture_controller.py) starts the
C++ executable through `QProcess`. It passes `devices` to enumerate and
`bridge` to start with an IPC region name, profile, slot count and source.
Qt receives diagnostic output and process state signals.

For a normal stop, Python sets the IPC stop flag. If the child does not
respond, Qt terminates that child after a timeout. Capture settings apply to
the next session. The Python vision filter can change in a running session.

## Local storage

[History](../../../src/orvix/metrics/history.py) uses `sqlite3` with foreign
keys enabled. A source has many sessions. Each session can have metric
samples and diagnostic events. See [data paths and recovery](../release-1.0.md)
for storage locations.

## Supported Platforms

The common capture contract is implemented by one native backend per operating
system:

```text
Camera interface
      |
      +-- Windows -> Media Foundation
      +-- Linux   -> V4L2
      +-- macOS   -> AVFoundation
```

CMake compiles exactly one backend. Platform headers and libraries remain out
of the common CLI, sequence, metadata, FPS and logging modules.

## Capture Backends

- Windows uses `IMFMediaSource` and `IMFSourceReader`.
- Linux uses V4L2 streaming I/O with kernel memory-mapped buffers.
- macOS uses `AVCaptureSession` and `AVCaptureVideoDataOutput` callbacks.

Each native capture flow owns its operating-system resources, keeps the
configured media type and assigns a monotonically increasing ORVIX sequence
number to every accepted sample. Native timestamps are normalized to
100-nanosecond units and provide the elapsed media time used to calculate
effective capture FPS.

## Native Observability

```text
Native backend result / stream state
                 |
                 v
Stable ORV-CAP diagnostic
                 |
          +------+------+
          |             |
          v             v
     CLI stderr    Structured log
                   logs/orvix-capture.log
```

The CLI records camera lifecycle, negotiated format, capture completion and
controlled failures. Frames remain ephemeral; the log contains diagnostics and
aggregate capture measurements rather than image payloads.
