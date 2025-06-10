Wildcat supports two file format versions to balance backward compatibility with enhanced data integrity protection.

#### Version Detection
When opening a database, Wildcat automatically detects the file format version by reading the version field in the file header. This version is stored in `BlockManager.fileVersion` and determines how CRC calculations are performed throughout the session.

#### V1 Format (Header-Only CRC)
The original format calculates CRC32 checksums only on block headers (metadata like `BlockID`, `DataSize`, `NextBlock`). The actual data payload is not included in the checksum calculation.

#### V2 Format (Header + Data CRC)
The enhanced format calculates CRC32 checksums on both the block header AND the actual data content, providing comprehensive block integrity protection.

**Benefits**
- Detects corruption anywhere in the block
- Protects both metadata and payload data
- Enhanced reliability for production systems

#### Compatibility
- **Existing V1 databases** continue working without any changes required
- **New databases** are automatically created with V2 format for enhanced protection
- **No migration needed** - V1 files remain fully functional indefinitely
- **Mixed environments** are supported where different files use different versions

> [!NOTE]
> While V1 files will continue to work indefinitely, it's recommended to eventually migrate to V2 format for enhanced data integrity protection. V2's comprehensive CRC coverage provides better detection of storage-level corruption, which becomes increasingly important for long-term data durability.
