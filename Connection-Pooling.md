= Connection Pooling =

'''pengdows.crud''' never implements its own connection pooling.  
Pooling is entirely handled by the ADO.NET provider for your database.

== What This Means ==

* '''All fully supported databases''' — except SQLite — ship with provider-level pooling enabled '''by default'''.
* You don’t need to “turn on” pooling or configure anything in '''pengdows.crud'''.
* The only way you lose pooling is if you disable it in the connection string (<code>Pooling=false</code>) or use an unsupported provider.

== Provider Defaults ==

{| class="wikitable"
! Database !! Provider Pools? !! Default State !! Notes
|-
| SQL Server / LocalDB / Express || Yes || Enabled || Pool settings adjustable via connection string.
|-
| PostgreSQL || Yes || Enabled || <code>MinPoolSize</code>/<code>MaxPoolSize</code> supported.
|-
| CockroachDB || Yes || Enabled || Uses Npgsql pooling behavior.
|-
| Oracle || Yes || Enabled || Provider manages session state.
|-
| MySQL || Yes || Enabled || Supports both static and dynamic pools.
|-
| MariaDB || Yes || Enabled || Same behavior as MySQL Connector/NET.
|-
| Firebird || Yes || Enabled || Managed internally by provider.
|-
| SQLite || No || N/A || Typically in-process, file-handle based; no true pooling.
|}

== SQLite Exception ==

SQLite providers generally do '''not''' pool connections:
* '''File-based DBs:''' connections are cheap to open and close; pooling offers little benefit.
* '''In-memory DBs:''' '''pengdows.crud''' requires <code>SingleConnection</code> mode to keep data alive.

'''pengdows.crud''' will '''not''' try to fake pooling for SQLite — it just opens/closes as needed.

== Modes and Pooling ==

* '''Standard''' and '''KeepAlive''': All work connections come from the provider pool (except SQLite).
* '''SingleConnection''' / '''SingleWriter''': The pinned connection is acquired from the pool once, then held until context disposal.
* KeepAlive’s sentinel also comes from the pool and is never used for work.

== Developer Actions ==

* '''Do nothing:''' pooling is already enabled for supported DBs.
* '''Avoid disabling pooling:''' setting <code>Pooling=false</code> can seriously degrade performance.
* '''Size the pool''' only if you have specific load requirements (e.g., adjust <code>MaxPoolSize</code> in connection string).
* Remember: KeepAlive consumes '''one''' pool slot permanently for the sentinel connection.

== Related Pages ==
* [[Connection Management and DbMode]]
* [[Supported Databases]]
* [[TransactionContext]]
