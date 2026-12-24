# Lab 9 notes
 
## Task 1: arrays
1. What does unset() leave behind in the keys of an indexed array? ...
2. Why did array_filter print keys 2, 3, 4? How do I get a fresh list? ...
3. What is the PHP equivalent of JavaScript's map, filter and reduce? ...
4. What does usort need as its second argument, and what does <=> return? ...
5. Why is an array of records the same shape as JSON? ...

## Task 2: storage
1. LOCK_EX applies an exclusive write lock so concurrent requests cannot interleave or corrupt writes.
2. loadEvents() returns an empty array on missing, empty, or invalid JSON so errors are handled safely instead of crashing or leaking internals.
3. data/.htaccess denies direct browser downloads of the raw JSON file while PHP still reads it from disk.
4. Storage test output: 6, 7, yes, 7, yes, yes, 6.
5. Without locking, two simultaneous saves can overwrite each other or leave truncated/invalid JSON.
## Task 3: list
| Address | Events shown |
| category=Workshop | 2 |
| when=upcoming | 4 |
| when=past | 2 |
| q=lab | 3 |
| category=Talk&when=past | 0 |

1. `use ($category, $when, $q, $today)` imports those outer variables into the anonymous filter callback so it can compare each event against them.
2. ISO dates (`YYYY-MM-DD`) are zero-padded and ordered from most- to least-significant field, so string comparison matches chronological order.
3. Whitelisting `$messages` prevents reflected XSS—an attacker cannot inject HTML/JS via `?msg=`.
4. Statistics use `count()`, `array_filter()`, `array_sum()`, `array_column()`, and `array_count_values()`.
## Task 4: add
1. Post-Redirect-Get responds to a successful POST with a 302 redirect to a GET page, preventing duplicate submissions if the user refreshes (F5).
2. `filter_var($old["seats"], FILTER_VALIDATE_INT, ...)` validates seats and returns `false` for `"ten"`.
3. Date validation checks strict format/calendar validity via `DateTimeImmutable::createFromFormat("!Y-m-d", ...)` + round-trip check, and checks that it is not before `today`.
4. Changing the category to `Hacking` in DevTools showed: `"Choose a category from the list."` because `in_array(..., CATEGORIES, true)` enforces strict allow-list membership.
5. Escape on output (not on save) so stored data stays intact and accurate for JSON/CSV/editing while HTML rendering remains safe.
## Task 5: delete and export
| Address | Status | What the page shows |
| events.php | 200 | Events table, stats tiles, and filter form |
| delete.php (typed in the address bar) | 405 | 405 Method Not Allowed: use the Delete button on the events page. |
| nonexistent.php | 404 | Apache Not Found page |
| data/events.json | 403 | Forbidden (blocked by data/.htaccess) |
| export.php | 200 | CSV attachment download with UTF-8 BOM |

1. Delete must use POST so prefetchers, crawlers, or `<img>` tags cannot trigger destructive state changes.
2. `Content-Type: text/csv; charset=utf-8` sets the media type, and `Content-Disposition: attachment; filename=...` forces a file download with that name.
3. `basename()` strips directory traversal segments (like `../`) before `unlink()` so only a file inside `uploads/` can be removed.
4. `fputcsv()` quotes and escapes fields containing commas, quotes, or newlines so CSV columns stay aligned.
## Task 6: upload
| Test | Result |
| Normal PNG | Accepted; saved with a random hex filename in uploads/ and shown as thumbnail |
| File over 1 MB | Rejected with size error; nothing saved |
| fake.jpg (really text) | Rejected by finfo/getimagesize check; nothing saved |
| shell.png (really PHP) | Rejected by finfo/getimagesize check; nothing saved |

1. Browsers and filenames can be spoofed (`Content-Type` headers and extensions are untrusted); `finfo` inspects file bytes directly.
2. Random names prevent overwriting existing files and hide predictable paths/original names.
3. `uploads/.htaccess` blocks PHP/script execution inside `uploads/` and disables directory listing (`Options -Indexes`).
4. `upload_max_filesize` and `post_max_size` in `php.ini` (along with `max_file_uploads`) limit upload size.
## Task 7: attack table
| # | What I did | What happened | Code that stopped it |
| 1 | Submitted title `<img src=x onerror=alert(1)>` | Rendered literally; no alert | `e()` (`htmlspecialchars` with `ENT_QUOTES`) |
| 2 | Opened `events.php?q=<script>alert(1)</script>` | Shown as text in search input | `e()` on `value="<?= e($q) ?>"` |
| 3 | Opened `delete.php` via GET | Returned 405 with `Allow: POST`; no deletion | `$_SERVER["REQUEST_METHOD"] !== "POST"` guard |
| 4 | Posted `id=abc` to `delete.php` | Redirected with `notfound`; no deletion | `filter_var(..., FILTER_VALIDATE_INT)` + `findEvent()` |
| 5 | Uploaded >1 MB image | Rejected with size error; nothing saved | `$file["size"] > 1_000_000` check |
| 6 | Uploaded text renamed to `.png` | Rejected as non-image; nothing saved | `finfo` MIME check + `getimagesize()` |
| 7 | Requested `data/events.json` and `uploads/` | Both returned 403; no directory listing | `data/.htaccess` & `uploads/.htaccess` |
| 8 | Requested `api/events.php?id=1%20OR%201=1` | Returned 404 JSON error | `filter_var(..., FILTER_VALIDATE_INT)` |

Something I would still improve: Add CSRF tokens on POST forms, authentication/session login for admin actions, and migrate storage to MySQL.