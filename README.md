> **Moved.** This guard is now `inert` in [appsec-gates](https://github.com/Unskilled0ne/appsec-gates), alongside the other application-security guards and an AST scanner. This repository is archived.

# inert

**Server-Side Template Injection, stopped at the root — render user input as data, never as a template — proven both ways in CI.**

SSTI happens when user input is handed to the template engine as the *template
source* instead of as a *value*: `{{ 7*7 }}` renders `49`, and from arithmetic
an attacker reaches object internals and remote code execution. The fix isn't to
filter payloads — it's to render a trusted, fixed template and pass user input
only as context data, so `{{ 7*7 }}` stays the literal text it is. `inert` shows
the execution **happening**, then shows the data path keeping it inert — on
every push.

```
render_unsafe("{{ 7*7 }}")                         ─► "49"                → SSTI (the risk)
render_unsafe("{{ ().__class__.__mro__ }}")        ─► object internals     → SSTI (the risk)
render_with_data("You said: {{ msg }}", msg=…)     ─► "You said: {{ 7*7 }}" → INERT (literal)
render_sandboxed("{{ ().__class__… }}")            ─► SecurityError         → BLOCKED (mitigation)
render_with_data("Hello {{ name }}", name="Alice") ─► "Hello Alice"         → OK
```

## How it works

[`inert.py`](inert.py):

- **`render_with_data(trusted_template, **ctx)`** — the template is a fixed
  string *you* wrote; user input arrives only as values in `ctx`. A payload in a
  value is never compiled, so it renders as text. This is the real fix.
- **`render_sandboxed(user_template, **ctx)`** — if you genuinely must compile
  user-supplied templates (a theming feature, say), Jinja2's
  `SandboxedEnvironment` blocks access to attributes and internals and raises
  `SecurityError`. A mitigation, not a licence to evaluate untrusted input.
- **`render_unsafe`** — compiles the input as the template, included only to
  demonstrate the SSTI in the tests.

## Run it

Requires Docker.

```bash
bash tests/run_ssti.sh
```

Expected tail:

```
 inert ssti: 7 passed, 0 failed
```

## Layout

```
inert.py            render_with_data (input as values) + render_sandboxed (mitigation) + render_unsafe (the demo)
tests/test_inert.py the two-way proof (execution demonstrated, then inert as data; sandbox blocks escape)
tests/run_ssti.sh   runs it in a pinned Python image
.github/workflows/  CI: the SSTI proof + shellcheck
```

## Limits (what this does and does not prove)

- **SSTI is not XSS.** XSS is about *encoding* user data for the HTML context
  (see the companion `escapement` repo); SSTI is about user data being *compiled
  as code*. Autoescaping does not stop SSTI, and this data-not-template rule does
  not replace output encoding — you need both.
- **The sandbox is a backstop, not a guarantee.** Sandbox escapes have been
  found historically; never compile untrusted templates if you can pass data
  instead, and keep the engine patched. `render_sandboxed` still evaluates
  arithmetic — it limits reach, it does not make eval safe.
- **Other engines, same rule.** Twig, Freemarker, ERB, Handlebars and friends
  each have their own SSTI surface; the fix is identical — user input is a value,
  not a template.
- **`render_unsafe` is a teaching device** that must never ship.

## License

MIT — see [LICENSE](LICENSE).
