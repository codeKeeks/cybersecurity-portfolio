# Algorithm for File Updates in Python

> **Note:** Completed as a cybersecurity coursework portfolio activity focused on automating access-control allow-list updates in Python.

## Project Description
Creating an algorithm for file updates within Python is a multi-step process utilizing multiple keywords, functions, and methods:
* **Keywords & Loops:** `with`, `for`, `if`
* **Functions:** `open()`, `print()`
* **Methods:** `.read()`, `.split()`, `.remove()`, `.write()`

These tools work together to open an allow-list file, convert the data into a digestible list format, remove unauthorized IP addresses, and overwrite the file with the updated content.

---

## Step-by-Step Walkthrough

### 1. Open the File That Contains the Allow List
* Assigned `"allow_list.txt"` to the variable `import_file`.
* Used a `with` statement to manage the file safely, passing `import_file` as the first parameter and `"r"` (read mode) as the second parameter inside the `open()` function.

<img width="685" height="261" alt="image" src="https://github.com/user-attachments/assets/8e22b2bf-f80e-4bc0-81be-8cbac810555b" />




### 2. Read the File Contents
* Appended `.read()` to `file` to output the file contents as a string and stored it in the variable `ip_addresses`.
* Used `print()` on `ip_addresses` to verify the file contents were read properly.

<img width="555" height="464" alt="image" src="https://github.com/user-attachments/assets/dca5c1df-2acd-4eeb-94ef-906aacd30510" />




### 3. Convert the String Into a List
* Reassigned `ip_addresses` into a list format by appending `.split()` to `ip_addresses`, outputting all IP addresses as individual list elements.

<img width="701" height="445" alt="image" src="https://github.com/user-attachments/assets/37ae3260-d41c-4e6a-9ecc-dc91dae2ea51" />


### 4. Iterate Through the Allow List
* Used a `for` loop (`for element in ip_addresses:`) to iterate through each IP address in `ip_addresses` and check it against `remove_list`.

<img width="696" height="736" alt="image" src="https://github.com/user-attachments/assets/ff03b512-42d1-46c8-9eb7-b27d46f3acd3" />


### 5. Remove IP Addresses That Are on the Remove List
* Applied an `if` conditional to check whether each `element` is in `remove_list`.
* Used `ip_addresses.remove(element)` to remove any unauthorized IP addresses from the list (applicable because there are no duplicate entries in `ip_addresses`).

<img width="696" height="650" alt="image" src="https://github.com/user-attachments/assets/b6d5d07a-36d5-4cdd-9fb6-f33c464ddda0" />


### 6. Update the File With the Revised List of IP Addresses
* Used a second `with` statement and `open()` function on `import_file`, changing the second parameter from `"r"` to `"w"` (write mode) to overwrite the outdated file.
* Appended `.write()` to `file` to write the revised `ip_addresses` data back into `"allow_list.txt"`.

<img width="705" height="721" alt="image" src="https://github.com/user-attachments/assets/88b7ee42-bb15-4681-937d-1230cd41b443" />


---

## Summary
To update an access allow list in Python, the file must be opened, read, parsed into a list, modified, and rewritten:
1. Opened `import_file` using `open()` in `"r"` mode and read its string contents with `.read()`.
2. Parsed the string into a list with `.split()` and used a `for` loop with `.remove()` to strip out unauthorized IP addresses listed in `remove_list`.
3. Reopened `import_file` in `"w"` mode and used `.write()` to save the updated `ip_addresses` list so unauthorized IP addresses no longer have access.
