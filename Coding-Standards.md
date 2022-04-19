## Coding Standards: **JAVA** (for mobile app)

## **Naming Conventions**

### **Package Names:**
The package name should in lower case and short.

Example:
package com.example.ambulanceapp;

### **Classes Names:**
The class name should in lower case and short. For multiple word variables, the should be in “UppercaseUppercase”.

Example:
class hospitals
class DriverInfo
### **Interfaces Name:**
Interfaces should in lower case. For multiple word variables, they should be in “UppercaseUppercase”.

Example: 
interface UserClickListener

### **Variable Name:**
Variable name should in lower case. For multiple word variables, the should be in “lower_case_with_underscores”.

Example: 
avaibility_for

### **Method Name:**
Method name should in lower case. For multiple word variables, they should be in “lowercaseUppercase”.

Example:
void onCreate

### **Exception Names:**
Because exceptions should be classes, the class naming convention applies here. However, you should use the suffix “Error” on your exception names (if the exception actually is an error).

### **Indentation:**
Use 4 spaces per indentation level.

Example:
public boolean onCreateOptionsMenu(Menu menu) {
    MenuInflater inflater = getMenuInflater();

## Coding Standards: **HTML** (for web app)

### **Formatting:**
There should be two spaces for indentation and no trailing whitespace. HTML5 syntax must be used and all attributes must use double quotes around attributes.

Example:
<select id="service_type" required>
  <option value="hospital">Hospital</option>

### ** Doctype and layout:**
All documents must be using the HTML5 doctype and the <html> element should have a "lang" attribute. The <head> should also at a minimum include "viewport" and "charset" meta tags.

Examples:
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Example Site</title>
  </head>
  <body></body>
</html>

### **Forms:**
Form fields must always include a <label> element with a "for" attribute matching the "id" on the input. This helps accessibility by focusing the input when the label is clicked, it also helps screen readers match labels to their respective inputs. Each <input> should have an "id" that is unique to the page. It does not have to match the "name" attribute.

Example:
<label for="field-email">email</label>
<input type="email" id="field-email" name="email" value="" />

## Coding Standards: **JAVASCRIPT** (for web app)

### **Formatting:**
There should be two spaces for indentation and no trailing whitespace.

Example:
set(ref(database, "ambulances/" + userId), {
  license_plate_no: license_plate_no,

### **Variable declarations**
One var statement must be used per variable assignment.

Example:
var license_plate_no = document.getElementById("license_plate_no").value;

### **Naming**
All properties, functions and methods must use lowercase camelCase.
Example: var license_plate_no

Constants must be lowercase with Uppercase.
Example: const userId 

Event handlers and callback functions should be prefixed with “add”.
Example:   submit.addEventListener("click", (e) => {}

### **Comments**
Comments should be used to explain anything that may be unclear when you return to it in six months' time. Single line comments should be used for all inline comments that do not form part of the documentation.

Example:
 // Get a reference to the database service
  const database = getDatabase(app);
