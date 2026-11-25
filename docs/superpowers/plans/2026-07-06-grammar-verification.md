# GQL Grammar Verification & Fuzzing System Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build an end-to-end verification and fuzzing system that validates the gql lexer/parser against the official ISO/IEC 39075 BNF grammar (plus a supplementary Geode-extension grammar), detecting drift on every change.

**Architecture:** Extend the `ebnf` library (`~/src/devnw/zig/ebnf`) with a new `bnf` module that parses the ISO SQL-standard-style BNF notation used by the ISO 39075 digital artifact, validates grammars, and generates random sentences from them (choice-stream driven, so it composes with coverage-guided fuzzing). The gql repo vendors the ISO grammar + a Geode-extension grammar, adds a `grammar-verify` build tool (keyword drift checks, grammar validation, corpus conformance, deterministic generation ratchet) and a grammar-guided `std.testing.fuzz` target, all wired into Makefile + GitLab CI.

**Tech Stack:** Zig (local 0.15.2, CI 0.16.0 — code must compile on both), `ebnf` package (gitlab.com/devnw/zig/ebnf, new v0.2.0), GNU Make, GitLab CI.

## Global Constraints

- All new Zig code must compile under Zig 0.15.2 **and** 0.16.0 (gql CI pins `ZIG_VERSION: "0.16.0"`; ebnf `minimum_zig_version` is `0.15.1`). Avoid APIs that differ between the two (use unmanaged containers with explicit allocators; use `std.Random.DefaultPrng`).
- The ISO grammar file is the digital artifact from `https://standards.iso.org/iso-iec/39075/ed-1/en/ISO_IEC_39075(en).bnf.txt` (3,502 lines, 814 productions, 314 distinct CAPS keyword terminals). It is vendored, never hand-edited.
- gql's parser implements a **subset** of ISO GQL. Therefore: full-grammar random sentences must never crash the lexer/parser (fuzz property), but are not required to parse successfully. Parse-success is enforced only via (a) the curated corpus and (b) the deterministic-generation ratchet.
- Keyword compliance single-source-of-truth is `src/language_metadata.zig` in the gql repo (`Compliance` enum distinguishes ISO vs `geode_extension`).
- ebnf repo work happens on branch `feat/iso-bnf` (from current clean HEAD `9fd41b1` on `fix/low-security-findings`); it is committed, tagged `v0.2.0`, and pushed so gql can depend on it by git URL. gql repo work happens on a feature branch `feat/grammar-verification`.
- Commit messages end with `Co-Authored-By: Claude Fable 5 <noreply@anthropic.com>`.
- Existing Makefile/build.zig/CI conventions in each repo must be followed (e.g. gql Makefile has `help` comments per target; build steps use `b.step(...)`).

## ISO BNF Notation Reference (normative for Part A)

Derived from inspection of the artifact; the parser must handle exactly this:

- File begins with a banner block (lines of `*` and prose). Everything before the first line matching `^<[^>]+> ::=` is ignored.
- A production is `<name> ::=` at column 0, where `name` may contain lowercase letters, digits, spaces, hyphens, `/`, `:` (e.g. `<GQL-program>`, `<implementation-defined access mode>`). Body runs until the next column-0 production header or EOF. Blank/whitespace-only lines may appear **inside** a body (e.g. between `ASIN` and `AT` in `<reserved word>`).
- Body grammar:
  - alternation: alternatives separated by `|` (typically at line start indented `  | `, but structurally just a `|` token)
  - `[ x ]` = optional; `{ x y }` = grouping (NOT repetition)
  - postfix `...` = one-or-more repetition of the immediately preceding element (so `[ x ]...` ≡ zero-or-more x)
  - `<name>` = nonterminal reference; `CAPS_WORD` (`[A-Z][A-Z0-9_]*`) = keyword terminal
  - `!! <text to end of line>` = implementation-defined ("See the Syntax Rules") — appears both as a whole alternative and inline after an element (e.g. `<double single quote>!! See the Syntax Rules.`)
- **Single-char special case:** ~30 character-level productions have a body that is a single punctuation character (e.g. `<comma> ::= ,`, `<vertical bar> ::= |`, `<left bracket> ::= [`, `<space> ::= ` followed by a line holding one space). Rule: if a production's body, with newlines removed and 4-space indent stripped, is exactly one character, the body is a **char literal terminal** — including when that character is `|`, `[`, `{`, `<`, or a space. Only after this check does normal body tokenization apply.

---

# Part A — ebnf repo (`/home/benji/src/devnw/zig/ebnf`)

### Task A1: ISO-BNF parser module (`src/bnf/bnf.zig`)

**Files:**
- Create: `/home/benji/src/devnw/zig/ebnf/src/bnf/bnf.zig`
- Modify: `/home/benji/src/devnw/zig/ebnf/src/lib.zig` (add `pub const bnf = @import("bnf/bnf.zig");` near the other public re-exports at the top)

**Interfaces:**
- Consumes: nothing (self-contained; uses only `std`)
- Produces (used by A2/A3 and Part B):
  - `pub const Node = union(enum) { seq: []const *Node, choice: []const *Node, opt: *Node, group: *Node, rep: *Node, keyword: []const u8, char: u8, nonterm: []const u8, impl_defined }`
  - `pub const Grammar = struct { ... rules: std.StringArrayHashMapUnmanaged(*Node) ... }` with `pub fn deinit(self: *Grammar) void`, `pub fn find(self: *const Grammar, name: []const u8) ?*Node`, `pub fn ruleCount(self: *const Grammar) usize`
  - `pub fn parse(gpa: std.mem.Allocator, src: []const u8) ParseError!Grammar` where `pub const ParseError = error{ SyntaxError, DuplicateRule, OutOfMemory }`
  - All rule names and node strings are **duplicated into the Grammar's arena** (Grammar owns everything; caller may free `src` after parse).

- [ ] **Step 1: Create branch**

```bash
cd /home/benji/src/devnw/zig/ebnf && git checkout -b feat/iso-bnf
```

- [ ] **Step 2: Write failing tests** — create `src/bnf/bnf.zig` containing ONLY the test blocks below (plus `const std = @import("std");`), so they fail to compile against missing decls; then immediately write the implementation in the same file (Step 3). Tests to include:

```zig
test "bnf: parses simple production with alternation and optional" {
    const src =
        \\Header banner to be skipped.
        \\
        \\<end transaction command> ::=
        \\    <rollback command>
        \\  | <commit command>
        \\
        \\<rollback command> ::=
        \\    ROLLBACK [ WORK ]
        \\
        \\<commit command> ::=
        \\    COMMIT
    ;
    var g = try parse(std.testing.allocator, src);
    defer g.deinit();
    try std.testing.expectEqual(@as(usize, 3), g.ruleCount());
    const etc = g.find("end transaction command").?;
    try std.testing.expect(etc.* == .choice);
    try std.testing.expectEqual(@as(usize, 2), etc.choice.len);
    const rb = g.find("rollback command").?;
    // ROLLBACK [ WORK ]  => seq(keyword, opt(keyword))
    try std.testing.expect(rb.* == .seq);
    try std.testing.expect(rb.seq[0].* == .keyword);
    try std.testing.expectEqualStrings("ROLLBACK", rb.seq[0].keyword);
    try std.testing.expect(rb.seq[1].* == .opt);
}

test "bnf: grouping, repetition, nested" {
    const src =
        \\<list> ::=
        \\    <item> [ { <comma> <item> }... ]
        \\
        \\<item> ::=
        \\    X
        \\
        \\<comma> ::=
        \\    ,
    ;
    var g = try parse(std.testing.allocator, src);
    defer g.deinit();
    const list = g.find("list").?;
    try std.testing.expect(list.* == .seq);
    const tail = list.seq[1]; // [ {..}... ]
    try std.testing.expect(tail.* == .opt);
    try std.testing.expect(tail.opt.* == .rep);
    try std.testing.expect(tail.opt.rep.* == .group);
    const comma = g.find("comma").?;
    try std.testing.expect(comma.* == .char);
    try std.testing.expectEqual(@as(u8, ','), comma.char);
}

test "bnf: single-char productions incl structural chars and space" {
    const src =
        \\<vertical bar> ::=
        \\    |
        \\
        \\<left bracket> ::=
        \\    [
        \\
        \\<space> ::=
        \\     
    ;
    var g = try parse(std.testing.allocator, src);
    defer g.deinit();
    try std.testing.expectEqual(@as(u8, '|'), g.find("vertical bar").?.char);
    try std.testing.expectEqual(@as(u8, '['), g.find("left bracket").?.char);
    try std.testing.expectEqual(@as(u8, ' '), g.find("space").?.char);
}

test "bnf: implementation-defined alternative and inline marker" {
    const src =
        \\<mode> ::=
        \\    !! See the Syntax Rules.
        \\
        \\<esc> ::=
        \\    <double single quote>!! See the Syntax Rules.
        \\  | A
    ;
    var g = try parse(std.testing.allocator, src);
    defer g.deinit();
    try std.testing.expect(g.find("mode").?.* == .impl_defined);
    const esc = g.find("esc").?;
    try std.testing.expect(esc.* == .choice);
    try std.testing.expect(esc.choice[0].* == .seq); // nonterm + impl_defined
}

test "bnf: blank line inside body does not split production" {
    const src =
        \\<words> ::=
        \\    ASIN
        \\    
        \\  | AT
    ;
    var g = try parse(std.testing.allocator, src);
    defer g.deinit();
    try std.testing.expectEqual(@as(usize, 1), g.ruleCount());
    try std.testing.expectEqual(@as(usize, 2), g.find("words").?.choice.len);
}

test "bnf: duplicate rule rejected" {
    const src =
        \\<a> ::=
        \\    X
        \\
        \\<a> ::=
        \\    Y
    ;
    try std.testing.expectError(error.DuplicateRule, parse(std.testing.allocator, src));
}
```

- [ ] **Step 3: Implement the parser** in the same file, above the tests:

```zig
const std = @import("std");

pub const Node = union(enum) {
    seq: []const *Node,
    choice: []const *Node,
    opt: *Node,
    group: *Node,
    rep: *Node,
    keyword: []const u8,
    char: u8,
    nonterm: []const u8,
    impl_defined,
};

pub const ParseError = error{ SyntaxError, DuplicateRule, OutOfMemory };

pub const Grammar = struct {
    arena: std.heap.ArenaAllocator,
    rules: std.StringArrayHashMapUnmanaged(*Node),

    pub fn deinit(self: *Grammar) void {
        self.arena.deinit();
        self.* = undefined;
    }
    pub fn find(self: *const Grammar, name: []const u8) ?*Node {
        return self.rules.get(name);
    }
    pub fn ruleCount(self: *const Grammar) usize {
        return self.rules.count();
    }
};

pub fn parse(gpa: std.mem.Allocator, src: []const u8) ParseError!Grammar {
    var g = Grammar{
        .arena = std.heap.ArenaAllocator.init(gpa),
        .rules = .{},
    };
    errdefer g.deinit();
    const a = g.arena.allocator();

    // 1. Split into (name, raw body) productions at column-0 `<...> ::=` headers.
    var headers: std.ArrayListUnmanaged(struct { name: []const u8, body_start: usize }) = .{};
    defer headers.deinit(gpa);
    var it = std.mem.splitScalar(u8, src, '\n');
    var offset: usize = 0;
    while (it.next()) |line| : (offset += line.len + 1) {
        if (headerName(line)) |name| {
            try headers.append(gpa, .{ .name = name, .body_start = offset + line.len + 1 });
        }
    }
    if (headers.items.len == 0) return error.SyntaxError;

    for (headers.items, 0..) |h, i| {
        const body_end = if (i + 1 < headers.items.len) blk: {
            // header line begins at body_start of previous minus its own length —
            // recompute: body of rule i ends where header line of rule i+1 begins.
            const next_start = headers.items[i + 1].body_start;
            // back up over the header line itself
            var j = next_start - 1; // index of '\n' terminating header line
            while (j > 0 and src[j - 1] != '\n') j -= 1;
            break :blk j;
        } else src.len;
        const body = src[@min(h.body_start, src.len)..body_end];
        const name = try a.dupe(u8, h.name);
        const node = try parseBody(a, body);
        const gop = try g.rules.getOrPut(a, name);
        if (gop.found_existing) return error.DuplicateRule;
        gop.value_ptr.* = node;
    }
    return g;
}

/// Returns the production name if `line` is a column-0 `<name> ::=` header.
fn headerName(line: []const u8) ?[]const u8 {
    if (line.len < 6 or line[0] != '<') return null;
    const close = std.mem.indexOfScalar(u8, line, '>') orelse return null;
    const rest = std.mem.trim(u8, line[close + 1 ..], " \t\r");
    if (!std.mem.eql(u8, rest, "::=")) return null;
    return line[1..close];
}

fn parseBody(a: std.mem.Allocator, body: []const u8) ParseError!*Node {
    // Single-char special case: strip newlines and a leading 4-space indent per
    // line; if exactly one char remains, it's a char-literal terminal.
    if (singleCharBody(body)) |c| {
        const n = try a.create(Node);
        n.* = .{ .char = c };
        return n;
    }
    var p = BodyParser{ .a = a, .src = body, .i = 0 };
    const node = try p.parseChoice();
    p.skipWs();
    if (p.i != p.src.len) return error.SyntaxError;
    return node;
}

fn singleCharBody(body: []const u8) ?u8 {
    var found: ?u8 = null;
    var lines = std.mem.splitScalar(u8, body, '\n');
    while (lines.next()) |raw| {
        var line = raw;
        if (line.len > 0 and line[line.len - 1] == '\r') line = line[0 .. line.len - 1];
        // strip up to 4 leading spaces of indent
        var k: usize = 0;
        while (k < 4 and k < line.len and line[k] == ' ') k += 1;
        const content = line[k..];
        if (content.len == 0) continue;
        if (content.len == 1) {
            if (found != null) return null;
            found = content[0];
        } else {
            // a line of trailing spaces only (e.g. the <space> rule) collapses
            const trimmed = std.mem.trimRight(u8, content, " ");
            if (trimmed.len == 0) {
                if (found != null) return null;
                found = ' ';
            } else return null;
        }
    }
    // Only treat non-alphanumeric as char literal; a single CAPS letter is a keyword.
    if (found) |c| if (!std.ascii.isAlphanumeric(c)) return c;
    return null;
}

const BodyParser = struct {
    a: std.mem.Allocator,
    src: []const u8,
    i: usize,

    fn skipWs(self: *BodyParser) void {
        while (self.i < self.src.len) : (self.i += 1) {
            switch (self.src[self.i]) {
                ' ', '\t', '\r', '\n' => {},
                else => return,
            }
        }
    }

    fn parseChoice(self: *BodyParser) ParseError!*Node {
        var alts: std.ArrayListUnmanaged(*Node) = .{};
        try alts.append(self.a, try self.parseSeq());
        while (true) {
            self.skipWs();
            if (self.i < self.src.len and self.src[self.i] == '|') {
                self.i += 1;
                try alts.append(self.a, try self.parseSeq());
            } else break;
        }
        if (alts.items.len == 1) return alts.items[0];
        const n = try self.a.create(Node);
        n.* = .{ .choice = try alts.toOwnedSlice(self.a) };
        return n;
    }

    fn parseSeq(self: *BodyParser) ParseError!*Node {
        var elems: std.ArrayListUnmanaged(*Node) = .{};
        while (try self.parseElement()) |e| try elems.append(self.a, e);
        if (elems.items.len == 0) return error.SyntaxError;
        if (elems.items.len == 1) return elems.items[0];
        const n = try self.a.create(Node);
        n.* = .{ .seq = try elems.toOwnedSlice(self.a) };
        return n;
    }

    /// One element with optional postfix `...`; null at choice/close boundaries.
    fn parseElement(self: *BodyParser) ParseError!?*Node {
        self.skipWs();
        if (self.i >= self.src.len) return null;
        const c = self.src[self.i];
        var node: *Node = undefined;
        switch (c) {
            '|', ']', '}' => return null,
            '<' => {
                const close = std.mem.indexOfScalarPos(u8, self.src, self.i, '>') orelse
                    return error.SyntaxError;
                node = try self.mk(.{ .nonterm = try self.a.dupe(u8, self.src[self.i + 1 .. close]) });
                self.i = close + 1;
            },
            '[' => {
                self.i += 1;
                const inner = try self.parseChoice();
                try self.expect(']');
                node = try self.mk(.{ .opt = inner });
            },
            '{' => {
                self.i += 1;
                const inner = try self.parseChoice();
                try self.expect('}');
                node = try self.mk(.{ .group = inner });
            },
            '!' => {
                if (self.i + 1 < self.src.len and self.src[self.i + 1] == '!') {
                    // consume to end of line
                    const nl = std.mem.indexOfScalarPos(u8, self.src, self.i, '\n') orelse self.src.len;
                    self.i = nl;
                    node = try self.mk(.impl_defined);
                } else return error.SyntaxError;
            },
            'A'...'Z' => {
                var j = self.i;
                while (j < self.src.len) : (j += 1) {
                    switch (self.src[j]) {
                        'A'...'Z', '0'...'9', '_' => {},
                        else => break,
                    }
                }
                node = try self.mk(.{ .keyword = try self.a.dupe(u8, self.src[self.i..j]) });
                self.i = j;
            },
            '.' => {
                // A bare `...` with no preceding element is a syntax error;
                // postfix handling below consumes it when attached.
                return error.SyntaxError;
            },
            else => return error.SyntaxError,
        }
        // postfix `...` (no whitespace requirement between element and dots)
        self.skipWs();
        if (self.i + 2 < self.src.len + 1 and self.i + 3 <= self.src.len and
            std.mem.eql(u8, self.src[self.i .. self.i + 3], "..."))
        {
            self.i += 3;
            node = try self.mk(.{ .rep = node });
        }
        return node;
    }

    fn expect(self: *BodyParser, c: u8) ParseError!void {
        self.skipWs();
        if (self.i >= self.src.len or self.src[self.i] != c) return error.SyntaxError;
        self.i += 1;
    }

    fn mk(self: *BodyParser, v: Node) ParseError!*Node {
        const n = try self.a.create(Node);
        n.* = v;
        return n;
    }
};
```

Then add to `src/lib.zig` (near the top with the other `pub const` re-exports):

```zig
pub const bnf = @import("bnf/bnf.zig");
```

And ensure lib tests pick up the new file — add at the bottom of `src/lib.zig`'s test section:

```zig
test {
    _ = bnf;
}
```

- [ ] **Step 4: Run tests, verify pass**

Run: `cd /home/benji/src/devnw/zig/ebnf && zig build test --summary all`
Expected: all tests pass including the 6 new `bnf:` tests.

- [ ] **Step 5: Commit**

```bash
git add src/bnf/bnf.zig src/lib.zig
git commit -m "feat(bnf): ISO/SQL-standard BNF notation parser

Parses the angle-bracket BNF dialect used by the ISO/IEC 39075 GQL
digital artifact: <name> ::= productions, | alternation, [ ] optional,
{ } grouping, postfix ... repetition, !! implementation-defined
markers, and single-character terminal productions.

Co-Authored-By: Claude Fable 5 <noreply@anthropic.com>"
```

### Task A2: Grammar validation & analysis (`validate`, `keywords`, `merge`)

**Files:**
- Modify: `/home/benji/src/devnw/zig/ebnf/src/bnf/bnf.zig`

**Interfaces:**
- Produces (on `Grammar`):
  - `pub fn validate(self: *const Grammar, gpa: std.mem.Allocator) ValidateError!void` — `ValidateError = error{ UndefinedNonterminal, OutOfMemory }`; on failure sets nothing but the caller can call `undefinedNames` (see below). To keep it simple: `pub fn undefinedNonterminals(self: *const Grammar, gpa: std.mem.Allocator) ![]const []const u8` returns names referenced but not defined (caller frees slice; names point into grammar arena); `validate` returns `error.UndefinedNonterminal` iff that list is non-empty.
  - `pub fn keywords(self: *const Grammar, gpa: std.mem.Allocator) !std.StringArrayHashMapUnmanaged(void)` — every `.keyword` terminal in every rule body (caller deinits map with same gpa; keys point into grammar arena).
  - `pub fn mergeFrom(self: *Grammar, gpa: std.mem.Allocator, other: *const Grammar) !void` — copies every rule of `other` into `self` (deep-copied into self's arena), **overwriting** rules with the same name (extension grammars may redefine a production). Implement a private `fn deepCopy(a: std.mem.Allocator, n: *const Node) !*Node`.

- [ ] **Step 1: Write failing tests** (append to `src/bnf/bnf.zig`):

```zig
test "bnf: undefined nonterminal detected" {
    const src =
        \\<a> ::=
        \\    <missing> X
    ;
    var g = try parse(std.testing.allocator, src);
    defer g.deinit();
    try std.testing.expectError(error.UndefinedNonterminal, g.validate(std.testing.allocator));
    const undef = try g.undefinedNonterminals(std.testing.allocator);
    defer std.testing.allocator.free(undef);
    try std.testing.expectEqual(@as(usize, 1), undef.len);
    try std.testing.expectEqualStrings("missing", undef[0]);
}

test "bnf: keywords collects all CAPS terminals once" {
    const src =
        \\<a> ::=
        \\    START TRANSACTION [ READ { ONLY | WRITE } ]
        \\
        \\<b> ::=
        \\    COMMIT
        \\  | START
    ;
    var g = try parse(std.testing.allocator, src);
    defer g.deinit();
    var kw = try g.keywords(std.testing.allocator);
    defer kw.deinit(std.testing.allocator);
    try std.testing.expectEqual(@as(usize, 6), kw.count());
    try std.testing.expect(kw.contains("TRANSACTION"));
    try std.testing.expect(kw.contains("ONLY"));
}

test "bnf: mergeFrom adds and overrides rules" {
    const base_src =
        \\<a> ::=
        \\    X
        \\
        \\<b> ::=
        \\    Y
    ;
    const ext_src =
        \\<b> ::=
        \\    Y
        \\  | Z <c>
        \\
        \\<c> ::=
        \\    W
    ;
    var base = try parse(std.testing.allocator, base_src);
    defer base.deinit();
    var ext = try parse(std.testing.allocator, ext_src);
    defer ext.deinit();
    try base.mergeFrom(std.testing.allocator, &ext);
    ext.deinit();
    ext = try parse(std.testing.allocator, ext_src); // prove deep copy: base survives ext death
    try std.testing.expectEqual(@as(usize, 3), base.ruleCount());
    try std.testing.expect(base.find("b").?.* == .choice);
    try base.validate(std.testing.allocator);
}
```

- [ ] **Step 2: Run to verify failure**

Run: `zig build test --summary all` — Expected: compile errors for missing `validate`/`keywords`/`mergeFrom`.

- [ ] **Step 3: Implement.** Walk helper + the three methods on `Grammar`:

```zig
fn walk(n: *const Node, ctx: anytype, comptime f: fn (@TypeOf(ctx), *const Node) std.mem.Allocator.Error!void) !void {
    try f(ctx, n);
    switch (n.*) {
        .seq, .choice => |kids| for (kids) |k| try walk(k, ctx, f),
        .opt, .group, .rep => |k| try walk(k, ctx, f),
        else => {},
    }
}
```

`undefinedNonterminals`: iterate `rules.values()`, walk collecting `.nonterm` names into a `StringArrayHashMapUnmanaged(void)`, then filter out defined names; return remaining keys as an owned slice. `validate`: call it, free, return error if non-empty. `keywords`: same walk collecting `.keyword`. `mergeFrom`: for each rule in `other.rules`, `deepCopy` the node into `self.arena.allocator()`, dupe the name, and `put` (overwriting). `deepCopy` switches on tag and recursively copies children/strings.

- [ ] **Step 4: Run tests, verify pass:** `zig build test --summary all`

- [ ] **Step 5: Commit**

```bash
git add src/bnf/bnf.zig
git commit -m "feat(bnf): grammar validation, keyword extraction, and merge

Co-Authored-By: Claude Fable 5 <noreply@anthropic.com>"
```

### Task A3: Sentence generator (`src/bnf/gen.zig`)

**Files:**
- Create: `/home/benji/src/devnw/zig/ebnf/src/bnf/gen.zig`
- Modify: `/home/benji/src/devnw/zig/ebnf/src/bnf/bnf.zig` (add `pub const gen = @import("gen.zig");` and `test { _ = gen; }`)

**Interfaces:**
- Consumes: `bnf.Grammar`, `bnf.Node` from A1/A2.
- Produces:
  - `pub const ChoiceSource = union(enum) { bytes: struct { data: []const u8, idx: usize = 0 }, prng: *std.Random.DefaultPrng }` with `pub fn next(self: *ChoiceSource, n: u32) u32` returning a value in `[0, n)`; the `bytes` variant consumes one byte per call (`byte % n`) and returns 0 forever once exhausted (guaranteeing termination toward minimal derivations).
  - `pub const GenOptions = struct { start: []const u8, max_depth: u32 = 64, max_len: usize = 8192, overrides: ?*const Overrides = null }`
  - `pub const Overrides = std.StringArrayHashMapUnmanaged([]const []const u8)` — rule name → pool of replacement token strings; when the generator reaches an overridden rule it emits one pool entry (chosen via ChoiceSource) and does not descend.
  - `pub fn generate(gpa: std.mem.Allocator, g: *const bnf.Grammar, opts: GenOptions, cs: *ChoiceSource) GenError![]u8` — `GenError = error{ UnknownRule, NoFiniteDerivation, OutOfMemory }`. Output tokens are joined with single spaces. `impl_defined` nodes emit nothing. Once output length exceeds `max_len` or depth exceeds `max_depth`, all subsequent decisions take the minimal path (shortest alternative, skip optionals, single repetition).
  - `pub fn minCost(g: *const bnf.Grammar, gpa: std.mem.Allocator) !std.StringArrayHashMapUnmanaged(u32)` — fixpoint minimal-derivation cost per rule (terminals cost 1, `impl_defined` cost 0, unreachable/infinite = `std.math.maxInt(u32)`); `generate` computes this once internally and returns `error.NoFiniteDerivation` if the start rule has infinite cost.

- [ ] **Step 1: Write failing tests** in `src/bnf/gen.zig`:

```zig
const std = @import("std");
const bnf = @import("bnf.zig");

test "gen: minimal derivation when choices exhausted" {
    const src =
        \\<s> ::=
        \\    BEGIN <body> END
        \\
        \\<body> ::=
        \\    NOP
        \\  | <body> NOP
    ;
    var g = try bnf.parse(std.testing.allocator, src);
    defer g.deinit();
    var cs = ChoiceSource{ .bytes = .{ .data = &.{} } };
    const out = try generate(std.testing.allocator, &g, .{ .start = "s" }, &cs);
    defer std.testing.allocator.free(out);
    try std.testing.expectEqualStrings("BEGIN NOP END", out);
}

test "gen: byte stream drives alternation, optional, repetition" {
    const src =
        \\<s> ::=
        \\    { A | B } [ C ] D...
    ;
    var g = try bnf.parse(std.testing.allocator, src);
    defer g.deinit();
    // choice idx 1 => B; optional taken => C; rep: 1 extra then stop
    var cs = ChoiceSource{ .bytes = .{ .data = &.{ 1, 1, 1, 0 } } };
    const out = try generate(std.testing.allocator, &g, .{ .start = "s" }, &cs);
    defer std.testing.allocator.free(out);
    try std.testing.expectEqualStrings("B C D D", out);
}

test "gen: overrides stop descent" {
    const src =
        \\<s> ::=
        \\    SET <identifier>
        \\
        \\<identifier> ::=
        \\    <letter>...
        \\
        \\<letter> ::=
        \\    A
    ;
    var g = try bnf.parse(std.testing.allocator, src);
    defer g.deinit();
    var ov = Overrides{};
    defer ov.deinit(std.testing.allocator);
    try ov.put(std.testing.allocator, "identifier", &.{ "foo", "bar" });
    var cs = ChoiceSource{ .bytes = .{ .data = &.{1} } };
    const out = try generate(std.testing.allocator, &g, .{ .start = "s", .overrides = &ov }, &cs);
    defer std.testing.allocator.free(out);
    try std.testing.expectEqualStrings("SET bar", out);
}

test "gen: unknown rule and infinite grammar errors" {
    const src =
        \\<loop> ::=
        \\    <loop> X
    ;
    var g = try bnf.parse(std.testing.allocator, src);
    defer g.deinit();
    var cs = ChoiceSource{ .bytes = .{ .data = &.{} } };
    try std.testing.expectError(error.UnknownRule, generate(std.testing.allocator, &g, .{ .start = "nope" }, &cs));
    try std.testing.expectError(error.NoFiniteDerivation, generate(std.testing.allocator, &g, .{ .start = "loop" }, &cs));
}

test "gen: char terminals emitted, impl_defined silent" {
    const src =
        \\<s> ::=
        \\    A <comma> B <weird>
        \\
        \\<comma> ::=
        \\    ,
        \\
        \\<weird> ::=
        \\    !! See the Syntax Rules.
    ;
    var g = try bnf.parse(std.testing.allocator, src);
    defer g.deinit();
    var cs = ChoiceSource{ .bytes = .{ .data = &.{} } };
    const out = try generate(std.testing.allocator, &g, .{ .start = "s" }, &cs);
    defer std.testing.allocator.free(out);
    try std.testing.expectEqualStrings("A , B", out);
}
```

- [ ] **Step 2: Run to verify failure:** `zig build test --summary all` — compile errors expected.

- [ ] **Step 3: Implement generator.** Core shape:

```zig
pub const ChoiceSource = union(enum) {
    bytes: struct { data: []const u8, idx: usize = 0 },
    prng: *std.Random.DefaultPrng,

    pub fn next(self: *ChoiceSource, n: u32) u32 {
        if (n <= 1) return 0;
        switch (self.*) {
            .bytes => |*b| {
                if (b.idx >= b.data.len) return 0;
                const v = b.data[b.idx];
                b.idx += 1;
                return v % n;
            },
            .prng => |p| return p.random().uintLessThan(u32, n),
        }
    }
};

pub const Overrides = std.StringArrayHashMapUnmanaged([]const []const u8);
pub const GenOptions = struct {
    start: []const u8,
    max_depth: u32 = 64,
    max_len: usize = 8192,
    overrides: ?*const Overrides = null,
};
pub const GenError = error{ UnknownRule, NoFiniteDerivation, OutOfMemory };
```

`minCost`: iterate all rules repeatedly until no change (cost of node: keyword/char=1, impl_defined=0, nonterm=cost[rule] (maxInt if unknown yet — treat unknown *references* as cost 1, they will be caught by validate), seq=saturating sum, choice=min, opt/group: group=child, opt=0, rep=child). Saturating arithmetic via `std.math.add` with maxInt clamp.

`generate`: internal `Gen` struct holding `out: std.ArrayListUnmanaged(u8)`, `depth: u32`, cost map, opts, cs. `emitToken` appends `' '` separator if out non-empty (exception: none — always space-join). `genRule(name)`: overrides check first (pick pool entry via `cs.next(pool.len)`); else find node (`error.UnknownRule` only for the start rule — undefined refs inside grammar emit nothing but this shouldn't happen on validated grammars; simplest: return `error.UnknownRule` there too, callers validate first). `genNode(n)`: 
- `keyword` → emitToken(kw); `char` → emitToken(&[1]u8{c}) (skip if `c == ' '`)
- `nonterm` → depth+1, genRule, depth-1
- `seq`/`group` → children in order
- `choice` → if budget exceeded (`depth > max_depth or out.items.len > max_len`) pick min-cost alternative index, else `cs.next(len)`
- `opt` → budget exceeded ? skip : (cs.next(2) == 1 → descend)
- `rep` → generate child once, then while (!budget exceeded and cs.next(2) == 1) generate again
- `impl_defined` → nothing

- [ ] **Step 4: Run tests, verify pass:** `zig build test --summary all`

- [ ] **Step 5: Commit**

```bash
git add src/bnf/gen.zig src/bnf/bnf.zig
git commit -m "feat(bnf): choice-stream-driven sentence generator

Generates random sentences from a BNF grammar. Decisions are drawn
from a ChoiceSource (fuzz byte stream or PRNG); when the stream is
exhausted or depth/length budgets are hit, generation collapses to
the minimal derivation, guaranteeing termination.

Co-Authored-By: Claude Fable 5 <noreply@anthropic.com>"
```

### Task A4: End-to-end test against the real ISO artifact + release v0.2.0

**Files:**
- Create: `/home/benji/src/devnw/zig/ebnf/testdata/ISO_IEC_39075.bnf.txt` (copy of the downloaded artifact)
- Modify: `/home/benji/src/devnw/zig/ebnf/src/bnf/bnf.zig` (add e2e test), `/home/benji/src/devnw/zig/ebnf/build.zig.zon` (version bump)

**Interfaces:**
- Consumes: everything from A1–A3.
- Produces: git tag `v0.2.0` on gitlab.com/devnw/zig/ebnf that Part B depends on.

- [ ] **Step 1: Vendor the artifact**

```bash
cp /tmp/claude-1000/-home-benji-src-gl-gitlab-com-devnw-zig-gql/481071fd-d7be-48a5-b08c-67414999f7f3/scratchpad/gql.bnf.txt \
   /home/benji/src/devnw/zig/ebnf/testdata/ISO_IEC_39075.bnf.txt
```

(If the scratchpad copy is gone, re-download: `curl -fsSL 'https://standards.iso.org/iso-iec/39075/ed-1/en/ISO_IEC_39075(en).bnf.txt' -o testdata/ISO_IEC_39075.bnf.txt`.)

- [ ] **Step 2: Add e2e test** (in `bnf.zig`; use `@embedFile` via a module path — simplest is `std.fs.cwd()` read, but tests must be cwd-independent, so add the file as an anonymous import): In `build.zig`, on the lib test module add:

```zig
lib_tests_module.addAnonymousImport("iso_gql_bnf", .{ .root_source_file = b.path("testdata/ISO_IEC_39075.bnf.txt") });
```

(match the actual variable names in `build.zig` — the module passed to `b.addTest`). Then the test:

```zig
test "bnf: parses the full ISO/IEC 39075 GQL artifact" {
    const src = @embedFile("iso_gql_bnf");
    var g = try parse(std.testing.allocator, src);
    defer g.deinit();
    try std.testing.expect(g.ruleCount() >= 800);
    try g.validate(std.testing.allocator);
    var kw = try g.keywords(std.testing.allocator);
    defer kw.deinit(std.testing.allocator);
    try std.testing.expect(kw.count() >= 300);
    try std.testing.expect(g.find("GQL-program") != null);
    // deterministic generation from the real grammar must terminate
    var prng = std.Random.DefaultPrng.init(42);
    var cs = gen.ChoiceSource{ .prng = &prng };
    const out = try gen.generate(std.testing.allocator, &g, .{ .start = "GQL-program", .max_depth = 40 }, &cs);
    defer std.testing.allocator.free(out);
    try std.testing.expect(out.len > 0);
}
```

Note: if `validate` fails on the real artifact, print the undefined names (temporarily) and handle legitimately-external references by adding them to a small allowlist parameter: change `validate` to `pub fn validate(self, gpa, allow: []const []const u8)`. Only do this if the artifact actually contains dangling references; otherwise keep the simple signature.

- [ ] **Step 3: Run tests, verify pass:** `zig build test --summary all`. If the parser trips on any construct in the real file, fix the parser (this is the point of the e2e test) and keep the unit tests green.

- [ ] **Step 4: Bump version, update README**

In `build.zig.zon`: `.version = "0.2.0"`. Add `testdata` to `.paths` if tests embed it (required — `@embedFile` of a file outside `.paths` breaks consumers running tests; module consumers don't run our tests, but include it anyway for correctness). Add a short "ISO BNF module" section to `README.md` documenting `bnf.parse`, `Grammar.validate/keywords/mergeFrom`, and `bnf.gen.generate`.

- [ ] **Step 5: Commit, tag, push**

```bash
git add -A
git commit -m "feat(bnf): e2e test against ISO/IEC 39075 artifact; release v0.2.0

Co-Authored-By: Claude Fable 5 <noreply@anthropic.com>"
git tag v0.2.0
git push -u origin feat/iso-bnf --tags
```

Note: the tag must be pushed for Part B's `zig fetch` to resolve. Do not merge to main in this task; the branch + tag are sufficient for the dependency URL (`?ref=v0.2.0`).

---

# Part B — gql repo (`/home/benji/src/gl/gitlab.com/devnw/zig/gql`)

### Task B1: Vendor grammars + Makefile fetch targets

**Files:**
- Create: `grammar/ISO_IEC_39075.bnf.txt` (vendored artifact), `grammar/README.md`
- Modify: `Makefile`

**Interfaces:**
- Produces: `make grammar-fetch` (refresh vendored copy from ISO), `make grammar-check-upstream` (fail if upstream drifted from vendored copy). Paths consumed by B2+: `grammar/ISO_IEC_39075.bnf.txt`, `grammar/geode.bnf` (created in B3).

- [ ] **Step 1: Create branch and vendor the file**

```bash
cd /home/benji/src/gl/gitlab.com/devnw/zig/gql && git checkout -b feat/grammar-verification
mkdir -p grammar
cp /tmp/claude-1000/-home-benji-src-gl-gitlab-com-devnw-zig-gql/481071fd-d7be-48a5-b08c-67414999f7f3/scratchpad/gql.bnf.txt grammar/ISO_IEC_39075.bnf.txt
```

- [ ] **Step 2: Add Makefile targets** (follow the existing target/help-comment style in the Makefile; place near `check`):

```make
GRAMMAR_URL := https://standards.iso.org/iso-iec/39075/ed-1/en/ISO_IEC_39075(en).bnf.txt
GRAMMAR_FILE := grammar/ISO_IEC_39075.bnf.txt

grammar-fetch: ## Download the ISO/IEC 39075 BNF grammar artifact into grammar/
	curl -fsSL '$(GRAMMAR_URL)' -o $(GRAMMAR_FILE)
	@echo "fetched $$(wc -l < $(GRAMMAR_FILE)) lines into $(GRAMMAR_FILE)"

grammar-check-upstream: ## Verify the vendored ISO grammar matches the upstream artifact
	@tmp=$$(mktemp); curl -fsSL '$(GRAMMAR_URL)' -o $$tmp && \
	  diff -u $(GRAMMAR_FILE) $$tmp && echo "vendored grammar matches upstream" ; \
	  rc=$$?; rm -f $$tmp; exit $$rc
```

(Adapt `##` help style to whatever the existing Makefile's `help` target parses.)

- [ ] **Step 3: Write `grammar/README.md`** explaining: provenance (ISO digital artifact URL, permitted use note quoted from the file header), that the file is vendored and never hand-edited, `make grammar-fetch` / `grammar-check-upstream`, and that `geode.bnf` is the supplementary extension grammar in the same notation.

- [ ] **Step 4: Verify:** `make grammar-check-upstream` — Expected: "vendored grammar matches upstream", exit 0. `make help` still works.

- [ ] **Step 5: Commit**

```bash
git add grammar Makefile
git commit -m "feat(grammar): vendor ISO/IEC 39075 BNF artifact + fetch/drift make targets

Co-Authored-By: Claude Fable 5 <noreply@anthropic.com>"
```

### Task B2: ebnf dependency + grammar smoke test

**Files:**
- Modify: `build.zig.zon` (add dep), `build.zig` (test module wiring)
- Create: `tests/grammar_test.zig`

**Interfaces:**
- Consumes: `ebnf` package v0.2.0 (`bnf.parse`, `Grammar.validate/keywords`, `bnf.gen`).
- Produces: build-graph pattern for importing `ebnf` + embedding grammar files, reused by B3–B6. Test step `test-grammar` (`zig build test-grammar`).

- [ ] **Step 1: Add dependency**

```bash
zig fetch --save=ebnf 'git+https://gitlab.com/devnw/zig/ebnf.git?ref=v0.2.0'
```

Then edit `build.zig.zon` to mark it lazy (matching the `otel` pattern): add `.lazy = true` to the `.ebnf` entry.

- [ ] **Step 2: Write failing smoke test** `tests/grammar_test.zig`:

```zig
const std = @import("std");
const ebnf = @import("ebnf");
const iso_src = @embedFile("iso_bnf");

test "iso grammar parses, validates, and exposes expected productions" {
    const a = std.testing.allocator;
    var g = try ebnf.bnf.parse(a, iso_src);
    defer g.deinit();
    try std.testing.expect(g.ruleCount() >= 800);
    try g.validate(a);
    inline for (.{ "GQL-program", "match statement", "reserved word", "insert statement" }) |name| {
        try std.testing.expect(g.find(name) != null);
    }
}
```

- [ ] **Step 3: Wire into build.zig.** Following the existing style (see how `test` and `test-integration` steps are built), add a `test-grammar` step whose module imports `ebnf` (via `b.lazyDependency("ebnf", ...)`) and embeds the grammar files:

```zig
const grammar_step = b.step("test-grammar", "Run grammar verification tests");
if (b.lazyDependency("ebnf", .{ .target = target, .optimize = optimize })) |ebnf_dep| {
    const gt = b.addTest(.{
        .root_module = b.createModule(.{
            .root_source_file = b.path("tests/grammar_test.zig"),
            .target = target,
            .optimize = optimize,
        }),
    });
    gt.root_module.addImport("ebnf", ebnf_dep.module("ebnf"));
    gt.root_module.addImport("gql", mod); // the existing gql module variable
    gt.root_module.addAnonymousImport("iso_bnf", .{ .root_source_file = b.path("grammar/ISO_IEC_39075.bnf.txt") });
    gt.root_module.addAnonymousImport("geode_bnf", .{ .root_source_file = b.path("grammar/geode.bnf") });
    grammar_step.dependOn(&b.addRunArtifact(gt).step);
}
```

(`geode.bnf` doesn't exist yet — create a minimal placeholder in B3's task; for THIS task create it as an empty-but-valid file containing a single comment-free production `<geode program> ::=\n    <GQL-program>` so the build graph resolves. Match the actual local variable names in build.zig — read the file first.)

Also add to the Makefile:

```make
test-grammar: ## Run grammar verification tests
	zig build test-grammar --summary all
```

- [ ] **Step 4: Run:** `make test-grammar` — Expected: PASS (1 test).

- [ ] **Step 5: Commit**

```bash
git add build.zig build.zig.zon tests/grammar_test.zig grammar/geode.bnf Makefile
git commit -m "build: add ebnf v0.2.0 dep and test-grammar step with ISO grammar smoke test

Co-Authored-By: Claude Fable 5 <noreply@anthropic.com>"
```

### Task B3: Geode supplementary grammar

**Files:**
- Create/replace: `grammar/geode.bnf`
- Modify: `tests/grammar_test.zig`

**Interfaces:**
- Consumes: `ebnf.bnf` parse/merge/validate; gql parser's actual Geode extensions.
- Produces: `grammar/geode.bnf` in ISO BNF notation; merged-grammar validation test; `<geode GQL-program>` start production used by fuzz/gen (B5/B6).

The extensions implemented in THIS repo (verify each against `src/parser.zig` / `src/token.zig` / `src/language_metadata.zig` before writing the grammar — read the FLE parsing code around the `CreateGraphTypeStatement`/`FieldAnnotation` AST types in `src/ast.zig:602-636` and the parser functions that build them):

1. `@` field annotations in `CREATE GRAPH TYPE` field definitions: `@encrypted(...)`, `@searchable(...)` (token `at` = `src/token.zig:38`).
2. Field definitions with `PRIMARY KEY` / annotation lists (FLE extension).
3. Keywords marked `.geode_extension` in `src/language_metadata.zig` (e.g. `ASSERT`, `SCAN`) and geode vector functions — enumerate them from the metadata file and cover each with a production or note why it is call-syntax-only (function names need no grammar production beyond `<function call>`).
4. `^` power operator (`caret`) if `language_metadata`/parser treats it as an extension.

- [ ] **Step 1: Write failing test** (append to `tests/grammar_test.zig`):

```zig
const geode_src = @embedFile("geode_bnf");

test "geode extension grammar parses and merges cleanly over ISO grammar" {
    const a = std.testing.allocator;
    var iso = try ebnf.bnf.parse(a, iso_src);
    defer iso.deinit();
    var geo = try ebnf.bnf.parse(a, geode_src);
    defer geo.deinit();
    // Extension productions may reference ISO nonterminals, so geode.bnf alone
    // is NOT expected to validate — the merged grammar must.
    try iso.mergeFrom(a, &geo);
    try iso.validate(a);
    try std.testing.expect(iso.find("geode GQL-program") != null);
    try std.testing.expect(iso.find("geode field annotation") != null);
}
```

- [ ] **Step 2: Run to verify failure:** `make test-grammar` — fails (placeholder geode.bnf lacks productions).

- [ ] **Step 3: Author `grammar/geode.bnf`.** Use the ISO notation exactly (it round-trips through the same parser). Skeleton (extend after reading the parser — every production here must correspond to syntax the gql parser actually accepts, cite the parser function in a `!!` note):

```
****************************************************************
Geode extension grammar for ISO/IEC 39075 GQL.
Supplementary productions layered over the ISO artifact; parsed
and merged by tests/grammar_test.zig. Productions may reference
ISO nonterminals and may redefine ISO productions to add
alternatives.
****************************************************************

<geode GQL-program> ::=
    <GQL-program>

<geode field definition> ::=
    <field name> <value type> [ PRIMARY KEY ] [ <geode field annotation>... ]

<geode field annotation> ::=
    <commercial at> <geode annotation name>
        [ <left paren> [ <geode annotation argument list> ] <right paren> ]

<geode annotation name> ::=
    ENCRYPTED
  | SEARCHABLE

<geode annotation argument list> ::=
    <geode annotation argument> [ { <comma> <geode annotation argument> }... ]

<geode annotation argument> ::=
    <identifier>
  | <character string literal>
```

Add productions for every other extension found in step 3's survey (ASSERT/SCAN statements if the parser supports them as statements; vector functions as `<geode function name>` alternatives). Where an extension modifies an ISO production (e.g. field definitions inside `CREATE GRAPH TYPE`), redefine that ISO production in geode.bnf with the original alternatives plus the extension (mergeFrom overwrites).

- [ ] **Step 4: Run:** `make test-grammar` — Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add grammar/geode.bnf tests/grammar_test.zig
git commit -m "feat(grammar): Geode supplementary extension grammar in ISO BNF notation

Co-Authored-By: Claude Fable 5 <noreply@anthropic.com>"
```

### Task B4: Keyword drift verification

**Files:**
- Modify: `tests/grammar_test.zig`, possibly `src/language_metadata.zig` (only to add a `pub` accessor if the keyword table isn't already iterable publicly)
- Create: `grammar/unimplemented_iso_keywords.txt` (ratchet file), embedded as `unimplemented_kw`  (add `addAnonymousImport` in build.zig)

**Interfaces:**
- Consumes: `src/language_metadata.zig` keyword table with `Compliance` info (read the file; expose `pub` iteration if needed), `Grammar.keywords`, ISO + geode grammars.
- Produces: three drift invariants enforced by `zig build test-grammar`:
  1. Every keyword the metadata marks as ISO-compliant appears in the ISO grammar's keyword set.
  2. Every keyword marked `.geode_extension` does NOT appear in the ISO grammar, and DOES appear in `grammar/geode.bnf`'s keyword set.
  3. The set of ISO grammar keywords **not** known to the implementation exactly equals the sorted contents of `grammar/unimplemented_iso_keywords.txt` (one keyword per line). Adding parser support without shrinking the file — or losing support — fails the test with a diff-style message.

- [ ] **Step 1: Read `src/language_metadata.zig`** and identify the canonical keyword table and compliance accessor (explorer notes: `Compliance` enum at ~line 67, `isIsoKeyword` helpers, `getKeywordMetadata` in token.zig). If there is no public way to iterate all keywords with their compliance, add one:

```zig
/// All keywords with metadata, for grammar-drift verification.
pub fn allKeywords() []const KeywordEntry { return &keyword_table; }
```

(using the file's actual table/type names).

- [ ] **Step 2: Write the failing drift test** (append to `tests/grammar_test.zig`; adapt identifier names to the real metadata API):

```zig
const gql = @import("gql");
const unimplemented_src = @embedFile("unimplemented_kw");

test "keyword drift: metadata vs ISO grammar vs geode grammar" {
    const a = std.testing.allocator;
    var iso = try ebnf.bnf.parse(a, iso_src);
    defer iso.deinit();
    var geo = try ebnf.bnf.parse(a, geode_src);
    defer geo.deinit();
    var iso_kw = try iso.keywords(a);
    defer iso_kw.deinit(a);
    var geo_kw = try geo.keywords(a);
    defer geo_kw.deinit(a);

    var impl_kw = std.StringArrayHashMapUnmanaged(void){};
    defer impl_kw.deinit(a);

    var failures: usize = 0;
    for (gql.language_metadata.allKeywords()) |entry| {
        try impl_kw.put(a, entry.name, {});
        switch (entry.compliance) {
            .geode_extension => {
                if (iso_kw.contains(entry.name)) {
                    std.debug.print("DRIFT: '{s}' marked geode_extension but is an ISO keyword\n", .{entry.name});
                    failures += 1;
                }
                if (!geo_kw.contains(entry.name)) {
                    std.debug.print("DRIFT: geode keyword '{s}' missing from grammar/geode.bnf\n", .{entry.name});
                    failures += 1;
                }
            },
            else => { // ISO-compliant tiers
                if (!iso_kw.contains(entry.name)) {
                    std.debug.print("DRIFT: '{s}' marked ISO but absent from ISO grammar\n", .{entry.name});
                    failures += 1;
                }
            },
        }
    }

    // Ratchet: ISO keywords the implementation does not know yet.
    var expected_missing = std.StringArrayHashMapUnmanaged(void){};
    defer expected_missing.deinit(a);
    var lines = std.mem.tokenizeScalar(u8, unimplemented_src, '\n');
    while (lines.next()) |line| {
        const t = std.mem.trim(u8, line, " \t\r");
        if (t.len > 0) try expected_missing.put(a, t, {});
    }
    for (iso_kw.keys()) |kw| {
        const known = impl_kw.contains(kw);
        const listed = expected_missing.contains(kw);
        if (!known and !listed) {
            std.debug.print("DRIFT: ISO keyword '{s}' unimplemented but not in grammar/unimplemented_iso_keywords.txt\n", .{kw});
            failures += 1;
        }
        if (known and listed) {
            std.debug.print("DRIFT: '{s}' is implemented — remove it from grammar/unimplemented_iso_keywords.txt\n", .{kw});
            failures += 1;
        }
    }
    try std.testing.expectEqual(@as(usize, 0), failures);
}
```

Note: metadata keyword casing may be lower/upper — normalize with `std.ascii.upperString` into a stack buffer before comparing if needed (grammar keywords are CAPS).

- [ ] **Step 3: Generate the ratchet file.** Run the test once with an empty `grammar/unimplemented_iso_keywords.txt`; collect every `unimplemented but not listed` keyword from the output into the file (sorted, one per line, with no header). Re-run.

- [ ] **Step 4: Reconcile real drift.** Any OTHER failure category (ISO-marked-but-absent, geode-marked-but-in-ISO) is a genuine metadata bug: fix `src/language_metadata.zig` compliance tags (e.g. if a keyword marked ISO isn't in the standard, retag it; if a geode tag is wrong, fix it) — do not suppress. Document each fix in the commit message. Run `make test` afterward to ensure existing metadata tests still pass.

- [ ] **Step 5: Run:** `make test-grammar && make test` — Expected: both PASS.

- [ ] **Step 6: Commit**

```bash
git add tests/grammar_test.zig grammar/unimplemented_iso_keywords.txt build.zig src/language_metadata.zig
git commit -m "feat(grammar): keyword drift verification with unimplemented-keyword ratchet

Co-Authored-By: Claude Fable 5 <noreply@anthropic.com>"
```

### Task B5: Conformance corpus + generation ratchet

**Files:**
- Create: `tests/corpus/iso/*.gql` (≥15 files), `tests/corpus/geode/*.gql` (≥5 files), `grammar/generation_ratchet.txt`
- Modify: `tests/grammar_test.zig`, `build.zig` (embed ratchet as `gen_ratchet`; corpus read at runtime relative to repo root — the test step always runs from repo root via `zig build`)

**Interfaces:**
- Consumes: `gql.Lexer`/`gql.Parser` (`var lx = gql.Lexer{ .src = src }; var p = gql.Parser{ .lx = &lx, .arena = &arena, .cur = lx.next() }; p.parseProgram()`), `ebnf.bnf.gen`.
- Produces: corpus format + runner; deterministic generation ratchet (seed count / parse-ok count pinned).

Corpus file format: first line is a comment directive `-- expect: ok` or `-- expect: error`; rest is the query. Geode files are parsed with the parser's extension flags enabled (read `src/parser.zig:26-48` for flags like `ts_extensions` and set the ones the geode syntax needs).

- [ ] **Step 1: Write the corpus runner test** (append to `tests/grammar_test.zig`):

```zig
fn parseOne(a: std.mem.Allocator, src: []const u8, geode_mode: bool) !bool {
    var arena = std.heap.ArenaAllocator.init(a);
    defer arena.deinit();
    var lx = gql.Lexer{ .src = src };
    var p = gql.Parser{ .lx = &lx, .arena = &arena, .cur = lx.next() };
    if (geode_mode) {
        // set extension flags per src/parser.zig (e.g. p.ts_extensions = true)
    }
    _ = p.parseProgram() catch return false;
    return true;
}

fn runCorpusDir(a: std.mem.Allocator, dir_path: []const u8, geode_mode: bool) !usize {
    var failures: usize = 0;
    var dir = try std.fs.cwd().openDir(dir_path, .{ .iterate = true });
    defer dir.close();
    var it = dir.iterate();
    var count: usize = 0;
    while (try it.next()) |entry| {
        if (entry.kind != .file or !std.mem.endsWith(u8, entry.name, ".gql")) continue;
        count += 1;
        const src = try dir.readFileAlloc(a, entry.name, 1 << 20);
        defer a.free(src);
        const nl = std.mem.indexOfScalar(u8, src, '\n') orelse src.len;
        const header = src[0..nl];
        const expect_ok = std.mem.indexOf(u8, header, "expect: ok") != null;
        const expect_err = std.mem.indexOf(u8, header, "expect: error") != null;
        if (!expect_ok and !expect_err) {
            std.debug.print("CORPUS: {s}/{s} missing '-- expect: ok|error' header\n", .{ dir_path, entry.name });
            failures += 1;
            continue;
        }
        const ok = try parseOne(a, src[@min(nl + 1, src.len)..], geode_mode);
        if (ok != expect_ok) {
            std.debug.print("CORPUS DRIFT: {s}/{s} expected {s} but parser said {s}\n", .{ dir_path, entry.name, if (expect_ok) "ok" else "error", if (ok) "ok" else "error" });
            failures += 1;
        }
    }
    if (count == 0) {
        std.debug.print("CORPUS: no .gql files found in {s}\n", .{dir_path});
        failures += 1;
    }
    return failures;
}

test "conformance corpus matches recorded expectations" {
    const a = std.testing.allocator;
    var failures = try runCorpusDir(a, "tests/corpus/iso", false);
    failures += try runCorpusDir(a, "tests/corpus/geode", true);
    try std.testing.expectEqual(@as(usize, 0), failures);
}
```

- [ ] **Step 2: Author the corpus.** ISO files covering each major statement family the parser supports (from explorer's inventory: MATCH/RETURN with WHERE/ORDER BY/LIMIT, UNION/INTERSECT/EXCEPT, SESSION SET/RESET/CLOSE, START TRANSACTION/COMMIT/ROLLBACK, INSERT, CREATE/DELETE/MERGE/SET, CALL, UNWIND, FOR, CREATE SCHEMA/GRAPH/GRAPH TYPE, CREATE INDEX/CONSTRAINT, SHOW, EXPLAIN/PROFILE, VALUES) plus at least 3 `expect: error` files (e.g. `MATCH (n` unclosed, `RETURN FROM WHERE`, empty `SESSION SET`). Geode files: CREATE GRAPH TYPE with `@encrypted`/`@searchable` annotations and PRIMARY KEY, and each other extension from B3. Example `tests/corpus/iso/match_basic.gql`:

```
-- expect: ok
MATCH (n:Person)-[e:KNOWS]->(m:Person)
WHERE n.age > 21
RETURN n.name, m.name
ORDER BY n.name
LIMIT 10
```

**Every `expect: ok` file must actually parse** — run the test and for any mismatch, decide honestly: if the syntax is ISO-valid but unsupported, flip the file to `expect: error` and add a note comment on line 2 (`-- unsupported: <reason>` — it still documents the gap); if it should parse, the file has a typo — fix it. Never delete a failing file silently.

- [ ] **Step 3: Add the generation ratchet test** (append):

```zig
const gen_ratchet_src = @embedFile("gen_ratchet");

test "deterministic grammar generation: parse-ok ratchet" {
    const a = std.testing.allocator;
    var iso = try ebnf.bnf.parse(a, iso_src);
    defer iso.deinit();
    var geo = try ebnf.bnf.parse(a, geode_src);
    defer geo.deinit();
    try iso.mergeFrom(a, &geo);

    var overrides = ebnf.bnf.gen.Overrides{};
    defer overrides.deinit(a);
    try putLexicalOverrides(a, &overrides);

    const num_seeds: u64 = 500;
    var ok_count: usize = 0;
    var seed: u64 = 1;
    while (seed <= num_seeds) : (seed += 1) {
        var prng = std.Random.DefaultPrng.init(seed);
        var cs = ebnf.bnf.gen.ChoiceSource{ .prng = &prng };
        const sentence = ebnf.bnf.gen.generate(a, &iso, .{
            .start = "GQL-program",
            .max_depth = 48,
            .overrides = &overrides,
        }, &cs) catch |e| {
            std.debug.print("GEN ERROR seed {d}: {s}\n", .{ seed, @errorName(e) });
            continue;
        };
        defer a.free(sentence);
        if (try parseOne(a, sentence, true)) ok_count += 1;
    }
    const expected = std.fmt.parseInt(usize, std.mem.trim(u8, gen_ratchet_src, " \t\r\n"), 10) catch 0;
    if (ok_count != expected) {
        std.debug.print(
            "GENERATION RATCHET DRIFT: {d}/{d} generated programs parsed (recorded: {d}).\n" ++
                "If this change is intentional, update grammar/generation_ratchet.txt to {d}.\n",
            .{ ok_count, num_seeds, expected, ok_count },
        );
    }
    try std.testing.expectEqual(expected, ok_count);
}
```

`putLexicalOverrides` maps lexical productions to fixed token pools so generated programs are lexically sane. Start with:

```zig
fn putLexicalOverrides(a: std.mem.Allocator, ov: *ebnf.bnf.gen.Overrides) !void {
    const entries = [_]struct { []const u8, []const []const u8 }{
        .{ "regular identifier", &.{ "n", "m", "person", "acct" } },
        .{ "delimited identifier", &.{"\"weird name\""} },
        .{ "character string literal", &.{ "'abc'", "''" } },
        .{ "byte string literal", &.{"X'00ff'"} },
        .{ "unsigned decimal integer", &.{ "0", "7", "42" } },
        .{ "unsigned numeric literal", &.{ "1", "3.14" } },
        .{ "separator", &.{" "} },
        .{ "whitespace", &.{" "} },
        .{ "general parameter reference", &.{"$param"} },
        .{ "substituted parameter reference", &.{"$$param"} },
    };
    for (entries) |e| try ov.put(a, e[0], e[1]);
}
```

Then inspect the ISO grammar for the actual lexical production names (grep `grammar/ISO_IEC_39075.bnf.txt` for `identifier> ::=`, `literal> ::=`, `parameter reference> ::=`) and adjust names/pools so generation bottoms out in valid tokens rather than character-by-character noise.

- [ ] **Step 4: Record the ratchet.** Create `grammar/generation_ratchet.txt` containing `0`, run `make test-grammar`, read the reported `ok_count`, write that number into the file, re-run to green. In build.zig add `gt.root_module.addAnonymousImport("gen_ratchet", .{ .root_source_file = b.path("grammar/generation_ratchet.txt") });`. A low ok-rate is expected (subset parser + random full-ISO sentences); the value being **pinned** is what detects drift.

- [ ] **Step 5: Run:** `make test-grammar && make test` — Expected: PASS.

- [ ] **Step 6: Commit**

```bash
git add tests/corpus tests/grammar_test.zig grammar/generation_ratchet.txt build.zig
git commit -m "feat(grammar): conformance corpus and deterministic generation ratchet

Co-Authored-By: Claude Fable 5 <noreply@anthropic.com>"
```

### Task B6: Grammar-guided fuzzing

**Files:**
- Create: `tests/grammar_fuzz.zig`
- Modify: `build.zig` (add the fuzz test module to the existing `test` step so `zig build test --fuzz` picks it up — mirror how `src` tests are registered), `Makefile`

**Interfaces:**
- Consumes: `ebnf.bnf` + `gql` module (same imports as B2), existing fuzz conventions from `src/parser.zig:6947-6988` (`fuzzParseOne` bounded-allocator pattern).
- Produces: `std.testing.fuzz` target where fuzz bytes drive grammar derivation choices; `make grammar-fuzz` time-boxed run.

- [ ] **Step 1: Write the fuzz test** `tests/grammar_fuzz.zig`:

```zig
const std = @import("std");
const ebnf = @import("ebnf");
const gql = @import("gql");
const iso_src = @embedFile("iso_bnf");
const geode_src = @embedFile("geode_bnf");

var grammar: ?ebnf.bnf.Grammar = null;

fn getGrammar(a: std.mem.Allocator) !*ebnf.bnf.Grammar {
    if (grammar == null) {
        var iso = try ebnf.bnf.parse(a, iso_src);
        errdefer iso.deinit();
        var geo = try ebnf.bnf.parse(a, geode_src);
        defer geo.deinit();
        try iso.mergeFrom(a, &geo);
        grammar = iso;
    }
    return &grammar.?;
}

/// Property: any sentence derived from the ISO+geode grammar must never
/// crash, hang, or leak the lexer/parser. Fuzz bytes are the derivation
/// choice stream, so the coverage-guided fuzzer explores grammar space.
fn fuzzGrammarOne(context: void, input: []const u8) anyerror!void {
    _ = context;
    const g = try getGrammar(std.heap.page_allocator);

    var gen_buf: [1 << 20]u8 = undefined;
    var gen_fba = std.heap.FixedBufferAllocator.init(&gen_buf);
    var cs = ebnf.bnf.gen.ChoiceSource{ .bytes = .{ .data = input } };
    const sentence = ebnf.bnf.gen.generate(gen_fba.allocator(), g, .{
        .start = "GQL-program",
        .max_depth = 64,
        .max_len = 1 << 16,
    }, &cs) catch return; // OOM in generation is not a parser bug

    // Bounded parse arena mirrors src/parser.zig fuzzParseOne hardening.
    var parse_buf: [2 << 20]u8 = undefined;
    var parse_fba = std.heap.FixedBufferAllocator.init(&parse_buf);
    var arena = std.heap.ArenaAllocator.init(parse_fba.allocator());
    defer arena.deinit();
    var lx = gql.Lexer{ .src = sentence };
    var p = gql.Parser{ .lx = &lx, .arena = &arena, .cur = lx.next() };
    _ = p.parseProgram() catch {}; // rejection is fine; crashing is not
}

test "fuzz: grammar-derived programs never crash the lexer/parser" {
    try std.testing.fuzz({}, fuzzGrammarOne, .{});
}
```

Note: check whether the ratchet test's overrides should apply here too — no: fuzzing WITHOUT lexical overrides deliberately exercises the lexer on grammar-derived character soup. If `std.testing.fuzz` signatures differ between 0.15.2 and 0.16.0, match the pattern already used at `src/parser.zig:6986` (it compiles on CI's 0.16.0).

- [ ] **Step 2: Wire into build.** Register `tests/grammar_fuzz.zig` as a test compile added to the existing `test` step (inside the same `b.lazyDependency("ebnf", ...)` block from B2, with the same imports). Add Makefile target:

```make
grammar-fuzz: ## Run grammar-guided fuzzing (time-boxed 60s, rc 124 = clean timeout)
	timeout 60 zig build test --fuzz; rc=$$?; [ $$rc -eq 124 ] && exit 0 || exit $$rc
```

(Match the CI fuzz job's existing timeout convention.)

- [ ] **Step 3: Run smoke:** `zig build test --summary all` (the fuzz test body runs once on empty input in normal mode) then `make grammar-fuzz` — Expected: 60s of fuzzing, no crash, exit 0.

- [ ] **Step 4: Commit**

```bash
git add tests/grammar_fuzz.zig build.zig Makefile
git commit -m "feat(fuzz): grammar-guided fuzzing — fuzz bytes drive BNF derivations

Co-Authored-By: Claude Fable 5 <noreply@anthropic.com>"
```

### Task B7: CI + make ci wiring, docs, final verification

**Files:**
- Modify: `Makefile` (`ci` target), `.gitlab-ci.yml`, `README.md`
- Create: `docs/GRAMMAR_VERIFICATION.md`

**Interfaces:**
- Consumes: everything from B1–B6.
- Produces: `make ci` includes grammar verification; CI job `grammar-verify` in the test stage.

- [ ] **Step 1: Wire `make ci`.** Add `test-grammar` to the existing `ci` target's dependency list (read the Makefile's `ci` target and append consistently). Do NOT add `grammar-check-upstream` to `ci` (network + upstream availability must not gate merges); keep it a manual/scheduled check.

- [ ] **Step 2: Add CI job** to `.gitlab-ci.yml`, cloned from the existing unit-test job's structure (same image/zig install pattern):

```yaml
grammar-verify:
  stage: test
  script:
    - zig build test-grammar --summary all
```

(Adapt to the ci-catalog component conventions actually present in the file — if jobs are defined via components, follow that pattern instead of a raw job.)

- [ ] **Step 3: Write `docs/GRAMMAR_VERIFICATION.md`** covering: architecture diagram (ISO artifact + geode.bnf → ebnf.bnf parser → {keyword drift, corpus, generation ratchet, grammar fuzz}), what each ratchet file means and how to update it legitimately, how to add corpus entries, how `make grammar-fetch`/`grammar-check-upstream` work, and the subset-parser caveat. Link it from README's testing section with 2–3 sentences.

- [ ] **Step 4: Full verification**

Run: `make ci` — Expected: fmt, build, all tests (unit, integration, grammar) PASS.
Run: `make grammar-fuzz` — Expected: clean 60s run.
Run: `zig build test -Doptimize=ReleaseSafe --summary all` — Expected: PASS (matrix compatibility).

- [ ] **Step 5: Commit**

```bash
git add Makefile .gitlab-ci.yml README.md docs/GRAMMAR_VERIFICATION.md
git commit -m "ci(grammar): wire grammar verification into make ci and GitLab CI; docs

Co-Authored-By: Claude Fable 5 <noreply@anthropic.com>"
```

---

## Self-Review Notes

- **Spec coverage:** make target pulling the ISO grammar (B1: `grammar-fetch`); full validation of the implementation against it (B4 keywords, B5 corpus + ratchet); uses and updates `~/src/devnw/zig/ebnf` (A1–A4); e2e verification + fuzzing so there is no drift (B5 ratchets, B6 fuzz, B7 CI); geode supplementary grammar checked with the official one (B3 merge-validate, B4 geode keyword checks, B5 geode corpus). ✔
- **Known judgment points for implementers:** exact `build.zig` variable names (read the file), `language_metadata` API names (read the file), parser extension flags for geode mode (read `src/parser.zig:26-48`), lexical override production names (grep the grammar). These are look-ups against files this plan cites, not design gaps.
- **Type consistency:** `bnf.parse/Grammar.validate/keywords/mergeFrom`, `gen.generate/ChoiceSource/Overrides/GenOptions` used identically in A-tests and B-tasks. `parseOne(a, src, geode_mode)` defined in B5, reused nowhere earlier. ✔
