# Content ideas backlog (update after each batch)
Docker "Bind for 0.0.0.0 failed" (covered by docker-port-is-already-allocated; skip)
MySQL 1045 using password: NO
New (batch 18): Go "fatal error: concurrent map read and map write" (covered on concurrent-map-writes page, maybe alias); TS2307 vs TS2792
New (batch 19): Vite "Pre-transform error"; Java "invalid flag: --release"; systemd "status=200/CHDIR"
New (batch 20): Spring "Web server failed to start"/"APPLICATION FAILED TO START"; k8s "Back-off restarting failed container"; Rust E0382 use of moved value (alias); git "error: cannot spawn ssh"
New (batch 22): k8s "FailedDiscoveryCheck" / APIService MissingEndpoints; Postgres "InFailedSqlTransaction" alias
New (batch 23): systemd "status=226/NAMESPACE"; nginx "duplicate listen options"
Left from batch 24: git "error: src refspec does not match" variants; Rust E0451 "field is private" in struct literal
New (batch 26, left): TS2739 "missing the following properties" (alias of TS2741); pip "No matching distribution found for torch" alias
New (batch 30): pandas "FutureWarning: The behavior of DataFrame concatenation with empty or all-NA entries"; npm "Missing script: dev"/"build" alias; TS2571 "Object is of type 'unknown'"; Spring "Parameter 0 of constructor required a bean" alias; Rust E0283 "type annotations needed: cannot satisfy"
New (batch 32): k8s "error: unable to upgrade connection: container not found"; Node "spawn EINVAL" on Windows .cmd; 
New (batch 34): Java "SocketTimeoutException: connect timed out" (alias); (Postgres socket error covered in db-postgres-connection-refused; skip); Node "Error: Cannot find module 'node:...'" on old Node
New (batch 35): JS "Error: Text content does not match" alias;
New (batch 37): Python "No module named 'google.protobuf'" alias; JS "TypeError: Cannot read properties of undefined (reading 'map')" alias; Python "TypeError: Object of type datetime is not JSON serializable" alias; npm "ERR! code ERESOLVE could not resolve" alias; k8s "Error from server (BadRequest): container is waiting to start" alias;
New (batch 38): TS18048 "is possibly undefined" alias; Go "go: go.mod file not found in current directory"; Go/SSH "ssh: handshake failed"; MySQL "ERROR 2002 (HY000)" alias; npm "ERR! code ENOENT spawn" alias
New (batch 39): Python "UnicodeEncodeError: 'ascii' codec" alias; 
New (batch 40): Helm "rendered manifests contain a resource that already exists" (alias of k8s-error-from-server-alreadyexists); Docker "unknown flag: --build"; Python "RuntimeWarning: Enable tracemalloc" alias; Go "//go:build comment without // +build comment"; Firefox "SEC_ERROR_EXPIRED_CERTIFICATE" alias

New (batch 42): Docker "exec /usr/local/bin/docker-entrypoint.sh: no such file or directory" alias; MongoDB "MongooseServerSelectionError: connect ECONNREFUSED ::1:27017" alias; k8s "error: You must be logged in" alias; git "error: pathspec ... did not match any file(s) known to git" alias; Go "cannot use x (variable of type int) as string value"
New (batch 43): Firefox "SSL_ERROR_NO_CYPHER_OVERLAP" alias; Linux "ldconfig: /usr/local/lib/x is not a symbolic link"
New (batch 44): Rust E0005 "refutable pattern in local binding"; Go "invalid receiver type"; Python "TypeError: unhashable type: 'set'/'numpy.ndarray'" alias;
New (batch 45): Docker "unknown flag: --build" still open
New (batch 46): Python "'python' is not recognized" / Windows Store alias (check python-command-not-found coverage); Spring 6.1 "-parameters flag" standalone page (alias of java-illegalargumentexception); Java "'javac' is not recognized"; Docker "bind: An attempt was made to access a socket" alias; Rust E0599 "the method exists but trait bounds were not satisfied"; Linux "chattr: Operation not permitted while setting flags"; npm "ERR! code ERR_INVALID_URL"
New (batch 47, left): TS2591 alias of TS2580; Python "'numpy.float64' object is not subscriptable" alias
New (batch 48): Redis "WRONGPASS invalid username-password pair" alias; Spring "PlaceholderResolutionException" alias; k8s "MountVolume.SetUp failed ... secret not found" alias; Docker unknown flag --build (likely same cause as docker-unknown-shorthand-flag-d-in-d; skip or alias); cargo "package links to the native library but it conflicts"; Java "javax.persistence does not exist" alias
New (batch 49, left): k8s/TS/etc done in batch 50; still open: Rust E0502 covered by rust-cannot-borrow-as-mutable (skip)
New (batch 50): Postgres "duplicate key value violates unique constraint pg_type_typname_nsp_index"; Laravel "SQLSTATE[HY000] [1045] Access denied" alias; Chrome "ERR_SSL_PROTOCOL_ERROR" variants
New (batch 51, left): Python "can't subtract offset-naive" alias (git diverged is covered by git-your-branch-is-behind; skip)
New (batch 52): Chrome "ERR_RESPONSE_HEADERS_MULTIPLE_CONTENT_DISPOSITION"; Chrome "ERR_HTTP2_PING_FAILED"; Python "TypeError: 'module' object is not subscriptable"; Node "Error: listen EACCES" on Windows standalone (excludedportrange) maybe alias; Rust E0499 alias; Go "package slices is not in GOROOT" alias of go-package-is-not-in-std; Linux "dmesg: read kernel buffer failed: Operation not permitted"; npm "npm ERR! code ELSPROBLEMS"; Docker "failed to solve: exit code 137" (OOM during build)
New (batch 53): Rust E0116 alias of E0117; TS2657 alias of adjacent JSX; Python "TypeError: expected str, got list" variants
New (batch 54, left): git "fatal: no such remote" alias; Docker "cannot kill container: permission denied" alias; Node "TypeError: Failed to parse URL from" alias
New (batch 55): JS "SyntaxError: missing ; before statement" (Firefox); k8s "error: unable to recognize ... no matches for kind" alias;
New (batch 56): Python "ImportError: cannot import name 'contextfunction' from 'jinja2'" alias; k8s "a DNS-1035 label must consist of" alias; MySQL "ERROR 1045 using password: NO" (check access-denied page); Linux apt "404 Not Found" on EOL release (old-releases.ubuntu.com); 
New (batch 57): Node mysql "ER_NOT_SUPPORTED_AUTH_MODE" alias of caching_sha2 page; (rest done in batch 58; Docker 'compose' is not a docker command is covered by docker-compose-command-not-found)
New (batch 58): Linux apt EOL "404 Not Found" (check linux-apt-repository-does-not-have-a-release-file coverage first); Apache "Invalid command 'Header'"/"ProxyPass" aliases; WSL "0x80370114" / "0x800701bc"; Gradle "Unsupported class file major version 65" (check java-unsupported-class-file-major-version); Postgres "FATAL: the database system is not yet accepting connections"; pgjdbc "column is of type jsonb but expression is of type character varying" alias; Node "Error: Cannot find module 'dotenv'"; mysqldump "Access denied; you need the PROCESS privilege"
New (batch 59, left): React Router "useHref() may be used only in the context of a <Router>" alias; Python "TypeError: 'module' object is not subscriptable"
New (batch 60): Python "ConnectionRefusedError: [Errno 111] Connection refused" standalone; Docker push "denied: requested access to the resource is denied" standalone (now only a section in docker-unauthorized); Laravel "SQLSTATE[HY000] [2002] Connection refused"; Postgres "cannot drop the currently open database"; Rust "Cannot drop a runtime in a context where blocking is not allowed"; Java "OutOfMemoryError: unable to create native thread"; TS2583 "Cannot find name 'Map'. Do you need to change your target library?" alias; Windows "LongPathsEnabled" pip errors; git "error: cannot spawn ssh"
