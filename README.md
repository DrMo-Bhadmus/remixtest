# Solidity experiments in Remix

These four contracts follow a progression from saving one number to managing several independent storage contracts.

## Reading order

1. [1_Storage.sol](./contracts/1_Storage.sol) — The `tesla` contract stores an unsigned integer. Trace `storenooftesla(4)` and `readnooftesla()` to see where the value lives.
2. [OphirStorage.sol](./contracts/OphirStorage.sol) — Compare a history of department entries with a mapping from names to the latest count.
3. [addworkers.sol](./contracts/addworkers.sol) — Follow how an override changes the result of `Store(4)` from 4 to 14.
4. [OphirStoragemanager.sol](./contracts/OphirStoragemanager.sol) — Follow a call from the manager to an instance chosen by index.

## Compile

Copy the [contracts folder](./contracts) into a [Remix](https://remix.ethereum.org/) workspace. Keep the filenames and relative imports intact, select compiler **0.8.7**, and start with `1_Storage.sol`. The examples are intended for local study.

For a worked example of the department model, see [Ophir department registry](https://github.com/DrMo-Bhadmus/Ophir-Department-Contract).

---

[First commit · 2022-11-29](https://github.com/DrMo-Bhadmus/remixtest/commit/26c18abfb34e9dbeb8beb09950cb7d2bf93abecf) · [Commit history](https://github.com/DrMo-Bhadmus/remixtest/commits/main/)
