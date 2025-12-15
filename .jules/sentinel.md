## 2024-05-23 - SQL Injection in DatabaseQueue
**Vulnerability:** Found a SQL injection vulnerability in `DatabaseQueue.java` where the `world` name was being concatenated directly into a SQL query string. While Minecraft world names are generally safe, this pattern is dangerous and could be exploited if world names can be manipulated or if the code is reused in a context where world names are untrusted.
**Learning:** Even internal data like world names should be treated as untrusted in SQL queries. Always use `PreparedStatement` parameters to prevent injection.
**Prevention:** Use `PreparedStatement`'s `setString`, `setInt`, etc., instead of string concatenation for all SQL queries.
