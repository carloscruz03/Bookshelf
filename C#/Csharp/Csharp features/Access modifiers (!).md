The 6 Accessibility Levels

C# provides **six distinct accessibility levels** using four primary keywords (`public`, `private`, `protected`, `internal`): 

| Modifier                 | Accessibility Scope                                                                            | Common Use Case                                                  |
| ------------------------ | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| **`public`**             | **Everywhere.** Accessible from any code in the same project or other projects referencing it. | API methods, main classes, and public properties.                |
| **`private`**            | **Same class only.** Completely hidden from all other classes.                                 | Backing fields and internal helper functions.                    |
| **`protected`**          | **Containing class and derived classes.** Accessible via inheritance.                          | Base class logic meant to be extended by child classes.          |
| **`internal`**           | **Same assembly (project) only.** Hidden from external libraries or assemblies.                | Internal components used across a single application.            |
| **`protected internal`** | **Same assembly OR derived classes** (even in a different assembly).                           | Advanced library development where subclasses cross projects.    |
| **`private protected`**  | **Derived classes ONLY IF they are in the same assembly**.                                     | Restricting specialized child class access to the local project. |

