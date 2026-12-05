# rust-orderedqueue-fexaop

Front: direct

Rust 1.95.0, Linux epoll, PostgreSQL 18 via an in-tree PostgreSQL v3 wire client, and Crossbeam Channel 0.5.15 for bounded work queues.

## Design

The ordered-channel design from [Fexaop's SQLite PR #550](https://github.com/arjaythedev/twelve-dollar-server-challenge/pull/550) is ported to the PostgreSQL/Conduit API. The Conduit HTTP parser, SQL, response encoding, JWT/bcrypt, PostgreSQL wire client, and epoll code are adapted from [theCatWisel's MIT-licensed entry](https://github.com/arjaythedev/multicore-server-challenge/tree/6145e7291a3625c184a58b63b86ed9d1f7304700/submissions/rust-epoll-theCatWisel).

Network reactors verify tokens and enqueue work without blocking on PostgreSQL or bcrypt. The reactor allows one in-flight request per connection to preserve HTTP response order. Separate read queues keep feed and comment queries from holding up fast reads. Read workers batch jobs already queued without waiting for more; a separate crypto pool handles bcrypt.

Writes use bounded FIFO lanes. Article mutations route by input slug, follow mutations by target username, and account mutations share one lane because usernames and emails are unique. Password-protected mutations join their lane after hashing. A worker can batch already-queued compatible writes from the same family; repeated keys, account changes, and article renames/deletes are barriers. It waits for PostgreSQL to commit, then performs any necessary readback before publishing that response. Independent writes and reads can proceed concurrently; there is no global FIFO. Responses return via eventfd. Full channels return 503 instead of blocking the reactor, and data is not cached across requests.

## Build and run

```sh
bash install.sh  # once, as root on Ubuntu 24.04
bash build.sh
DATABASE_URL=postgres://conduit:conduit@127.0.0.1:5432/conduit_dev \
JWT_SECRET=dev-secret HOST=127.0.0.1 PORT=3000 bash start.sh
```

`IO_THREADS` optionally sets the number of epoll reactors.
