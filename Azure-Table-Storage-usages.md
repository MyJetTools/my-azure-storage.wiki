# Basic Setup
First of all we specify TableEntity for a table. To do that - there is a macros library: https://github.com/MyJetTools/table-storage-entity

```Toml
[dependencies]
table-storage-entity = { tag = "xxx", git = "https://github.com/MyJetTools/table-storage-entity.git", features=["table-storage"] }
my-json = { tag = "xxx", git = "https://github.com/MyJetTools/my-json.git" }
```

```Rust
use table_storage_entity::TableStorageEntity;

#[derive(TableStorageEntity, Debug)]
pub struct TestTableEntity {
    pub partition_key: String,
    pub row_key: String,
    pub timestamp: Option<String>,
    pub id: String,
}
```
```Rust
let table_storage: TableStorage<TestTableEntity> =
    TableStorage::new(connection_string, "TestTable".to_string());
```

# Manipulations with tables

### Crate Table
```Rust

let result = table_storage.crate_table().await;
```


### Crate Table if not exists
```Rust
let result = table_storage.crate_table_if_not_exists().await;
```


### Get list of tables
```Rust

if let Some(mut table_names_chunk) = table_storage.get_table_list().await? {
    while let Some(table_names) = table_names_chunk.get_next().await? {
        println!("Got tables: {:?}", table_names)
    }
}
```

# Manipulations with entities


### Insert Entity

```Rust
let entity = TestTableEntity {
    partition_key: "Test".to_string(),
    row_key: "Test".to_string(),
    timestamp: None,
    id: "Test".to_string(),
};

table_storage
    .insert_entity(&entity)
    .await?;
```

### Insert or Replace Entity

```Rust
let entity = TestTableEntity {
    partition_key: "Test".to_string(),
    row_key: "Test".to_string(),
    timestamp: None,
    id: "Test".to_string(),
};

table_storage
    .insert_or_replace_entity(&entity)
    .await?;
```

### Delete Entity

```Rust
let result = table_storage.delete_entity("Test", "Test2").await;
```


### Errors
https://github.com/MyJetTools/my-azure-storage/blob/main/src/table_storage/table_storage_error.rs

* FlUrl Errors - means errors are in HTTP Level;
* Other - means we did not consider some use case. This means improvements would be in order;

