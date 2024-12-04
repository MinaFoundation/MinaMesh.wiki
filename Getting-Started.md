
# **Getting Started**

Welcome to **MinaMesh**! This guide will help you understand what MinaMesh is, how it works, and how to set it up in your environment.

---

## **What is MinaMesh?**

**MinaMesh** is an implementation of the
[Coinbase Mesh specification](https://docs.cdp.coinbase.com/mesh/docs/welcome) (formerly known as Rosetta) for the
[Mina blockchain](https://minaprotocol.com/). It acts as an intermediary layer, allowing you to query and interact with data from the Mina blockchain more efficiently.


## **Architecture**

To function properly, MinaMesh requires access to two key components of the Mina ecosystem:

1. **Archive Node Database**  
   The Archive Node stores historical blockchain data. MinaMesh uses this database to fetch and process transaction details. You’ll need a PostgreSQL instance populated with the Mina Archive database dump.

2. **Mina Node GraphQL API**  
   The Mina Node provides real-time blockchain state information via a GraphQL API. MinaMesh uses this API for live interactions and data retrieval.

### **High-Level Architecture Diagram**

```
+---------------------+       +---------------------+
|    Mina Node        |       | Archive Node DB     |
| (GraphQL API)       |       | (PostgreSQL)        |
+---------------------+       +---------------------+
            |                          |
            |                          |
            +--------------------------+
                        |
                 +-----------------+
                 |     MinaMesh    |
                 |   (Rosetta API) |
                 +-----------------+
                        |
                 +-------------------+
                 |  Your Application |
                 |   (via API)       |
                 +-------------------+
```

---

## **Installation**

You can install MinaMesh using several options.

### **Option 1: Build from source**

Ensure you have the Rust toolchain installed. If you do not, see
[installation instructions here](https://www.rust-lang.org/tools/install).

```sh
# Clone and Build MinaMesh
git clone https://github.com/MinaFoundation/MinaMesh.git
cd MinaMesh
cargo build --release

# Confirm installation
target/release/mina-mesh --help
```

### **Option 2: Install via Rust Crate**

Ensure you have the Rust toolchain installed. If you do not, see
[installation instructions here](https://www.rust-lang.org/tools/install).

```sh
# Install
cargo install mina_mesh@0.1.0-beta.X

# Confirm installation
mina-mesh --help
```

> :spiral_notepad: Note: the version specifier is necessary when installing from the `beta` release channel. Replace `X` with the
> latest version that can be found on
> [`mina_mesh`'s crates.io page](https://crates.io/crates/mina_mesh/versions).

### **Option 3: Install via Docker**

TBD

## Environment

Before starting the server, ensure the following environment variables are correctly set (or provided as arguments):

- **`MINAMESH_PROXY_URL`**: The Mina GraphQL endpoint.  
  Default: `https://mainnet.minaprotocol.network/graphql`
- **`MINAMESH_ARCHIVE_DATABASE_URL`**: Connection string for the Archive Node PostgreSQL database.

Example `.env` file setup:
```dotenv
MINAMESH_PROXY_URL=https://mainnet.minaprotocol.network/graphql
MINAMESH_ARCHIVE_DATABASE_URL=postgresql://user:password@host:port/database
```

#### **Command-Line Flags**
You can override environment variables using flags (See: `mina-mesh serve --help`). For example:
```sh
mina-mesh serve --archive-database-url postgresql://user:password@host:port/database
```

## **Server Setup and Modes**

Once MinaMesh is installed, you can start the server in different modes depending on your use case. This section explains the available options, including enabling search transaction optimizations and running in playground mode.

### **1. Starting the Server**

To start MinaMesh, use the `serve` command:

```sh
mina-mesh serve
```

By default, this command starts the server in standard mode with minimal configuration. However, you can modify its behavior using environment variables or command-line flags.

### **2. Enabling Search Transaction Optimizations**

MinaMesh supports **search transaction optimizations** for faster query performance when working with large datasets in the Archive Node database. These optimizations rely on additional database features and must be explicitly enabled.

#### **Apply Optimizations**
To apply the optimizations, use the following command:
```sh
mina-mesh search-tx-optimizations apply
```

This command creates additional tables, indexes, and triggers in the Archive Node database, improving the performance of `/search/transactions` queries.

#### **Start Server with Optimizations**
After applying optimizations, start the server with the `--use-search-tx-optimizations` flag:
```sh
mina-mesh serve --use-search-tx-optimizations
```

This tells MinaMesh to utilize the optimized schema for transaction searches.

#### **Check Optimization Status**
You can verify if optimizations are applied using:
```sh
mina-mesh search-tx-optimizations check
```

If you need to remove the optimizations, use:
```sh
mina-mesh search-tx-optimizations drop
```

### **3. Playground Mode**

MinaMesh includes a feature for serving an **OpenAPI playground** for exploring the API directly in your browser.

#### **Enabling the Playground**
To enable the OpenAPI playground, start MinaMesh with the `--playground` flag:
```sh
mina-mesh serve --playground
```

When this flag is present:
- **`GET /`** responds with an OpenAPI playground interface, allowing you to interact with the MinaMesh API endpoints directly.
- This is useful for testing and exploring the API.

> :spiral_notepad: Note: The `--playground` flag affects only the `GET /` endpoint and does not change the behavior of other API endpoints.

### **Example Commands**

#### Standard Mode
```sh
mina-mesh serve
```

#### With Search Transaction Optimizations
```sh
mina-mesh search-tx-optimizations apply
mina-mesh serve --use-search-tx-optimizations
```

#### Playground Mode
```sh
mina-mesh serve --playground
```