<h3>Missing features</h3>
<ul>
  <!-- OOP & Type System -->
  <li>Classes and Objects: Go has no <code class="language-csharp">class</code> keyword; it uses <code class="language-go">struct</code> types and values/pointers instead.</li>
  <li>Inheritance: Go does not support class inheritance (<code class="language-csharp">: BaseClass</code>); it uses struct embedding (composition) instead.</li>
  <li>Abstract, Virtual, and Sealed Types: Go has no <code class="language-csharp">abstract</code>, <code class="language-csharp">virtual</code>, <code class="language-csharp">override</code>, or <code class="language-csharp">sealed</code> modifiers.</li>
  <li>Constructors and Destructors: Go has no constructor or finalizer syntax; developers write regular factory functions (e.g., <code class="language-go">NewUser()</code>).</li>
  <li>Access Modifiers: Go lacks <code class="language-csharp">public</code>, <code class="language-csharp">private</code>, <code class="language-csharp">protected</code>, and <code class="language-csharp">internal</code> keywords; visibility is controlled solely by whether an identifier starts with a capital letter.</li>
  <li>Enums: Go lacks a true <code class="language-csharp">enum</code> type and simulates them using <code class="language-go">const</code> blocks and <code class="language-go">iota</code>.</li>
  <li>Properties (Getters and Setters): Go has no <code class="language-csharp">get</code>, <code class="language-csharp">set</code>, or <code class="language-csharp">init</code> property syntax; structs expose fields directly or use standard methods.</li>
  <li>Indexers: Go does not allow custom types to be indexed with brackets (<code class="language-csharp">obj[i]</code>); indexing only works on built-in arrays, slices, maps, and strings.</li>
  <li>Records: Go has no <code class="language-csharp">record</code> or <code class="language-csharp">record struct</code> for concise immutable types or <code class="language-csharp">with</code> expressions.</li>
  <li>Tuples: Go does not have a standalone tuple type like <code class="language-csharp">(int, string)</code>; functions can return multiple values, but they cannot be stored as a single tuple variable.</li>
  <li>Nested / Inner Types: Go does not allow defining a <code class="language-go">struct</code> or <code class="language-go">interface</code> inside another struct or inside a function.</li>
  <li>Partial Types: Go has no <code class="language-csharp">partial</code> keyword to split a <code class="language-go">struct</code> definition across multiple files.</li>
  <li>Static Classes and Static Members: Go has no <code class="language-csharp">static</code> keyword; package-level variables and functions replace static members (e.g., <code class="language-go">math.Sqrt()</code> instead of a <code class="language-csharp">Math</code> class).</li>
  <li>Explicit Interface Implementation: Go has no <code class="language-csharp">implements</code> keyword; types satisfy interfaces implicitly.</li>
  <li>Delegates and Events: Go has no multicast delegates or <code class="language-csharp">event</code> keyword; it uses function types, interfaces, or channels.</li>
  <li>Extension Methods: Go does not allow adding methods to types defined in external packages (no <code class="language-csharp">this Type param</code> extension syntax).</li>

  <!-- Control Flow & Error Handling -->
  <li>Exceptions: Go has no <code class="language-csharp">try</code>, <code class="language-csharp">catch</code>, <code class="language-csharp">finally</code>, or <code class="language-csharp">throw</code>; errors are returned as standard <code class="language-go">error</code> values.</li>
  <li>while and do-while Loops: Go has no <code class="language-csharp">while</code> or <code class="language-csharp">do</code> keywords; <code class="language-go">for</code> is the only loop construct.</li>
  <li>foreach Loops: Go has no <code class="language-csharp">foreach</code> keyword; it uses <code class="language-go">for ... range</code> instead.</li>
  <li>Async / Await: Go has no <code class="language-csharp">async</code> or <code class="language-csharp">await</code> keywords; concurrency is handled via <code class="language-go">go</code> routines and channels.</li>
  <li>Yield Iterators: Go has no <code class="language-csharp">yield return</code> or <code class="language-csharp">yield break</code> keywords.</li>
  <li>Pattern Matching: Go has no relational, property, positional, or list pattern matching (<code class="language-csharp">is</code>, <code class="language-csharp">and</code>, <code class="language-csharp">or</code>, <code class="language-csharp">not</code> patterns).</li>
  <li>LINQ Query Expressions: Go has no built-in query syntax (<code class="language-csharp">from</code>, <code class="language-csharp">where</code>, <code class="language-csharp">select</code>) or standard functional collection pipelines.</li>

  <!-- Operators, Functions & Metaprogramming -->
  <li>Ternary Operator: Go has no <code class="language-csharp">? :</code> conditional operator; you must use <code class="language-go">if / else</code>.</li>
  <li>Null-Coalescing and Null-Conditional Operators: Go has no <code class="language-csharp">??</code>, <code class="language-csharp">??=</code>, or <code class="language-csharp">?.</code> operators; you must write explicit <code class="language-go">if x == nil</code> checks.</li>
  <li>Operator Overloading and Custom Casts: Go does not allow overloading operators (<code class="language-csharp">+</code>, <code class="language-csharp">==</code>) or defining <code class="language-csharp">implicit</code> / <code class="language-csharp">explicit</code> conversion operators.</li>
  <li>Implicit Type Conversions: Go never automatically converts between numeric types (e.g., <code class="language-go">int</code> to <code class="language-go">float64</code> requires explicit <code class="language-go">float64(x)</code>).</li>
  <li>Function / Method Overloading: Go does not allow multiple functions or methods with the same name in the same package.</li>
  <li>Default / Optional Parameters and Named Arguments: Go requires all arguments to be passed in exact positional order with no default values.</li>
  <li>Reference and Output Parameters: Go has no <code class="language-csharp">ref</code>, <code class="language-csharp">out</code>, or <code class="language-csharp">in</code> parameter modifiers; everything is passed by value (using explicit pointers <code class="language-go">*T</code> when mutation is needed).</li>
  <li>Attributes / Annotations: Go has no <code class="language-csharp">[Attribute]</code> metadata system; it only has string struct tags like <code class="language-go">`json:"name"`</code>.</li>
  <li>Preprocessor Directives: Go has no <code class="language-csharp">#if</code>, <code class="language-csharp">#define</code>, or <code class="language-csharp">#region</code> directives.</li>
  <li>Dynamic Typing: Go has no <code class="language-csharp">dynamic</code> keyword; all types are statically checked at compile time (using <code class="language-go">any</code> / <code class="language-go">interface{}</code> with type assertions when needed).</li>
  <li>Pointer Arithmetic: Even though Go has pointers (<code class="language-go">*T</code>), standard Go forbids pointer arithmetic (outside the <code class="language-go">unsafe</code> package).</li>

  <!-- Built-in Data Structures -->
  <li>Sets: Go has no built-in <code class="language-csharp">HashSet&lt;T&gt;</code> or <code class="language-csharp">SortedSet&lt;T&gt;</code>; sets are simulated with <code class="language-go">map[T]struct{}</code>.</li>
  <li>Queues and Stacks: Go's standard library has no generic <code class="language-csharp">Queue&lt;T&gt;</code>, <code class="language-csharp">Stack&lt;T&gt;</code>, or <code class="language-csharp">PriorityQueue&lt;TElement, TPriority&gt;</code>.</li>
  <li>Sorted Maps / Dictionaries: Go has no built-in <code class="language-csharp">SortedDictionary&lt;TKey, TValue&gt;</code>; Go's <code class="language-go">map</code> iteration order is randomized.</li>
  <li>Immutable / Frozen Collections: Go has no built-in read-only collections like <code class="language-csharp">ImmutableList&lt;T&gt;</code> or <code class="language-csharp">FrozenDictionary&lt;TKey, TValue&gt;</code>.</li>
</ul>
