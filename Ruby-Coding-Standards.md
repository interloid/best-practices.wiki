# Ruby Coding Standards & Best Practices

## 1. Naming Conventions

### Classes & Modules

Use **PascalCase**.

```ruby
class UserService
end

module PaymentGateway
end
```

---

### Files

Use **snake_case**

```
user_service.rb
payment_gateway.rb
order_processor.rb
```

---

### Methods

Use snake_case

```ruby
def calculate_total
end

def send_email
end
```

❌ Avoid

```ruby
def CalculateTotal
end

def calculateTotal
end
```

---

### Variables

```ruby
user_name = "John"
order_count = 10
```

Keep names meaningful.

Good

```ruby
total_price
discount_amount
customer_name
```

Bad

```ruby
a
b
x
tmp
foo
```

---

### Constants

Use SCREAMING_SNAKE_CASE

```ruby
MAX_RETRY_COUNT = 3
DEFAULT_TIMEOUT = 30
```

---

### Boolean Methods

Always end with **?**

```ruby
admin?
valid?
empty?
present?
active?
```

Example

```ruby
def active?
  status == "active"
end
```

---

### Dangerous Methods

End with **!**

```ruby
save!
update!
destroy!
```

Only create a bang method if there is a safe version.

Good

```ruby
save
save!
```

---

### Setter Methods

End with "="

```ruby
def name=(value)
  @name = value
end
```

---

## 2. Indentation

Use **2 spaces**

Never use tabs.

Good

```ruby
if admin?
  puts "Admin"
end
```

---

## 3. Line Length

Maximum

```
80–100 characters
```

Split long statements.

Good

```ruby
users = User
          .active
          .verified
          .order(:name)
```

---

## 4. Blank Lines

Separate logical sections.

Good

```ruby
def create
  validate

  save_user

  send_email
end
```

---

## 5. Spaces

### Around operators

Good

```ruby
a = b + c
price *= quantity
```

Bad

```ruby
a=b+c
```

---

### After commas

Good

```ruby
add(1, 2, 3)
```

Bad

```ruby
add(1,2,3)
```

---

### Hash

Good

```ruby
{
  name: "John",
  age: 25
}
```

---

## 6. Be Consistent With String Quotes

Both `'single'` and `"double"` quotes are valid Ruby. What matters is picking one style for plain strings and using it everywhere, enforced by RuboCop's `Style/StringLiterals`.

**House style for this guide: use double quotes.** The examples throughout both wiki pages use double quotes, so we standardize on them — this also means you never have to switch quote characters when you later add interpolation.

```ruby
name     = "John"
greeting = "Hello #{name}"
```

If your project's RuboCop config prefers single quotes for non-interpolated strings instead, follow that. The rule is *consistency*, not a specific character.

---

## 7. Use Symbol Keys

Good

```ruby
{
  name: "John",
  age: 25
}
```

Avoid

```ruby
{
  :name => "John"
}
```

---

## 8. Use Early Return

Avoid nested if statements.

Bad

```ruby
def login(user)
  if user
    if user.active?
      puts "Welcome"
    end
  end
end
```

Good

```ruby
def login(user)
  return unless user
  return unless user.active?

  puts "Welcome"
end
```

---

## 9. Keep Methods Small

Ideal

```
5–15 lines
```

One method = One responsibility

Bad

```ruby
def process_order
  # validate

  # calculate

  # save

  # send email

  # update inventory

  # log

  # analytics
end
```

Good

```ruby
def process_order
  validate_order
  calculate_total
  save_order
  notify_customer
end
```

---

## 10. One Responsibility Per Method

Bad

```ruby
def save_user
  validate

  save

  send_email

  log

  analytics
end
```

Good

```ruby
def save_user
  validate
  persist
end
```

---

## 11. Avoid Long Parameter Lists

Bad

```ruby
create_user(name, age, email, city, phone)
```

Better

```ruby
create_user(user_params)
```

or

```ruby
User.new(params)
```

---

## 12. Don't Repeat Yourself (DRY)

Bad

```ruby
puts "Loading..."

puts "Loading..."
```

Good

```ruby
def loading
  puts "Loading..."
end
```

---

## 13. Prefer Guard Clauses

Good

```ruby
return if user.nil?

return unless user.active?
```

---

## 14. Avoid Deep Nesting

Bad

```ruby
if a
  if b
    if c
      puts "Done"
    end
  end
end
```

Good

```ruby
return unless a
return unless b
return unless c

puts "Done"
```

---

## 15. Prefer Enumerable Methods

Instead of loops

Good

```ruby
users.each do |user|
  puts user.name
end
```

Use

```ruby
map
select
reject
find
detect
any?
all?
none?
count
sum
group_by
```

Example

```ruby
names = users.map(&:name)
```

---

## 16. Use `each` Instead of `for`

Bad

```ruby
for user in users
  puts user.name
end
```

Good

```ruby
users.each do |user|
  puts user.name
end
```

---

## 17. Avoid Global Variables

Bad

```ruby
$counter = 10
```

---

## 18. Use Constants

Instead of magic numbers.

Bad

```ruby
sleep 30
```

Good

```ruby
DEFAULT_TIMEOUT = 30

sleep DEFAULT_TIMEOUT
```

---

## 19. Write Meaningful Comments

Don't explain **what**.

Explain **why**.

Bad

```ruby
# increment i
i += 1
```

Good

```ruby
# Retry because the payment gateway occasionally returns transient errors.
```

---

## 20. Avoid Comments When Code Can Explain Itself

Bad

```ruby
# get active users
users = User.where(active: true)
```

Good

```ruby
active_users = User.active
```

---

## 21. Prefer Predicate Methods

Bad

```ruby
if user.admin == true
```

Good

```ruby
if user.admin?
```

---

## 22. Use Safe Navigation

Good

```ruby
user&.address&.city
```

Instead of

```ruby
user.address.city if user
```

---

## 23. Prefer `unless` Only for Simple Conditions

Good

```ruby
return unless user
```

Avoid

```ruby
unless !user.active?
```

---

## 24. Use Keyword Arguments

Bad

```ruby
create_user("John", true, 30)
```

Good

```ruby
create_user(
  name: "John",
  admin: true,
  age: 30
)
```

---

## 25. Freeze Constants (if appropriate)

```ruby
COLORS = %w[
  red
  green
  blue
].freeze
```

---

## 26. Organize Methods

A common order inside a class:

```ruby
class User
  CONSTANT = 1

  attr_reader :name

  def initialize(name)
    @name = name
  end

  def public_method
  end

  private

  def helper_method
  end
end
```

---

## 27. Prefer Modules for Shared Behavior

```ruby
module Printable
  def print
    puts to_s
  end
end
```

---

## 28. Error Handling

Catch only expected exceptions.

Bad

```ruby
rescue
end
```

Good

```ruby
rescue ActiveRecord::RecordNotFound
end
```

---

## 29. Use `tap` for Object Configuration

```ruby
user = User.new.tap do |u|
  u.name = "John"
  u.email = "john@example.com"
  u.save!
end
```

---

## 30. Follow RuboCop

Most Ruby projects use **RuboCop** to enforce consistent style.

```bash
bundle exec rubocop
bundle exec rubocop -A
```

---

# General Clean Code Principles

* Use descriptive names.
* Keep classes focused on a single responsibility (SRP).
* Favor composition over inheritance.
* Avoid duplicate code (DRY).
* Keep methods short and cohesive.
* Minimize nested conditionals.
* Prefer immutable values when practical.
* Write unit tests for business logic.
* Refactor regularly instead of letting technical debt accumulate.
* Use consistent formatting across the project.

---

# Additional Ruby Formatting & Style Rules

## 1. Leave One Blank Line Between Methods

✅ Good

```ruby
class User
  def full_name
    "#{first_name} #{last_name}"
  end

  def active?
    status == "active"
  end
end
```

❌ Bad

```ruby
class User
  def full_name
    "#{first_name} #{last_name}"
  end
  def active?
    status == "active"
  end
end
```

---

## 2. Leave Blank Lines Between Logical Sections Inside a Method

Don't write one huge block.

✅ Good

```ruby
def create_user(params)
  validate_params(params)

  user = User.new(params)

  user.save!

  send_welcome_email(user)

  user
end
```

---

## 3. Add Blank Lines Around Guard Clauses When Appropriate

```ruby
def process_order(order)
  return unless order

  return unless order.paid?

  ship_order(order)
end
```

---

## 4. Leave a Blank Line Before `rescue`, `ensure`, and `else` Sections

```ruby
begin
  process_payment

rescue PaymentError => e
  log_error(e)

ensure
  cleanup
end
```

---

## 5. Keep One Empty Line Before `private` / `protected`

```ruby
class UserService
  def create
  end

  private

  def validate
  end
end
```

---

## 6. Don't Add Extra Blank Lines

❌ Bad

```ruby
def create


  save


end
```

Only one blank line where needed.

---

# Comments

## 7. Write Comments That Explain **Why**, Not **What**

❌ Bad

```ruby
# Increment count
count += 1
```

✅ Good

```ruby
# Retry because the external API occasionally returns transient failures.
retry_request
```

---

## 8. Use TODO, FIXME, OPTIMIZE

```ruby
# TODO: Replace with background job.

# FIXME: Doesn't handle timezone conversion.

# OPTIMIZE: This query performs multiple database calls.
```

---

## 9. Avoid Commented-Out Code

❌ Bad

```ruby
# user.save
```

Delete it. Git history keeps old code.

---

# Method Formatting

## 10. One Responsibility Per Method

Instead of

```ruby
def create
  validate
  save
  notify
  update_inventory
  generate_invoice
end
```

Split into smaller methods.

---

## 11. Keep Methods Around 5–15 Lines

Long methods usually indicate multiple responsibilities.

---

## 12. Avoid More Than 3 Levels of Nesting

❌ Bad

```ruby
if user
  if user.active?
    if user.admin?
      if user.allowed?
      end
    end
  end
end
```

Use guard clauses instead.

---

# Condition Formatting

## 13. Blank Lines Around Complex Logic

Instead of

```ruby
def create
  validate
  if valid?
    save
  end
  notify
end
```

Write

```ruby
def create
  validate

  if valid?
    save
  end

  notify
end
```

---

## 14. Multi-line Conditions

```ruby
if user.admin? &&
   user.active? &&
   user.verified?
  send_email
end
```

---

## 15. Prefer Guard Clauses

```ruby
return unless user
return unless user.active?

process(user)
```

---

# Blocks

## 16. `{}` vs `do...end`

Use `{}` for single-line blocks.

```ruby
users.map(&:name)
```

or

```ruby
users.map { |user| user.name }
```

Use `do...end` for multi-line blocks.

```ruby
users.each do |user|
  puts user.name
  puts user.email
end
```

---

# Arrays & Hashes

## 17. Multi-line Arrays

```ruby
COLORS = [
  "red",
  "green",
  "blue"
].freeze
```

---

## 18. Multi-line Hashes

```ruby
user = {
  name: "John",
  age: 20,
  city: "Chennai"
}
```

---

## 19. Trailing Comma

For multi-line collections, keep a trailing comma.

```ruby
user = {
  name: "John",
  age: 20,
}
```

This makes future additions cleaner in Git diffs.

---

# Alignment

## 20. Align Method Chains

```ruby
User
  .active
  .verified
  .order(:name)
  .limit(10)
```

---

## 21. Align Long Arguments

```ruby
User.create(
  name: "John",
  age: 25,
  city: "Chennai"
)
```

---

# Parentheses

## 22. Use Parentheses for Method Calls with Arguments

```ruby
calculate_total(price, quantity)
```

Not

```ruby
calculate_total price, quantity
```

---

## 23. Omit Parentheses for DSLs (Rails)

```ruby
validates :name, presence: true

belongs_to :user
```

---

# Boolean Style

## 24. Don't Compare With `true` or `false`

❌

```ruby
if active == true
```

✅

```ruby
if active?
```

---

## 25. Don't Compare With `nil`

❌

```ruby
if user != nil
```

✅

```ruby
if user
```

or

```ruby
unless user.nil?
```

---

# String Formatting

## 26. Prefer String Interpolation

❌

```ruby
"Hello " + name
```

✅

```ruby
"Hello #{name}"
```

---

# Magic Numbers

## 27. Replace Magic Numbers

❌

```ruby
sleep 30
```

✅

```ruby
DEFAULT_TIMEOUT = 30

sleep(DEFAULT_TIMEOUT)
```

---

# Class Organization

## 28. Organize Classes Consistently

```ruby
class User
  MAX_RETRIES = 3

  attr_reader :name

  def initialize(name)
    @name = name
  end

  def public_method
  end

  private

  def helper_method
  end
end
```

---

# Exception Handling

## 29. Rescue Specific Exceptions

```ruby
rescue ActiveRecord::RecordNotFound
```

Avoid

```ruby
rescue StandardError
```

unless you are re-raising or handling it deliberately.

---

# File Formatting

## 30. End Every File with a Newline

This is a POSIX convention and is enforced by many editors and linters.

---

# Frozen String Literal

## 31. Add Frozen String Literal Comment (if your project uses it)

```ruby
# frozen_string_literal: true
```

Place it as the first line of the file.

---

# Documentation

## 32. Add Documentation for Public APIs

For gems or reusable libraries, document public classes and methods using YARD.

```ruby
# Calculates the total order amount.
#
# @param items [Array<OrderItem>]
# @return [Numeric]
def calculate_total(items)
end
```

---

# General Cleanliness

## 33. Remove Debug Statements Before Committing

Never leave:

```ruby
puts user
p params
pp object
binding.pry
debugger
byebug
```

in production code.

---

# Follow the Boy Scout Rule

> **"Always leave the code cleaner than you found it."**

If you touch a file, improve naming, remove dead code, simplify logic, or add missing tests where appropriate—even if it's not directly related to your task.

---

## Ruby Code Review Checklist (Professional Teams)

Before creating a pull request, verify:

* ✅ One blank line between methods.
* ✅ Blank lines separate logical sections inside methods.
* ✅ No extra blank lines.
* ✅ Methods are short (ideally under 15 lines).
* ✅ Each method has a single responsibility.
* ✅ Maximum 2–3 levels of nesting.
* ✅ Guard clauses used where appropriate.
* ✅ Meaningful names for classes, methods, and variables.
* ✅ No magic numbers or hard-coded strings.
* ✅ Comments explain **why**, not **what**.
* ✅ No commented-out code.
* ✅ No debug statements (`puts`, `p`, `pp`, `binding.pry`, etc.).
* ✅ Consistent indentation (2 spaces, no tabs).
* ✅ Spaces around operators, after commas, and around logical sections.
* ✅ Use single quotes unless interpolation or escape sequences are needed.
* ✅ Long method chains and arguments are wrapped neatly.
* ✅ Rescue only expected exceptions.
* ✅ `private` and `protected` sections are clearly separated.
* ✅ RuboCop passes with no offenses.
* ✅ Tests are added or updated.

---

# Ruby Language Idioms & Features

The rules above cover formatting. This section covers idiomatic Ruby — writing code the way experienced Rubyists expect to read it.

## 34. Percent Literals for Word and Symbol Arrays

Use `%w` for arrays of strings and `%i` for arrays of symbols.

✅ Good

```ruby
COLORS  = %w[red green blue]
FIELDS  = %i[name email phone]
```

❌ Verbose

```ruby
COLORS = ["red", "green", "blue"]
FIELDS = [:name, :email, :phone]
```

---

## 35. Number Formatting with Underscores

Make large numbers readable.

```ruby
MAX_UPLOAD_SIZE = 10_000_000
ONE_MILLION     = 1_000_000
```

---

## 36. Heredocs for Multi-line Strings

Use squiggly heredocs (`<<~`) so indentation is stripped.

```ruby
message = <<~TEXT
  Hello #{name},

  Your order has shipped.
TEXT
```

The `<<~` form removes leading indentation, keeping the source readable.

---

## 37. Ternary Operator for Simple Conditions

Use a ternary only for short, simple expressions.

✅ Good

```ruby
status = active? ? "on" : "off"
```

❌ Avoid for complex logic

```ruby
result = a > b ? (c > d ? x : y) : z
```

Nested ternaries are hard to read — use `if`/`else` or `case`.

---

## 38. `case`/`when` for Multiple Conditions

Prefer `case` over long `if/elsif` chains.

```ruby
case status
when "active"     then activate
when "suspended"  then suspend
when "deleted"    then purge
else
  raise ArgumentError, "Unknown status: #{status}"
end
```

`case` uses the case-equality operator (`===`), so it also works with ranges and classes:

```ruby
case age
when 0..12   then "child"
when 13..19  then "teen"
else              "adult"
end
```

---

## 39. Pattern Matching (Ruby 3.0+)

Use `case/in` to destructure and match structured data.

```ruby
case response
in { status: 200, body: }
  handle_success(body)
in { status: 404 }
  handle_not_found
in { status: 400..499 => code }
  handle_client_error(code)
end
```

Pattern matching is powerful for parsing APIs, JSON, and nested hashes/arrays.

---

## 40. Memoization

Cache the result of an expensive computation with `||=`.

```ruby
def total
  @total ||= line_items.sum(&:price)
end
```

For methods that can legitimately return `nil` or `false`, use the defined-check form:

```ruby
def config
  return @config if defined?(@config)

  @config = load_config
end
```

---

## 41. Safe Hash Access with `fetch` and `dig`

Use `fetch` to require a key (fails loudly) or supply a default.

```ruby
timeout = options.fetch(:timeout)        # raises KeyError if missing
timeout = options.fetch(:timeout, 30)    # default of 30
```

Use `dig` to safely reach into nested structures.

```ruby
city = params.dig(:user, :address, :city)
```

---

## 42. Coercion Helpers: `Array()`, `Integer()`, `Float()`

Normalize input safely.

```ruby
Array(nil)        # => []
Array("a")        # => ["a"]
Array([1, 2])     # => [1, 2]

Integer("42")     # => 42 (raises on invalid input, unlike "abc".to_i => 0)
```

`Integer()` and `Float()` raise on bad input, which is usually safer than `to_i`/`to_f`.

---

## 43. Multiple Assignment and Destructuring

```ruby
first, last = full_name.split

a, b = b, a        # swap without a temp variable

status, *rest = %w[ok extra1 extra2]
```

---

## 44. Splat and Double Splat Arguments

```ruby
def log(*messages)          # collects positional args into an array
  messages.each { |m| puts m }
end

def configure(**options)    # collects keyword args into a hash
  @options = options
end
```

---

## 45. Blocks, Procs, and Lambdas

Prefer blocks for iteration. Use lambdas when you need a reusable, strict callable.

```ruby
double = ->(x) { x * 2 }
double.call(5)   # => 10
double.(5)       # => 10
```

Key difference: lambdas check argument count and `return` only exits the lambda; procs are lenient and `return` exits the enclosing method.

Write block-accepting methods with `yield`:

```ruby
def with_logging
  log("start")
  result = yield
  log("done")
  result
end
```

Guard with `block_given?`:

```ruby
def each_item
  return enum_for(:each_item) unless block_given?

  items.each { |item| yield item }
end
```

---

## 46. Prefer Expressive Enumerable Methods

Reach for the method that names your intent.

```ruby
users.each_with_object([]) { |u, acc| acc << u.name }   # build a collection
totals.reduce(0) { |sum, n| sum + n }                   # or totals.sum
users.group_by(&:role)                                  # partition by key
users.partition(&:active?)                              # => [active, inactive]
users.filter_map { |u| u.email if u.active? }           # map + compact (Ruby 2.7+)
users.tally                                             # count occurrences
users.each_slice(100)                                   # batch processing
users.min_by(&:age)
users.sum(&:salary)
```

Avoid manual index loops when an Enumerable method expresses the intent.

---

## 47. `then` / `yield_self` for Pipelines

Use `then` to chain transformations readably.

```ruby
User.find(id)
    .then { |user| Serializer.new(user) }
    .then(&:to_json)
```

---

## 48. Struct and `Data` for Simple Value Objects

Use `Struct` for small mutable value groupings, or `Data.define` (Ruby 3.2+) for immutable value objects.

```ruby
Point = Data.define(:x, :y) do
  def distance_to(other)
    Math.sqrt((x - other.x)**2 + (y - other.y)**2)
  end
end

origin = Point.new(x: 0, y: 0)
```

`Data` objects are immutable and come with `==`, `hash`, and a helpful `inspect`.

---

## 49. Mix In `Comparable` and `Enumerable`

Implement one method and gain a whole interface.

```ruby
class Version
  include Comparable

  attr_reader :number

  def initialize(number)
    @number = number
  end

  def <=>(other)
    number <=> other.number
  end
end
```

Defining `<=>` gives you `<`, `>`, `==`, `between?`, `clamp`, and sorting for free.

---

# Method & Argument Design

## 50. Keyword Arguments for Clarity

Prefer keyword arguments when a method takes several parameters, especially booleans.

```ruby
def create_user(name:, admin: false, notify: true)
end

create_user(name: "John", admin: true)
```

Avoid boolean positional arguments — `create_user("John", true, false)` is unreadable at the call site.

---

## 51. Default Argument Values

```ruby
def paginate(page: 1, per_page: 25)
end
```

Keep defaults simple; avoid defaults that depend on other arguments in surprising ways.

---

## 52. Return Early, Return Consistently

A method should have a predictable return type. Avoid returning a hash in one branch and `nil` in another when callers expect a consistent shape.

---

# Immutability

## 53. Freeze Mutable Constants

Prevent accidental mutation of shared constants.

```ruby
DEFAULT_HEADERS = {
  "Content-Type" => "application/json"
}.freeze

ROLES = %w[admin editor viewer].freeze
```

Note: `freeze` is shallow — nested objects must be frozen individually if needed.

---

# Exception Handling (Advanced)

## 54. Define Domain-Specific Exceptions

Create a small hierarchy so callers can rescue meaningfully.

```ruby
module Payments
  class Error < StandardError; end
  class DeclinedError < Error; end
  class TimeoutError < Error; end
end
```

Always inherit from `StandardError`, not `Exception`.

---

## 55. Raise with Context

```ruby
raise Payments::DeclinedError, "Card declined for order #{order.id}"
```

Provide a message that helps whoever reads the logs.

---

## 56. Use `ensure` for Cleanup

```ruby
def with_connection
  conn = pool.checkout
  yield conn
ensure
  pool.checkin(conn) if conn
end
```

`ensure` runs whether or not an exception was raised.

---

## 57. `retry` for Transient Failures

Retry cautiously, with a bounded count.

```ruby
def fetch_with_retry
  attempts = 0

  begin
    attempts += 1
    external_api.fetch
  rescue Net::OpenTimeout
    retry if attempts < MAX_RETRY_COUNT

    raise
  end
end
```

Never retry unconditionally — it can create infinite loops.

---

## 58. Prefer `rescue` in Method Body Over `begin`

For a whole-method rescue, you can omit `begin`:

```ruby
def process
  do_work
rescue ExternalApi::Error => e
  Rails.logger.error(e.message)
end
```

---

# Metaprogramming

## 59. Use Metaprogramming Sparingly

Metaprogramming (`define_method`, `method_missing`, `send`) is powerful but can make code hard to follow, debug, and search.

Acceptable use:

```ruby
%i[draft published archived].each do |state|
  define_method("#{state}?") do
    status == state.to_s
  end
end
```

If you implement `method_missing`, always implement `respond_to_missing?` too.

Avoid `send` to bypass private methods and never pass user input to `send`/`public_send` (a security risk).

---

# Object-Oriented Design

## 60. Use `attr_reader` / `attr_writer` / `attr_accessor`

```ruby
class User
  attr_reader :id            # read-only
  attr_accessor :name        # read + write

  def initialize(id, name)
    @id   = id
    @name = name
  end
end
```

Prefer `attr_reader` and expose writers only when mutation is genuinely needed.

---

## 61. `private` vs `protected`

- `private`: cannot be called with an explicit receiver (internal helpers).
- `protected`: can be called on another instance of the same class (useful for comparisons).

```ruby
class Account
  def >(other)
    balance > other.balance
  end

  protected

  def balance
    @balance
  end
end
```

---

## 62. Follow SOLID Principles

- **S — Single Responsibility:** a class should have one reason to change.
- **O — Open/Closed:** open for extension, closed for modification.
- **L — Liskov Substitution:** subclasses must be usable wherever the parent is.
- **I — Interface Segregation:** prefer small, focused interfaces (in Ruby, small modules/duck types).
- **D — Dependency Inversion:** depend on abstractions; inject collaborators rather than hard-coding them.

```ruby
# Dependency injection makes the mailer swappable and testable.
class Notifier
  def initialize(mailer: EmailMailer)
    @mailer = mailer
  end

  def notify(user)
    @mailer.deliver(user)
  end
end
```

---

## 63. Favor Composition Over Inheritance

Deep inheritance hierarchies are rigid. Prefer composing objects and mixing in small modules.

---

## 64. Program to Duck Types

Depend on the messages an object responds to, not its class.

```ruby
def render(document)
  document.to_pdf   # anything that responds to to_pdf works
end
```

---

# Where Does This Logic Belong? (Ruby)

Before the code smells, it helps to have a mental map of the tools Ruby gives you for *organizing* logic. Most smells below are really "this code is in the wrong container" — so knowing the containers first makes the fixes obvious.

Ask what the code *is*, and the right home follows:

| If the code is... | Put it in a... | See |
|---|---|---|
| A single unit of behavior | **Method** | §9, §50 |
| A group of related behaviors + state | **Class** | §60 |
| Behavior shared by unrelated classes | **Module (mixin)** | §27, §63 |
| A domain concept defined only by its values (money, coordinates, a date range) | **Value object** (`Data.define` / `Struct`) | §48, §71 |
| A comparison or ordering rule | **`Comparable` via `<=>`** | §49 |
| A one-off, passable piece of behavior | **Lambda / block** | §45 |
| A multi-step operation that isn't really "one object's" job | **Service object (PORO)** | §60, §62 |

The guiding principle is **Single Responsibility** (§62): each container should have one reason to change. When a method, class, or object starts having several reasons to change, that is the smell — and the fix is almost always to *move some of that responsibility into one of the containers above*.

> Note: In a Rails app, this Ruby-level map sits underneath the Rails "where does code belong?" guide (controllers → services → models → views → helpers). See the **Rails Development Standards** page, section 3.2, for how these containers map onto Rails layers.

---

# Code Smells

Code smells are surface indicators of deeper design problems. They are not bugs, but they signal that code will be hard to change. Tools like **RubyCritic**, **Reek**, and **Flog** help detect them.

Each smell below follows the same shape: **what it looks like → why it hurts → where the code should go instead.** The "fix" always means moving logic into one of the containers from the guide above.

## 65. Long Method

A method doing too much — you have to read all of it to understand any of it.

**Where it goes:** extract each logical step into its own small, well-named method (§9). The long method becomes a readable summary that reads like a table of contents.

```ruby
# Smell — one method, many jobs
def check_out
  validate_cart
  # ...20 lines of tax math...
  # ...15 lines of payment...
  # ...10 lines of email...
end

# Better — each step named; the outline is obvious
def check_out
  validate_cart
  charge(calculate_total)
  send_receipt
end
```

If the extracted steps start sharing a lot of state, that is a sign they want to become their own **class** (§60) or **service object** (§62).

## 66. Large Class / God Object

A class with too many responsibilities and instance variables — it knows about everything and changes for every reason (see Divergent Change, §73).

**Where it goes:** split the responsibilities into focused collaborators. A `User` that handles authentication, billing, *and* reporting should delegate each concern to its own class (§60) or module (§27).

```ruby
# Smell — User does everything
class User
  def authenticate(password); end
  def charge_card(amount);    end
  def generate_report;        end
end

# Better — one responsibility each
class User;          end
class Authenticator; end
class Billing;       end
class UserReport;    end
```

## 67. Long Parameter List

Many parameters make calls error-prone — callers can't remember the order, and booleans are unreadable at the call site.

```ruby
# Smell — what does `true, false` mean here?
def create_report(start_date, end_date, format, currency, timezone, locale)
end

create_report(d1, d2, "pdf", "USD", "IST", "en")
```

**Where it goes:** first, use **keyword arguments** (§50) so every argument is named. Second, when several arguments always travel together (`start_date` + `end_date`), that is a **data clump** (§70) — bundle them into a **value object** (§48).

```ruby
DateRange = Data.define(:start_date, :end_date)

def create_report(range:, format:, currency:)
end

create_report(range: DateRange.new(start_date: d1, end_date: d2),
              format: "pdf", currency: "USD")
```

## 68. Duplicated Code

The same logic in multiple places drifts out of sync over time.

**Where it goes:** extract it once (DRY) into the smallest container that fits — a **method** if it's within one class, a **module** (§27) if shared across classes, or a **class/value object** if the duplication is really a missing concept.

```ruby
# Smell — same formatting repeated
"$#{order.total.round(2)}"
"$#{invoice.amount.round(2)}"

# Better — one home for the rule
module MoneyFormatting
  def to_money(value)
    "$#{value.round(2)}"
  end
end
```

## 69. Feature Envy

A method more interested in another object's data than its own.

```ruby
# Smell — Order reaching deep into customer's internals
class Order
  def discount
    customer.membership.tier.discount_rate * total
  end
end
```

**Where it goes:** the discount rate is *the customer's* knowledge, so move that behavior onto `Customer` (the object that owns the data). `Order` then just asks for it. This also fixes the message chain (§80).

```ruby
class Customer
  def discount_rate
    membership.tier.discount_rate
  end
end

class Order
  def discount
    customer.discount_rate * total
  end
end
```

Rule of thumb: **put behavior next to the data it uses.**

## 70. Data Clumps

The same group of variables travels together everywhere (e.g. `start_date`, `end_date`, or `latitude`, `longitude`).

**Where it goes:** bundle them into a **value object** (§48). This is the direct fix for the long parameter list in §67 — the clump *is* a hidden concept waiting to be named.

```ruby
# Smell — these two always appear together
def duration(start_date, end_date); end
def overlaps?(start_date, end_date); end

# Better — the concept has a name and a home
DateRange = Data.define(:start_date, :end_date) do
  def duration
    (end_date - start_date).to_i
  end
end
```

## 71. Primitive Obsession

Using primitives (strings, integers, hashes) instead of small objects for domain concepts like money, email, or phone. The logic that belongs *with* that concept ends up scattered.

**Where it goes:** introduce a **value object** (§48) that carries both the value and its rules.

```ruby
# Smell — email validation logic scattered wherever a string is used
user.email.match?(/@/)

# Better — the concept owns its own rules
class EmailAddress
  def initialize(value)
    @value = value
  end

  def valid?
    @value.match?(URI::MailTo::EMAIL_REGEXP)
  end

  def to_s
    @value
  end
end
```

Storing money as a float is the most common example — see the Rails page (§33.3) for handling money as integers/`BigDecimal`.

## 72. Shotgun Surgery

One conceptual change forces small edits across many files — e.g. changing a tax rate means touching five classes.

**Where it goes:** gather the scattered responsibility into a single home (a class or module, §60 / §27) so the change happens in one place.

```ruby
# Smell — tax logic duplicated across files
order.total * 0.18
invoice.amount * 0.18
quote.subtotal * 0.18

# Better — one place owns the rule
class Tax
  RATE = 0.18

  def self.on(amount)
    amount * RATE
  end
end
```

## 73. Divergent Change

The opposite of shotgun surgery: one class changes for many unrelated reasons — a pricing change *and* a formatting change *and* a persistence change all edit the same class.

**Where it goes:** split the class by responsibility (§62, Single Responsibility) so each reason to change lives in its own class.

```ruby
# Smell — Report changes for calculation AND rendering reasons
class Report
  def calculate; end
  def to_pdf;    end
  def to_csv;    end
end

# Better — separate the axes of change
class ReportCalculation; end
class ReportRenderer;    end
```

## 74. Case Statements on Type

Repeated `case` on an object's type/role.

**Where it goes:** give each type its own class and move the branch body into a method they all share (polymorphism). The `case` disappears.

```ruby
# Smell
case animal.type
when "dog" then "Woof"
when "cat" then "Meow"
end

# Better — each class defines #sound
animal.sound
```

## 75. Nil Checks Everywhere

The same `nil?` / `&.` guard repeated throughout the code because an object might be absent.

**Where it goes:** remove the absence instead of checking for it everywhere — use the **Null Object** pattern (an object that responds like the real one but does nothing), or guarantee a non-nil value at construction.

```ruby
# Smell — every caller must guard
user.account&.plan&.name || "Free"

# Better — a Null Object stands in for "no account"
class NullAccount
  def plan_name = "Free"
end

def account
  super || NullAccount.new
end

user.account.plan_name
```

## 76. Comments Compensating for Bad Code

If a comment is needed to explain *what* a block of code does, the code is asking for a better name.

**Where it goes:** extract the block into a well-named method (§9, §20) so the name replaces the comment.

```ruby
# Smell
# check if the user can access the report
if user.active? && user.role == "admin" && user.confirmed?

# Better — the name says it
if user.can_access_reports?
```

Comments that explain *why* — a business reason or a workaround — are still valuable (§19). It is the *what* comments you want to turn into names.

## 77. Dead Code

Unused methods, variables, or commented-out blocks left "just in case".

**Where it goes:** delete it. Version control is your history (§9 above, *Avoid Commented-Out Code*). Dead code misleads readers into thinking it matters and rots because nothing exercises it.

```ruby
# Smell
# def legacy_export     # kept "just in case"
#   ...
# end

# Better — gone. `git log` remembers it.
```

## 78. Speculative Generality

Abstractions, configuration, or hooks added "for the future" that nothing actually uses — an unused parameter, a base class with one subclass, a strategy pattern with one strategy.

**Where it goes:** remove it until a real second case appears (**YAGNI** — "You Aren't Gonna Need It"). Generalize when the second use case arrives, not before.

```ruby
# Smell — a factory and strategy for a single format
class ExporterFactory
  def self.build(format = :pdf)
    PdfExporter.new
  end
end

# Better — just the thing you need today
PdfExporter.new
```

## 79. Temporary Field

An instance variable that is only set and used in certain circumstances, sitting empty the rest of the time — a sign that a cluster of behavior wants its own object.

**Where it goes:** extract a class that always has those fields populated — often a value object (§48) or a small collaborator.

```ruby
# Smell — @discount_code / @discount_rate only used during a sale
class Order
  def apply_sale(code, rate)
    @discount_code = code
    @discount_rate = rate
  end
end

# Better — a Discount object exists only when there is one
Discount = Data.define(:code, :rate)

class Order
  def apply(discount)
    @discount = discount
  end
end
```

## 80. Message Chains (Law of Demeter)

Long chains like `a.b.c.d` couple the caller to a deep internal structure — change any link and every caller breaks. This is often the visible symptom of feature envy (§69).

**Where it goes:** give the nearest object a method that hides the chain (a delegating method), so callers talk only to their immediate neighbor ("only talk to your friends, not your friends' friends").

```ruby
# Smell — caller knows the whole path
employee.department.manager.email

# Better — Employee exposes what the caller actually needs
class Employee
  def manager_email
    department.manager.email
  end
end

employee.manager_email
```

In Rails, `delegate` generates this for you:

```ruby
class Employee < ApplicationRecord
  belongs_to :department

  delegate :name, to: :department, prefix: true   # employee.department_name
end
```

---

# Refactoring Discipline

## 81. Refactor Under Test

Only refactor code that has tests (or add them first). Refactoring should not change observable behavior — tests prove that.

## 82. Small, Reversible Steps

Extract method → rename → inline → move. Make one change at a time and keep the suite green.

---

# Tooling & Project Hygiene

## 83. Pin the Ruby Version

Commit a `.ruby-version` file so everyone and CI use the same interpreter.

```text
3.3.0
```

## 84. Bundler and `Gemfile.lock`

Always commit `Gemfile.lock` for applications so dependency versions are reproducible. Use `bundle exec` to run project tools with the locked versions.

## 85. Static Analysis

In addition to RuboCop, consider:

- **Reek** — detects code smells.
- **Flog / Flay** — complexity and duplication metrics.
- **Sorbet** or **RBS** — optional static typing for large codebases.

## 86. Write Tests (RSpec or Minitest)

Cover business logic with unit tests. Two common frameworks:

```ruby
# RSpec
RSpec.describe SalaryCalculator do
  it "subtracts deductions from gross pay" do
    calculator = SalaryCalculator.new(employee)
    expect(calculator.call).to eq(45_000)
  end
end
```

```ruby
# Minitest
class SalaryCalculatorTest < Minitest::Test
  def test_subtracts_deductions
    assert_equal 45_000, SalaryCalculator.new(employee).call
  end
end
```

Test behavior, not implementation. Keep tests fast, isolated, and readable.

---

# Extended Code Review Checklist

In addition to the formatting checklist above, verify:

* ✅ Methods and classes each have a single responsibility (no god objects).
* ✅ No long parameter lists — value objects or keyword args used.
* ✅ No primitive obsession for domain concepts (money, email, etc.).
* ✅ No feature envy or Law-of-Demeter violations (long message chains).
* ✅ Exceptions inherit from `StandardError` and are rescued specifically.
* ✅ `ensure` used for cleanup; `retry` is bounded.
* ✅ Constants that are collections are frozen.
* ✅ Metaprogramming is justified and `respond_to_missing?` is paired with `method_missing`.
* ✅ Idiomatic Enumerable methods used instead of manual loops.
* ✅ No dead code or speculative generality.
* ✅ Code is covered by tests that assert behavior.

