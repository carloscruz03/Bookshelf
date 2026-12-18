<h3>Golang command table</h3>
<table>
<tr><th>Command</th><th>Purpose</th></tr>
<tr><td>go mod init [module-path]</td><td>Create a new module and go.mod</td></tr>
<tr><td>go get [package]@[version]</td><td>Add or upgrade a dependency</td></tr>
<tr><td>go get [package]@none</td><td>Remove a dependency from the module graph</td></tr>
<tr><td>go get [package]@[version]</td><td>Add or upgrade a dependency</td></tr>
<tr><td>go get [package]@[version]</td><td>Add or upgrade a dependency</td></tr>
<tr><td>go get [package]@[version]</td><td>Add or upgrade a dependency</td></tr>
</table>

| Command                      | Purpose                                           |
| ---------------------------- | ------------------------------------------------- |
| `go mod init <module-path>`  | Create a new module and `go.mod`                  |
| `go get <package>@<version>` | Add or upgrade a dependency                       |
| `go get [package]@none`      | Remove a dependency from the module graph         |
| `go mod tidy`                | Add missing and remove unused module requirements |
| `go mod download`            | Download dependencies to local module cache       |
| `go mod verify`              | Validate cached modules against `go.sum`          |
| `go list -m all`             | Print the full module dependency graph            |
<blockquote>
We add the `@` if we require a specific version of the package. If not just write the package path. 
For example:

<p>go get example.com/pkg (<strong>Gets the latest version)</strong></p>
<p>go get example.com/pkg@v1.2.3</p>
</blockquote>
