# config Specification

## Purpose
`config/` wires the application together outside `app/`: `config/routes.rb` maps URLs to controllers, and `config/settings.yml` declares every admin-configurable `Setting`, each turned into `Setting.<name>`/`Setting.<name>?`/`Setting.<name>=` methods by `Setting.define_setting`. This area is where a new endpoint gets a route and where the switch that gates REST API access is declared and read.

## Requirements

### Requirement: `config/routes.rb` is one flat `Rails.application.routes.draw` block, mixing `resources` and single-endpoint declarations
The system SHALL route requests through a single `Rails.application.routes.draw do ... end` block (`config/routes.rb:20-460`) with no `api_only` mode and no dedicated "API routes" section: OAuth routes first (lines 21-23), root routes (25-26), then feature-by-feature blocks in declaration order (account/auth matches, `resources :webhooks` at line 38, previews, wiki, `resources :issues` at line 238, queries, news, versions, ...), ending in misc utility routes, the Rails health check (`get "up" => "rails/health#show", :as => :rails_health_check`, line 449-451) and plugin route loading (lines 453-458).

Both resourceful (`resources :webhooks, only: [...]`, line 38) and single, non-resourceful endpoint declarations (`get 'account/activation_email', :to => 'account#activation_email', :as => 'activation_email'`, line 36) are established patterns in this file; there is no `mount` call for a Rack app or engine anywhere in it, so a single-controller, non-resourceful endpoint is the existing precedent to follow, not a new pattern.

#### Scenario: A new single-controller endpoint is added
- **WHEN** a route for a new, non-resourceful endpoint is added to `config/routes.rb`
- **THEN** it is declared the same way `account/activation_email` is — a single `get`/`post`/`match` line with `:to => 'controller#action'` — placed among the other top-level, non-resourceful matches rather than invented as a `mount` or a new routing style

### Requirement: `Setting.<name>?` methods are entirely generated from `config/settings.yml`, with no hand-written override
The system SHALL generate `self.<name>`, `self.<name>?` and `self.<name>=` for every entry in `config/settings.yml` via `Setting.define_setting` (`app/models/setting.rb:353-369`), called for each setting by `load_available_settings`. `rest_api_enabled` (`config/settings.yml:342`, `default: 0`, `security_notifications: 1`) is one such entry; `Setting.rest_api_enabled?` returns `self[:rest_api_enabled].to_i > 0` and is not hand-written anywhere in `app/models/setting.rb` or `lib/` — confirmed by grep finding no override.

`Setting.rest_api_enabled?` already gates more than the REST API controllers' auth path (`app/controllers/application_controller.rb:150,313`): it also gates the API-key link in the user sidebar (`app/views/my/_sidebar.html.erb:26`), the OAuth authorized-applications link (`app/views/my/account.html.erb:6`), the admin settings checkbox itself (`app/views/settings/_api.html.erb:4`), the Doorkeeper token strategy (`lib/redmine/preparation.rb:295`), and API-key-related initializer logic (`config/initializers/30-redmine.rb:68,77`). Any new endpoint that is meant to be gated "the same way REST calls are" reads this one existing setting; it does not need, and must not introduce, a separate setting or flag.

#### Scenario: `rest_api_enabled` setting is read as a boolean switch
- **WHEN** any code calls `Setting.rest_api_enabled?`
- **THEN** it returns `true` only when the stored `rest_api_enabled` setting value is a positive integer string (`"1"`), the same generated method every other `Setting.<name>?` call uses — there is no separate code path or override specific to this setting

## Code map
- config/routes.rb: `Rails.application.routes.draw do ... end` (lines 20-460); `resources :webhooks, only: [...]` (line 38); `get 'account/activation_email', :to => 'account#activation_email', ...` (line 36, single-endpoint precedent); `resources :issues do ... end` (line 238); `get "up" => "rails/health#show", :as => :rails_health_check` (lines 449-451); plugin route loading (lines 453-458). No `mount` directive anywhere in the file.
- config/settings.yml: `rest_api_enabled:` entry (line 342, `default: 0`, `security_notifications: 1`).
- app/models/setting.rb: `self.define_setting(name, options={})` (lines 353-369, metaprograms `self.<name>`/`self.<name>?`/`self.<name>=`); `self.load_available_settings` (line 372, calls `define_setting` for every `config/settings.yml` entry).
- Other readers of `rest_api_enabled` outside this area (not changed by this ticket, listed so a later change knows what else depends on the setting): app/controllers/application_controller.rb:150,313; app/views/my/_sidebar.html.erb:26; app/views/my/account.html.erb:6; app/views/settings/_api.html.erb:4; lib/redmine/preparation.rb:295; config/initializers/30-redmine.rb:68,77.
- Entry points: `Setting.define_setting` (app/models/setting.rb:353), `Setting.rest_api_enabled?` (generated, backed by `config/settings.yml:342`).
- Depends on this area: the graph has no "config" area node for `routes.rb` itself (routes are declarative DSL calls, not a named symbol); `rest_api_enabled` resolved as a graph node at `config/settings.yml:1` under the name `rest_api_enabled` (graph's line numbering for YAML keys does not match the file's own line 342 — confirmed by reading the file directly). Grep, not the graph, is what found every `rest_api_enabled` reader listed above, since YAML and ERB view reads of a `Setting.*` call are not edges the graph resolves.

Source: commit bec54f543af08d93b7f977f1b71fee48695cca30
Graph queries: god-nodes areas/config: all results are locale language codes (lt, bg, fa, sq, sr, en, ...), generic and dropped — no relevant hub in this area's graph; explain "rest_api_enabled" --graph /workspace/knowledge/graph/redmine/graph.json: found, config/settings.yml (reported as line 1, not the file's actual line 342 — a YAML-key-node limitation, confirmed by reading the file); affected "rest_api_enabled" --depth 2: no dependents found by the graph (its readers in app/controllers, app/views and lib/ are not resolved as edges to a YAML-defined setting; found instead by `grep -rn "rest_api_enabled" app lib config`, see Code map).
