## 2024-05-23 - SQL Injection in DatabaseQueue
**Vulnerability:** Found a SQL injection vulnerability in `DatabaseQueue.java` where the `world` name was being concatenated directly into a SQL query string. While Minecraft world names are generally safe, this pattern is dangerous and could be exploited if world names can be manipulated or if the code is reused in a context where world names are untrusted.
**Learning:** Even internal data like world names should be treated as untrusted in SQL queries. Always use `PreparedStatement` parameters to prevent injection.
**Prevention:** Use `PreparedStatement`'s `setString`, `setInt`, etc., instead of string concatenation for all SQL queries.

## 2024-05-23 - PAPI Injection and Regex DoS in Placeholders
**Vulnerability:** Found a PAPI injection vulnerability where user input (e.g. world name) was substituted into a message string *before* PlaceholderAPI parsing occurred. This allowed users to execute PAPI placeholders by naming items/worlds with placeholders (e.g. `%server_ram_max%`). Also identified `replaceAll` usage which interprets replacement strings as regex, leading to potential crashes or unexpected behavior if user input contains `$` or `\`.
**Learning:** Order of operations matters in string formatting. Always resolve external/trusted placeholders (like PAPI) *before* injecting untrusted user input. Also, avoid `replaceAll` when replacing with dynamic content; use `replace` for literal string replacement.
**Prevention:** Process PAPI placeholders on the template string first. Use `String.replace()` for literal replacements.
