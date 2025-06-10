### Temporary files
You may see `.tmp` files within level directories.  These are temporary block manager files which are renamed after finalization of a flusher or compactor process.  On start up of a crash say we don't want to persist partial files so their removed based on that extension.  Partial files can cause inconsistencies in the database and unnecessary disk space.

```
┌────────────────────────────────────────────────────────────────────────────┐
│                         Temporary Files Life cycle                         │
├────────────────────────────────────────────────────────────────────────────┤
│                                                                            │
│  Background Flusher                                                        │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                     │   │
│  │ ┌─────────────┐        ┌──────────────────┐        ┌─────────────┐  │   │
│  │ │   232.wal   │        │ Create Temporary │        │ Finalized   │  │   │
│  │ │             │─────▶ │     Files        │─────▶ │  SSTables   │  │   │
│  │ │ (flushing)  │        │                  │        │             │  │   │
│  │ └─────────────┘        └──────────────────┘        └─────────────┘  │   │
│  │                                 │                                   │   │
│  │                                 ▼                                   │   │
│  │                     ┌─────────────────────┐                         │   │
│  │                     │ sst_343.klog.tmp    │                         │   │
│  │                     │ sst_343.vlog.tmp    │                         │   │
│  │                     │                     │                         │   │
│  │                     │ (temporary files)   │                         │   │
│  │                     └─────────────────────┘                         │   │
│  │                                 │                                   │   │
│  │                                 │ Atomic Rename                     │   │
│  │                                 ▼                                   │   │
│  │                     ┌─────────────────────┐                         │   │
│  │                     │ l1/sst_343.klog     │                         │   │
│  │                     │ l1/sst_343.vlog     │                         │   │
│  │                     │                     │                         │   │
│  │                     │ (final files)       │                         │   │
│  │                     └─────────────────────┘                         │   │
│  │                                                                     │   │
│  │ After successful rename: 232.wal is removed                         │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                            │
│  Why .tmp Files?                                                           │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ • Prevent partial files from being read during crashes              │   │
│  │ • Database startup removes all .tmp files automatically             │   │
│  │ • Atomic rename ensures consistency                                 │   │
│  │ • WAL preserved if flush fails, allowing recovery                   │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘
```