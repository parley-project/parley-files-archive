# Changelog

## parley-files-archive 2.0.0 (unreleased)

### Changed (2026-12-14: Compression moved to parley-io)

- **`Compression` is now `us.bringardner.parley.io.compress.Compression` in parley-io** (decision D101 of the parley-irc
  design), so the servers can use it too. It still has `GZIP` as it was, and gains `DEFLATE`, a zlib stream for a connection.
  The tar classes use it from there; this module depends on parley-io directly. Code that imported
  `us.bringardner.parley.files.archive.compress.Compression` changes the import (parley-fsh's Gzip and Tar do).

### Added (2026-11-14: tar)

- **Tar** (`us.bringardner.parley.files.archive.tar`): `TarReader` (random access, plain and gzipped),
  `TarStreamReader` and `TarWriter` (POSIX pax, sizes required). Reads v7, ustar, GNU and pax. Found as an
  `ArchiveFormat`, so `ArchiveFileSource` and the `archive` type open .tar, .tar.gz and .tgz.
- **`Compression`** (gzip), shared by the formats and fsh's archive commands (now in parley-io, see the entry above).
- **`ZipReader.openRawStream`, `ZipWriter.copyEntry`, `ZipWriter.getWrittenEntries`**: copy entries as
  their compressed bytes.
- `ReopeningSeekableSource` and `SeekableSourceInputStream` are public, in the format package.

### Added (2026-11-14: new module)

- **Zip, from scratch** (`us.bringardner.parley.files.archive.zip`): `ZipReader` (random access from the
  central directory, ZIP64, bytes in front of the archive, UTF-8 and code page 437 names, extended and
  NTFS times, CRC-32 checked), `ZipStreamReader` (front to back from a plain stream) and `ZipWriter`
  (streaming, ZIP64 only where needed as the JDK does, stored entries only with their size and CRC-32
  given). Stored and deflated entries; compression and CRC-32 from java.util.zip.
- **Format layer** (`us.bringardner.parley.files.archive.format`): `ArchiveFormat` (found with
  ServiceLoader), `ArchiveReader`, `ArchiveStreamReader`, `ArchiveWriter`, `ArchiveEntry`,
  `SeekableSource`.
- **`ArchiveFileSource`**: an archive file shown as a folder in place, over any FileSource; read only.
- **`archive` FileSource type** (`ArchiveFileSourceFactory`): one archive as a file system of its own;
  settings `archive` and `format`; read only.
