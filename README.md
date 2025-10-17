# A Beginner’s Guide to PHP Sessions  
*How to Remember Users Across Pages*

## Introduction

When you build a website with PHP, you often need a way to remember who the user is as they move from one page to another. For example, after a user logs in, you may want to keep them signed in until they log out. You can’t do that with plain HTML, because HTTP does not remember anything between requests. Every page load is a new start.

That’s where **sessions** come in.  
Sessions let PHP store small bits of data on the server that belong to a single user. Each visitor gets a unique session ID that links them to their stored information. This makes it easy to keep track of things like login status, shopping cart items, or user preferences.

Under the hood, PHP sends a cookie (often named `PHPSESSID`) to the user’s browser. This cookie stores only the session ID — not your data. The data itself stays on the server, which helps protect it.

---

## Tutorial

### 1. Starting a Session

To use sessions in PHP, you must start one on any page that needs to use it. This is done with the `session_start()` function. It must be called **before** any output (like HTML tags or text) is sent to the browser.

```php
<?php
// Start the session at the top of the page
session_start();

// Store some data in the session
$_SESSION['username'] = 'Craig';
$_SESSION['role'] = 'student';

// Print the data
echo "Hello, " . $_SESSION['username'];
?>
```

**Explanation:**  
- `session_start()` creates a new session or resumes an existing one.  
- `$_SESSION` is a special array that stores user data.  
- The data will be available on any page where `session_start()` is used.

---

### 2. Accessing Session Data on Another Page

Now that you’ve stored data in the session, you can access it from another page as long as the session is still active.

**Page: `dashboard.php`**
```php
<?php
session_start(); // Resume the session

if (isset($_SESSION['username'])) {
    echo "Welcome back, " . $_SESSION['username'] . "!";
    echo " Your role is: " . $_SESSION['role'];
} else {
    echo "Please log in first.";
}
?>
```

**Explanation:**  
- The `isset()` check makes sure the session variable exists.  
- This is a good practice to avoid errors and handle users who haven’t logged in yet.

---

### 3. Ending a Session (Logout)

When the user logs out, you’ll want to destroy the session so their data is cleared.

**Page: `logout.php`**
```php
<?php
session_start(); // Resume session so we can access it

// Remove all session variables
session_unset();

// Destroy the session
session_destroy();

echo "You have been logged out.";
?>
```

**Explanation:**  
- `session_unset()` clears all session variables.  
- `session_destroy()` removes the session data from the server.  
- You can then redirect the user back to the login page using:
  ```php
  header("Location: login.php");
  exit();
  ```

---

### 4. Setting a Custom Session Lifetime

By default, sessions expire when the browser closes. But you can change that using `session_set_cookie_params()` before starting the session.

```php
<?php
// Set session cookie to last 1 hour (3600 seconds)
session_set_cookie_params(3600);
session_start();
?>
```

This keeps the session active for one hour, even if the user closes the browser. Use this carefully, as it can affect security.

---

### 5. Where Sessions Are Stored

PHP stores session data in temporary files on the server (usually `/tmp` on Linux).  
You can check the session save path by running:

```php
<?php
echo session_save_path();
?>
```

If needed, you can change this location by editing `php.ini`:

```
session.save_path = "/path/to/custom/folder"
```

---

### 6. How Sessions Work with Cookies

When a session starts, PHP sends a cookie like this:

```
Set-Cookie: PHPSESSID=a8b23c94b9d3d1a6b2f4c3; path=/
```

This cookie stores only the session ID. The data (like username or role) stays safely on the server.  
If cookies are disabled, PHP can still pass the session ID through URLs, but that’s less secure. Always prefer cookies.

---

### 7. Common Mistakes and Fixes

| Problem | Cause | Fix |
|----------|--------|-----|
| “Headers already sent” error | `session_start()` is called after HTML output | Move `session_start()` to the very top of the page |
| Session data not saving | `session_start()` missing | Add `session_start()` at top of each PHP file that uses sessions |
| Session resets too soon | Browser closed or timeout reached | Adjust session lifetime using `session_set_cookie_params()` |
| Data not clearing on logout | Forgot to call `session_destroy()` | Call both `session_unset()` and `session_destroy()` |

---

### 8. Security Tips

Sessions are powerful, but you must use them safely.

- **Use HTTPS:** Encrypt traffic so session IDs can’t be stolen.  
- **Regenerate IDs on login:**
  ```php
  session_regenerate_id(true);
  ```
  This helps prevent session fixation attacks.  
- **Never store passwords in sessions.** Store only non-sensitive identifiers.  
- **Set proper cookie flags** in PHP 7.3+:
  ```php
  session_set_cookie_params([
    'lifetime' => 3600,
    'path' => '/',
    'secure' => true,      // Only send over HTTPS
    'httponly' => true,    // Not accessible via JavaScript
    'samesite' => 'Strict' // Prevents cross-site leaks
  ]);
  ```

---

### 9. Example: Login System Using Sessions

Here’s a simple example combining what we’ve learned.

**Page: `login.php`**
```php
<?php
session_start();

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $username = $_POST['username'];
    $password = $_POST['password'];

    // Example credentials (in real apps, check a database)
    if ($username === 'admin' && $password === '1234') {
        $_SESSION['username'] = $username;
        header("Location: dashboard.php");
        exit();
    } else {
        echo "Invalid login.";
    }
}
?>

<form method="post" action="">
  <label>Username:</label>
  <input type="text" name="username" required>
  <label>Password:</label>
  <input type="password" name="password" required>
  <input type="submit" value="Login">
</form>
```

**Page: `dashboard.php`**
```php
<?php
session_start();

if (!isset($_SESSION['username'])) {
    header("Location: login.php");
    exit();
}

echo "Welcome, " . $_SESSION['username'] . "!";
echo "<br><a href='logout.php'>Logout</a>";
?>
```

**Page: `logout.php`**
```php
<?php
session_start();
session_unset();
session_destroy();
header("Location: login.php");
exit();
?>
```

This simple setup lets a user log in, stay recognized on other pages, and log out cleanly.

---

## Additional Resources

1. **[PHP Manual: Sessions](https://www.php.net/manual/en/book.session.php)**  
   The official documentation for all session-related functions. Great for detailed reference.

2. **[W3Schools PHP Sessions Tutorial](https://www.w3schools.com/php/php_sessions.asp)**  
   A simple beginner’s guide with examples. Useful for quick checks.

3. **[MDN HTTP Cookies Overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies)**  
   Explains how cookies work, which helps you understand how session IDs are stored.

4. **[OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)**  
   Security-focused advice for developers using sessions.

5. **[GeeksforGeeks: PHP Sessions Explained](https://www.geeksforgeeks.org/php-sessions/)**  
   Offers alternate code examples and edge cases for better understanding.

6. **[TutorialsPoint PHP Sessions](https://www.tutorialspoint.com/php/php_sessions.htm)**  
   Covers additional features like custom session handlers.

---

## Conclusion

Sessions are one of PHP’s most useful features for managing user data across pages. They let you keep users logged in, store temporary data, and personalize websites — all without exposing sensitive information.

By calling `session_start()` at the top of your pages, using the `$_SESSION` array, and ending sessions properly, you can create dynamic and secure web experiences. Always follow best practices, especially around security, and test your session flow carefully.

With these basics, you now have everything needed to manage user sessions in PHP — no screenshots required.
