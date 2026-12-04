# Changelog

## 1.1-lakuna.1 (2026-12-04)
Paper 1.21.1 / Java 21 port of AuthMe/UnregisterMe 1.1 (GPL-3.0).
Lets players delete (/unregister) or change the password of (/changepassword) their
AuthMe account by talking JDBC directly to the AuthMe database; no AuthMe API dependency.
- spigot-api 1.16.5 -> paper-api 1.21.1, Java 8 -> 21, api-version 1.13 -> '1.21', compiler plugin 3.8.1 -> 3.13.0, shade 3.2.4 -> 3.5.3, Spigot repo replaced with the PaperMC repo.
- Removed the slf4j-simple runtime dependency (and its shade relocation): its 1.7-era binding is ignored by the modern server SLF4J, which printed "No SLF4J providers were found" plus a Nag-author warning at every enable. HikariCP now binds to the server-provided slf4j-api at runtime.
- onDisable: guard dataSource.close() with a null check (an enable failure, e.g. an unreachable database, previously produced a second NPE while disabling).
- Verified on survival2 (Paper 1.21.1) against a local MariaDB with an AuthMe-shaped table: clean enable (Hikari pool up), /protectuser adds to the blacklist and a protected user is refused with the protected message, /changepassword writes an AuthMe-compatible $SHA$ salted SHA-256 hash (format and digest re-verified offline) and kicks, /unregister deletes the row and kicks. Note: all four command permissions default to false in plugin.yml (as upstream); the E2E temporarily overrode the defaults via the server permissions.yml and removed the override afterwards.
