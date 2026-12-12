# Content ideas backlog (update after each batch)
Docker "Bind for 0.0.0.0 failed" (covered by docker-port-is-already-allocated; skip)
MySQL 1045 using password: NO
Web: 401 vs 403 explainer
New (batch 16): pandas "KeyError" on column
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

New (batch 42): Python "KeyError: 'column'" in pandas; Docker "exec /usr/local/bin/docker-entrypoint.sh: no such file or directory" alias; MongoDB "MongooseServerSelectionError: connect ECONNREFUSED ::1:27017" alias; k8s "error: You must be logged in" alias; git "error: pathspec ... did not match any file(s) known to git" alias; Go "cannot use x (variable of type int) as string value"
New (batch 43): Firefox "SSL_ERROR_NO_CYPHER_OVERLAP" alias; Linux "ldconfig: /usr/local/lib/x is not a symbolic link"
New (batch 44): Rust E0005 "refutable pattern in local binding"; Go "invalid receiver type"; Python "TypeError: unhashable type: 'set'/'numpy.ndarray'" alias;
New (batch 45): Docker "unknown flag: --build" still open
New (batch 46): Python "'python' is not recognized" / Windows Store alias (check python-command-not-found coverage); Spring 6.1 "-parameters flag" standalone page (alias of java-illegalargumentexception); Java "'javac' is not recognized"; Docker "bind: An attempt was made to access a socket" alias; Rust E0599 "the method exists but trait bounds were not satisfied"; Linux "chattr: Operation not permitted while setting flags"; npm "ERR! code ERR_INVALID_URL"
New (batch 47, left): SSH "no matching key exchange method found" standalone (now a section on ssh-no-matching-host-key-type-found); TS2591 alias of TS2580; Python "'numpy.float64' object is not subscriptable" alias
New (batch 48): Redis "WRONGPASS invalid username-password pair" alias; Spring "PlaceholderResolutionException" alias; k8s "MountVolume.SetUp failed ... secret not found" alias; Docker unknown flag --build (likely same cause as docker-unknown-shorthand-flag-d-in-d; skip or alias); cargo "package links to the native library but it conflicts"; Java "javax.persistence does not exist" alias
New (batch 49, left): k8s/TS/etc done in batch 50; still open: Rust E0502 covered by rust-cannot-borrow-as-mutable (skip)
New (batch 50): Postgres "duplicate key value violates unique constraint pg_type_typname_nsp_index"; Laravel "SQLSTATE[HY000] [1045] Access denied" alias; Chrome "ERR_SSL_PROTOCOL_ERROR" variants; Go "go: cannot find GOROOT directory"
New (batch 51, left): Python "can't subtract offset-naive" alias (git diverged is covered by git-your-branch-is-behind; skip)
New (batch 52): Chrome "ERR_RESPONSE_HEADERS_MULTIPLE_CONTENT_DISPOSITION"; Chrome "ERR_HTTP2_PING_FAILED"; Python "TypeError: 'module' object is not subscriptable"; Node "Error: listen EACCES" on Windows standalone (excludedportrange) maybe alias; Rust E0499 "cannot borrow as mutable more than once" alias; Go "package slices is not in GOROOT" alias of go-package-is-not-in-std; k8s "node(s) had volume node affinity conflict" done - instead k8s "kubelet: failed to run Kubelet: running with swap on is not supported"; Linux "dmesg: read kernel buffer failed: Operation not permitted"; Java "java.nio.file.NoSuchFileException"; npm "npm ERR! code ELSPROBLEMS"; Docker "failed to solve: process did not complete: exit code 137" (OOM during build)
New (batch 53): MySQL "ERROR 1265 Data truncated for column" standalone; MySQL "ERROR 1264 Out of range value"; Go "assignment mismatch: 2 variables but f returns 1 value"; Rust E0116 alias of E0117; TS2657 alias of adjacent JSX; Java "java.nio.file.NoSuchFileException" still open; Docker build "exit code 137" (OOM) still open; k8s "running with swap on is not supported" still open; npm "ELSPROBLEMS" still open; Web "500 Internal Server Error" / "401 Unauthorized" generic pages; SSH "no matching key exchange method found" standalone still open; Python "TypeError: expected str, got list" variants; Spring "circular references are prohibited" standalone
