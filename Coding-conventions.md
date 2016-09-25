([русская версия](https://github.com/Konard/LinksPlatform/wiki/%D0%A1%D0%BE%D0%B3%D0%BB%D0%B0%D1%88%D0%B5%D0%BD%D0%B8%D1%8F-%D0%BE-%D0%BA%D0%BE%D0%B4%D0%B5))

1. All names — natural, for example instead of `idx_source` use `sourceIndex`. camelCase to be short.
2. Pointer type (C language and unsafe C#) defined as `Link* source;` («asteric» should be before space).
3. After `if` put the space: `if (flag) {…}`
4. Name of fields/properties and names methods all starting with a capital letter (BySourceIndex, GetLink). This style is also known as [PascalCase](https://en.wikipedia.org/wiki/PascalCase).
6. Name of local variables all starting with a lower case letter (`link`, `i`, `tempFilename`). This style is also known as [camelCase](https://en.wikipedia.org/wiki/CamelCase).
7. Use 4 spaces instead of tabs across solution. Spaces allowed to do aligned formatting of code. Do not use tabs.