# **CODING STANDARDS:(REACTJS)**
## **NAMING CONVENTIONS:**
1. React UI component’s names should be Pascal Case.

Example: ``LoginScreen.js``

2. All other helper files should be camelCase. (non-component files)

Example: ``commonUtils.js``

3. All the folder names should be camelCase. Example: components

4. CSS files should be named the same as the component PascalCase. Global CSS which applies to all components should be placed in global.css and should be named in camelCase

Example: ``LoginScreen.css(for components)``, ``global.css(for global styles)``

5. Test files should be named the same as the component or non-component file.

 Example: ``LoginScreen.test.js``
 ``commonUtils.test.js``

6. Use ``.jsx`` or ``.tsx`` extension a for React components



 Components Should be folderize (all related files in one folder). Below is the folder structure with naming conventions to be used.
![](https://github.com/ayesha-30/E-commerce-site/blob/main/Image_wiki_Hridy/codinSPic.PNG)

## ARCHITECTURE & CLEAN CODE

1. No violations of DRY principle (Don't repeat yourself).

2. Should create multiple files instead of writing a big file. (Componentization of code: fix to small functionality for each file)

3.Place all CSS files in one common folder.

4. Avoid Inline CSS as and when possible (a CSS class should be created when there are more than 2 CSS attributes).

5. Use a linter to make code easier to review. Follow strict linting rules. This in turn helps to write clean, consistent code.

6. Split code into multiple smaller functions. Each with a single responsibility.

7. Create many utility files that can help to remove duplicate code from multiple files.

8. Separate all service calls into a separate file. If it’s a big project try to split the services into multiple files. (name convention ``module_name.service.js``).

9. Name files logically according to the job that they perform.

10. Clean code is self-commenting(using the right variable names and function names). comments should only to explain complex functions.

11. Always write test cases for code. Keep tests files in sync with the files they are testing.

12. Destructuring  props is a good way to help make  coder cleaner and more maintainable.
For example (``async function authenticate({ user_id, token }) {}``)


13. Putting imports in an order
* React import
* Library imports (Alphabetical order)
* Absolute imports from the project (Alphabetical order)
* Relative imports (Alphabetical order)
* Import * as
* Import **‘./<some file>.<some extension>**
Each kind should be separated by an empty line. This makes imports clean and easy to understand for all the components, 3rd-party libraries, and etc.

14. Use index.js for each folder to export (Avoid repeating names on the imports)
![](https://github.com/ayesha-30/E-commerce-site/blob/main/Image_wiki_Hridy/Cs1.webp)
![](https://github.com/ayesha-30/E-commerce-site/blob/main/Image_wiki_Hridy/CS2.webp)