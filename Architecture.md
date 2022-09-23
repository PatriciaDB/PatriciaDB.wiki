The following diagram is a simple architecture diagram of PatriciaDB.

<img width="497" alt="PatriciaDB overview" src="https://user-images.githubusercontent.com/2762976/192052281-4256fb01-8c0b-42ff-a711-440193fe8a31.png">


Above the PatriciaFileSystem we have built the Index and components we have used to create PatriciaDB. But before getting into the index, we need to start from the file system used by the upper layer.

<img width="661" alt="PatrciaFileSystem Architecture" src="https://user-images.githubusercontent.com/2762976/192052441-2565a88d-f301-41d9-a1e5-37b0786b5988.png">

The PatriciaFileSystem  provides a very simple interface to the client.

```java
public interface PatriciaFileSystem {

    FSSnapshot getSnapshot();

    FSTransaction startTransaction();
}

public interface FSTransaction {
   // Read the blockId
    ByteBuffer read(long blockId);

    // Returns a unique ID for this block of bytes
    long write(ByteBuffer data);

    // replace the content of a blockId
    void overwrite(long blockId, ByteBuffer data);

   // Delete a block data
    void delete(long blockId);

    // Commit this transaction (atomically)
    void commit();
}
```