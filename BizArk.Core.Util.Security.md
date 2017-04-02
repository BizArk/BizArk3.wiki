[Back to BizArk.Core API Reference](BizArk.Core-API-Reference)

Provides some convenient methods for handling security using industry best practices.

## Static Methods
* `public static byte[] GenerateSalt(int length = 20)` - Generates a cryptographically secure random salt. Uses RNGCryptoServiceProvider for security.
* `public static string GenerateToken(int length = 20, string chars = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ1234567890")` - Generates a cryptographically secure random string of characters. Uses RNGCryptoServiceProvider for security.
* `public static byte[] SHA256(string str, string salt = null)` - Generates a hash based on SHA256.
* `public static byte[] SHA256(string str, byte[] salt = null)` - Generates a hash based on SHA256.
* `public static byte[] SHA256(byte[] value, byte[] salt = null)` - Generates a hash based on SHA256.
* `public static byte[] SHA512(string str, string salt = null)` - Generates a hash based on SHA512.
* `public static byte[] SHA512(string str, byte[] salt = null)` - Generates a hash based on SHA512.
* `public static byte[] SHA512(byte[] value, byte[] salt = null)` - Generates a hash based on SHA512.

## Examples
Common use of hashes is for passwords. It is recommended that you use a salt when generating the hash.

```c#
var pwd = "password";
var salt = Security.GenerateSalt(64);
var hash = Security.SHA512(pwd, salt);

// Prints "My hashed password length: 64" (64*8 is 512 bits for SHA512).
Console.WriteLine($"My hashed password length: {hash.Length:N0}");

// Prints "My hashed password: 8D542D3B0A1EE36FD58DC120E2BF547627FFB36E92F92C73356BB07F41E4AF83DE84CE4A4B7C00CA8E2171CDF58C5788BCE46D611FCF663A300C8D4D780A9513"
Console.WriteLine($"My hashed password: {hash.ToHex()}");

// TODO: Store the salt and hash for the users password.
```
