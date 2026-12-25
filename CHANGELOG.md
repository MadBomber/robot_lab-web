## [Unreleased]

### Changed

- Requires `phlex` 2.4.2 or newer, which fixes published XSS and memory-exhaustion advisories (GHSA-4859-2mvh-r787, GHSA-6gjg-cqh9-p2xm, GHSA-fxxw-9rf3-3f2w, GHSA-jjpx-qcfc-pqwp).
- Requires `robot_lab` 0.6.3 or newer (adds the `RobotLab::Delegate` tool and binds each tool in a robot's `local_tools` to that robot on every run).

## [0.6.1] - 2026-11-19

### Changed

- **Minimum Ruby raised to 4.0.9.** `required_ruby_version` is now `>= 4.0.9` (was `>= 3.2.0`), and a `.ruby-version` file pins development to 4.0.9.
- **Requires `robot_lab ~> 0.6`** (was `~> 0.3.0`). Verified against robot_lab 0.6.1 and ruby_llm 2.2.3; no code changes were needed.

## [0.2.8] - 2026-09-09

Released in lockstep with `robot_lab` core v0.2.8: this gem now resolves the released core gem from RubyGems instead of the local sibling checkout (local-path development remains available via `BUNDLE_GEMFILE=Gemfile.local`). Also in this release: reek warnings triaged to zero, reek added to the development bundle, and the Rakefile slimmed down to the tasks asgard delegates to.

### Changed
- Use **Falcon** as the application server (replacing Puma). Its async/fiber
  reactor is the right fit for the long-lived SSE streams this console serves —
  fiber-per-connection concurrency, verified with two interleaving streams. The
  `exe` launches a single Falcon reactor; `config.ru` stays server-agnostic.
- Style with **Tailwind CSS** (Play CDN) instead of hand-rolled CSS. The dark
  theme is preserved; styles are Tailwind utilities composed via `@apply` so the
  server-rendered and JS-built message bubbles share one definition.
- Render views as **Phlex components** (replacing Slim) — `Layout`, `Dashboard`,
  `Chat`, `Message`, `ErrorPage` — via `phlex-sinatra`, with inline SVG icons
  from `phlex-icons-hero`. Drops the `slim` dependency.

### Added
- Core (Sinatra-free) surface: `RobotLab::Web::Event` (immutable, role-validated,
  `to_h`/`from_h`), `ActivityLog` (bounded thread-safe ring buffer), `EventSink`
  (thread-local capture), and `Registry` (in-memory robot registry).
- `RobotLab::Web::StreamHook` — taps robot_lab's hook system and turns each
  run/tool/error moment into an `Event` delivered to the current sink.
- `RobotLab::Web.run(robot, message) { |event| ... }` — stream a run's events
  from plain Ruby.
- Token-delta streaming: `RobotLab::Web.run` passes a streaming block to the
  robot, emitting a `:delta` event per RubyLLM content chunk so the reply renders
  token by token. Deltas bypass the `ActivityLog`; the final `:robot` event still
  carries the whole reply. The browser accumulates deltas into a live bubble.
- Opt-in Sinatra app (`require "robot_lab/web/app"`): dashboard, chat page,
  `POST /robots/:name/stream` (Server-Sent Events) and a non-streaming
  `POST /robots/:name/chat` HTMX fallback. CSRF + hashed session secret +
  cookie hardening + production boot guard.
- `robot_lab-web` executable and `config.ru` launcher; `examples/boot.rb`.

## [0.1.0] - 2026-06-20

- Initial release
