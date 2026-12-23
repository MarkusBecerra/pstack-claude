# C++ patterns

Each pattern shows the wrong shape, the right shape, and what the compiler or a sanitizer catches.

## Wrap a C handle where you acquire it

```cpp
// Wrong: a throw or early return between fopen and fclose leaks the file.
FILE* f = std::fopen(path.c_str(), "rb");
if (!parse_header(f)) return std::nullopt;   // leak
std::fclose(f);

// Right: the deleter runs on every path out of scope.
struct FileCloser { void operator()(FILE* f) const noexcept { std::fclose(f); } };
using File = std::unique_ptr<FILE, FileCloser>;

File f{std::fopen(path.c_str(), "rb")};
if (!f) return std::unexpected(Error::open_failed);
if (!parse_header(f.get())) return std::unexpected(Error::bad_header);
```

The same shape works for library handles such as `sqlite3_open`/`sqlite3_close` or `curl_easy_init`/`curl_easy_cleanup`. The wrapper is the one place that names the release function.

## Rule of zero versus rule of five

```cpp
// Rule of zero: members own everything, so the compiler writes all five correctly.
class Order {
  std::string customer_;
  std::vector<Item> items_;
};

// Rule of five: only the class that wraps a raw resource writes them.
class MappedFile {
 public:
  explicit MappedFile(const std::filesystem::path&);
  ~MappedFile();
  MappedFile(const MappedFile&) = delete;
  MappedFile& operator=(const MappedFile&) = delete;
  MappedFile(MappedFile&& other) noexcept
      : data_{std::exchange(other.data_, nullptr)}, size_{std::exchange(other.size_, 0)} {}
  MappedFile& operator=(MappedFile&& other) noexcept {
    std::swap(data_, other.data_);
    std::swap(size_, other.size_);
    return *this;  // other's destructor releases the old mapping
  }
 private:
  void* data_ = nullptr;
  std::size_t size_ = 0;
};
```

`std::exchange` leaves the moved-from object empty, so its destructor is a no-op. The swap-based move assignment hands the old resource to `other`, whose destructor frees it.

## Dangling views

```cpp
// Wrong: the string_view points into a temporary std::string destroyed at the semicolon.
std::string_view ext = path.extension().string();
use(ext);  // ASan: stack-use-after-scope / heap-use-after-free

// Right: own it.
std::string ext = path.extension().string();

// Wrong: the reference is invalidated when push_back reallocates.
Item& first = items.front();
items.push_back(make_item());
first.name = "x";  // ASan: heap-use-after-free

// Right: hold an index, or reserve and prove the capacity.
std::size_t first = 0;
items.push_back(make_item());
items[first].name = "x";
```

## Closed alternatives as a variant

```cpp
// Wrong: an optional-field bag allows a circle with a width.
struct Shape { std::string kind; std::optional<double> radius; std::optional<double> width, height; };

// Right: each alternative carries exactly its own fields.
template <class... Fs> struct overloaded : Fs... { using Fs::operator()...; };

struct Circle { double radius; };
struct Rect   { double width; double height; };
using Shape = std::variant<Circle, Rect>;

double area(const Shape& s) {
  return std::visit(overloaded{
      [](const Circle& c) { return std::numbers::pi * c.radius * c.radius; },
      [](const Rect& r)   { return r.width * r.height; },
  }, s);
}
// Adding a third alternative makes every visit without a case fail to compile.
```

## Strong types for primitives

```cpp
// Wrong: two ints in a row, swapped at a call site, compile fine.
void transfer(int from_account, int to_account);

// Right: a tagged wrapper makes the swap a compile error.
template <class Tag> struct Strong {
  explicit constexpr Strong(int v) : value{v} {}
  int value;
  auto operator<=>(const Strong&) const = default;
};
using AccountId = Strong<struct AccountIdTag>;
using Cents     = Strong<struct CentsTag>;
void transfer(AccountId from, AccountId to, Cents amount);
```

## Errors in the return type

```cpp
enum class ConfigError { not_found, bad_syntax, missing_key };

[[nodiscard]] std::expected<Config, ConfigError> load_config(const std::filesystem::path&);

auto cfg = load_config(p);
if (!cfg) return report(cfg.error());
start(*cfg);
```

`[[nodiscard]]` turns a dropped result into a warning, and `-Werror` turns the warning into a build failure.

## Concepts

```cpp
// Wrong: the error for total_quantity(42) is pages of substitution failures.
template <class R> auto total_quantity(const R& r) { /* ... */ }

// Right: the error says "constraint not satisfied: std::ranges::input_range<int>".
template <std::ranges::input_range R>
  requires std::same_as<std::ranges::range_value_t<R>, Item>
std::size_t total_quantity(const R& items) {
  std::size_t n = 0;
  for (const Item& i : items) n += i.quantity;
  return n;
}
```

## Threads that can't be forgotten

```cpp
// Wrong: if anything throws before join(), ~thread calls std::terminate.
std::thread t{work};
setup();          // throws
t.join();

// Right: jthread joins in its destructor and passes a stop_token.
std::jthread t{[](std::stop_token st) { while (!st.stop_requested()) step(); }};
```

## Sanitizer presets

A debug preset that runs the checks the rules above rely on:

```json
{ "name": "asan", "inherits": "debug",
  "cacheVariables": {
    "CMAKE_CXX_FLAGS": "-fsanitize=address,undefined -fno-omit-frame-pointer",
    "CMAKE_EXE_LINKER_FLAGS": "-fsanitize=address,undefined" } },
{ "name": "tsan", "inherits": "debug",
  "cacheVariables": {
    "CMAKE_CXX_FLAGS": "-fsanitize=thread",
    "CMAKE_EXE_LINKER_FLAGS": "-fsanitize=thread" } }
```

Prebuilt vcpkg dependencies are not instrumented, so a sanitizer report that starts inside a dependency needs the dependency rebuilt with the same flags (a custom triplet) before you trust or dismiss it.
