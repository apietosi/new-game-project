# Cooties Implementation Plan

> **For agentic workers:** REQUIRED: Use superpowers:subagent-driven-development (if subagents available) or superpowers:executing-plans to implement this plan. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a 4-player online top-down elimination game where infection spreads via tagging, stone-outs trigger a real-time RPS popup, and players navigate terrain hazards.

**Architecture:** Game logic lives in two autoloads — `GameManager` (infection state, timers, RPS resolution) and `NetworkManager` (ENet multiplayer, lobby). The world scene holds the TileMap, spawned players, enemies, and HUD. Core gameplay is implemented and tested locally first, then the networking layer is added on top.

**Tech Stack:** Godot 4.6, GDScript, GUT (Godot Unit Testing) addon, Godot High-Level Multiplayer API (ENet)

---

## File Map

```
addons/gut/                          # GUT test framework (downloaded)
tests/
  test_rps.gd                        # RPS logic unit tests
  test_game_manager.gd               # Infection/timer/state tests
autoloads/
  game_manager.gd                    # Infection state, timers, RPS, win condition
  network_manager.gd                 # ENet lobby, peer sync, authoritative resolution
scenes/
  world.tscn                         # Main game: TileMap + spawner + HUD
  lobby.tscn                         # Host/join UI
  rps_popup.tscn                     # Duck/Jump/Stand popup (3s countdown)
  bug.tscn                           # Bug fly-out animation node
  hud.tscn                           # Timer, player count, minimap
  minimap.tscn                       # Radar blip display
  enemy_walking.tscn                 # Walking hazard
  enemy_swimming.tscn                # Swimming hazard
  enemy_flying.tscn                  # Flying hazard
scripts/
  world.gd                           # World scene controller
  minimap_canvas.gd                  # Node2D drawing script for minimap blips (child of Minimap CanvasLayer)
  enemy.gd                           # Base enemy: patrol + chase AI (walking + swimming enemies)
  enemy_flying.gd                    # Flying enemy movement (separate from enemy.gd — no TileMap physics)
  lobby.gd                           # Lobby UI logic
  rps_popup.gd                       # RPS UI + countdown + input capture
  bug.gd                             # Tween-based bug flight
  hud.gd                             # HUD display (timer, count)
  minimap.gd                         # Anonymous blip renderer
  enemy.gd                           # Base enemy (shared AI: patrol + hazard)
player.gd                            # Player movement, state, animations (modify existing)
project.godot                        # Update: autoloads, main scene → lobby.tscn
```

---

## Chunk 1: Project Foundation + Player Movement

### Task 1: Install GUT and set up folder structure

**Files:**
- Download: `addons/gut/` (GUT addon)
- Create: `tests/` directory
- Modify: `project.godot`

- [ ] **Step 1: Download GUT addon**

In Godot: AssetLib → search "GUT" → install GUT v9.x. Or manually:
```bash
cd /Users/anthonypietosi/new-game-project
git clone --depth 1 https://github.com/bitwes/Gut.git /tmp/gut-clone
cp -r /tmp/gut-clone/addons/gut addons/gut
mkdir -p tests
```

- [ ] **Step 2: Enable GUT in project**

In Godot: Project → Project Settings → Plugins → GUT → Enable.
Or add to `project.godot` under `[editor_plugins]`:
```
enabled=PackedStringArray("res://addons/gut/plugin.cfg")
```

- [ ] **Step 3: Create folder structure**

```bash
mkdir -p autoloads scenes scripts tests
```

- [ ] **Step 4: Commit**

```bash
git add addons/ tests/ autoloads/ scenes/ scripts/ project.godot
git commit -m "chore: set up project structure and GUT addon"
```

---

### Task 2: Rewrite player movement

**Files:**
- Modify: `player.gd`
- Modify: `player.tscn` (change root from Area2D → CharacterBody2D)

- [ ] **Step 1: Change player root node type**

In Godot editor: open `player.tscn`, right-click root node → Change Type → `CharacterBody2D`. Add a child `Camera2D` node. Keep `AnimatedSprite2D` and `CollisionShape2D` as children.

- [ ] **Step 2: Write failing test**

Create `tests/test_player_movement.gd`:
```gdscript
extends GutTest

var player_scene = preload("res://player.tscn")
var player

func before_each():
    player = player_scene.instantiate()
    add_child_autofree(player)

func test_player_has_speed_constant():
    assert_true("SPEED" in player, "Player should have SPEED constant")

func test_player_initial_state_is_healthy():
    assert_eq(player.state, player.State.HEALTHY)
```

- [ ] **Step 3: Run test — expect FAIL**

In Godot: GUT panel → Run → `tests/test_player_movement.gd`
Expected: FAIL ("State not defined" or similar)

- [ ] **Step 4: Implement player.gd**

Replace `player.gd` with:
```gdscript
extends CharacterBody2D

enum State { HEALTHY, INFECTED, STONE }

const SPEED = 200.0
const INFECTED_SPEED = 240.0
const WATER_SPEED_MULT = 0.5

var state: State = State.HEALTHY
var infection_timer: float = 0.0
var peer_id: int = 0

@onready var sprite: AnimatedSprite2D = $AnimatedSprite2D
@onready var camera: Camera2D = $Camera2D

func _physics_process(delta: float) -> void:
    if state == State.STONE:
        return
    if not is_multiplayer_authority():
        return
    _handle_movement(delta)
    _update_animation()

func _handle_movement(delta: float) -> void:
    var dir = Input.get_vector("ui_left", "ui_right", "ui_up", "ui_down")
    var speed = INFECTED_SPEED if state == State.INFECTED else SPEED
    velocity = dir * speed
    move_and_slide()

func _update_animation() -> void:
    if velocity.length() > 10:
        sprite.play("walk")
        sprite.flip_h = velocity.x < 0
    else:
        sprite.play("up")

func set_state(new_state: State) -> void:
    state = new_state
    if new_state == State.STONE:
        sprite.modulate = Color(0.6, 0.6, 0.7)
        set_physics_process(false)
    elif new_state == State.INFECTED:
        sprite.modulate = Color(1.2, 0.7, 1.2)
    else:
        sprite.modulate = Color.WHITE
```

- [ ] **Step 5: Run test — expect PASS**

GUT panel → Run → `tests/test_player_movement.gd`
Expected: PASS

- [ ] **Step 6: Commit**

```bash
git add player.gd player.tscn tests/test_player_movement.gd
git commit -m "feat: player movement with state machine (CharacterBody2D)"
```

---

### Task 3: World scene with TileMap

**Files:**
- Create: `scenes/world.tscn`
- Create: `scripts/world.gd`

- [ ] **Step 1: Create world scene in editor**

In Godot editor:
1. Scene → New Scene → root type `Node2D`, rename to `World`
2. Add child `TileMap` node (name: `TileMap`)
3. Add child `Node2D` (name: `Players`) — player spawning container
4. Attach script `scripts/world.gd`
5. Save as `scenes/world.tscn`

- [ ] **Step 2: Set up TileMap terrain tiles**

In the TileMap inspector:
- Tile Set: create new TileSet, tile size 64×64
- Add 3 source images (use placeholder colored squares for now):
  - Green tile = land
  - Blue tile = water
  - Brown tile = canopy/elevated
- Draw a map: open land center, water patches around edges, canopy in corners

- [ ] **Step 3: Create world.gd**

```gdscript
extends Node2D

@onready var players_node: Node2D = $Players
@onready var tilemap: TileMap = $TileMap

const PLAYER_SCENE = preload("res://player.tscn")

# Spawn positions for 4 players (adjust to match map layout)
const SPAWN_POINTS = [
    Vector2(200, 200),
    Vector2(800, 200),
    Vector2(200, 600),
    Vector2(800, 600),
]

func spawn_player(peer_id: int, spawn_index: int) -> CharacterBody2D:
    var player = PLAYER_SCENE.instantiate()
    player.name = str(peer_id)
    player.peer_id = peer_id
    player.position = SPAWN_POINTS[spawn_index % 4]
    player.set_multiplayer_authority(peer_id)
    players_node.add_child(player)
    return player

func get_all_players() -> Array:
    return players_node.get_children()
```

- [ ] **Step 4: Update project.godot main scene**

Project Settings → Application → Run → Main Scene → `res://scenes/world.tscn`

- [ ] **Step 5: Run game locally and verify player moves**

Press F5. Player should spawn at position (200,200) and move with arrow keys.

- [ ] **Step 6: Commit**

```bash
git add scenes/world.tscn scripts/world.gd project.godot
git commit -m "feat: world scene with TileMap and player spawning"
```

---

## Chunk 2: Infection System (Game Manager)

### Task 4: RPS logic (pure, testable)

**Files:**
- Create: `autoloads/game_manager.gd` (RPS resolution only for now)
- Create: `tests/test_rps.gd`

- [ ] **Step 1: Write failing RPS tests**

Create `tests/test_rps.gd`:
```gdscript
extends GutTest

var GM

func before_each():
    GM = load("res://autoloads/game_manager.gd").new()
    add_child_autofree(GM)

func test_jump_beats_duck():
    # {peer_id: [choice, timestamp]}
    var inputs = {1: ["jump", 1.0], 2: ["duck", 1.1]}
    assert_eq(GM.resolve_rps(inputs), 2, "Duck should lose to jump")

func test_duck_beats_stand():
    var inputs = {1: ["duck", 1.0], 2: ["stand", 1.1]}
    assert_eq(GM.resolve_rps(inputs), 2, "Stand should lose to duck")

func test_stand_beats_jump():
    var inputs = {1: ["stand", 1.0], 2: ["jump", 1.1]}
    assert_eq(GM.resolve_rps(inputs), 2, "Jump should lose to stand")

func test_tie_slowest_loses():
    # Both pick duck — peer 2 was slower (higher timestamp)
    var inputs = {1: ["duck", 1.0], 2: ["duck", 1.5]}
    assert_eq(GM.resolve_rps(inputs), 2, "Slowest to input the same losing choice loses")

func test_three_way_all_different_no_overall_winner():
    # A beats B, B beats C, C beats A — should return loser by lowest-wins count
    var inputs = {1: ["jump", 1.0], 2: ["duck", 1.1], 3: ["stand", 1.2]}
    var loser = GM.resolve_rps(inputs)
    assert_true(loser in [1, 2, 3], "Should return a valid peer_id as loser")
```

- [ ] **Step 2: Run tests — expect FAIL**

GUT → Run `tests/test_rps.gd`
Expected: FAIL (game_manager.gd not found)

- [ ] **Step 3: Implement resolve_rps in game_manager.gd**

Create `autoloads/game_manager.gd`:
```gdscript
extends Node

# RPS: what beats what
const BEATS = {"jump": "duck", "duck": "stand", "stand": "jump"}

enum GameState { LOBBY, RPS, PLAYING, GAME_OVER }

var game_state: GameState = GameState.LOBBY
var infected_peer: int = -1
var infection_time_left: float = 0.0
var alive_peers: Array = []
var rps_inputs: Dictionary = {}  # peer_id -> [choice, timestamp]

## Returns the peer_id of the RPS loser given a dict of {peer_id: [choice, timestamp]}
func resolve_rps(inputs: Dictionary) -> int:
    if inputs.size() == 1:
        return inputs.keys()[0]

    # Count losses for each peer
    var loss_count: Dictionary = {}
    var peers = inputs.keys()
    for p in peers:
        loss_count[p] = 0

    for i in range(peers.size()):
        for j in range(peers.size()):
            if i == j:
                continue
            var choice_i = inputs[peers[i]][0]
            var choice_j = inputs[peers[j]][0]
            # peer i loses if peer j's choice beats peer i's choice
            if BEATS[choice_j] == choice_i:
                loss_count[peers[i]] += 1

    # Find max losses
    var max_losses = loss_count.values().max()
    var candidates = peers.filter(func(p): return loss_count[p] == max_losses)

    if candidates.size() == 1:
        return candidates[0]

    # Tiebreak: highest timestamp (slowest) loses
    var slowest = candidates[0]
    for p in candidates:
        if inputs[p][1] > inputs[slowest][1]:
            slowest = p
    return slowest
```

- [ ] **Step 4: Run tests — expect PASS**

GUT → Run `tests/test_rps.gd`
Expected: All PASS

- [ ] **Step 5: Register GameManager as autoload**

Project Settings → AutoLoad → add `res://autoloads/game_manager.gd` as `GameManager`

- [ ] **Step 6: Commit**

```bash
git add autoloads/game_manager.gd tests/test_rps.gd project.godot
git commit -m "feat: RPS resolution logic with tiebreaker"
```

---

### Task 5: Infection state machine + timer

**Files:**
- Modify: `autoloads/game_manager.gd`
- Create: `tests/test_game_manager.gd`

- [ ] **Step 1: Write failing infection tests**

Create `tests/test_game_manager.gd`:
```gdscript
extends GutTest

var GM

func before_each():
    GM = load("res://autoloads/game_manager.gd").new()
    add_child_autofree(GM)
    GM.alive_peers = [1, 2, 3, 4]

func test_start_infection_sets_infected_peer():
    GM.start_infection(2)
    assert_eq(GM.infected_peer, 2)

func test_start_infection_sets_timer():
    GM.start_infection(2)
    assert_eq(GM.infection_time_left, 10.0)

func test_tag_transfers_infection():
    GM.start_infection(1)
    GM.try_tag(1, 2)  # peer 1 tags peer 2
    assert_eq(GM.infected_peer, 2)
    assert_eq(GM.infection_time_left, 10.0)

func test_tag_by_non_infected_does_nothing():
    GM.start_infection(1)
    GM.try_tag(3, 2)  # peer 3 is not infected
    assert_eq(GM.infected_peer, 1)

func test_stone_out_removes_peer():
    GM.start_infection(1)
    GM.stone_out(1)
    assert_false(1 in GM.alive_peers)

func test_stone_out_emits_signal():
    GM.start_infection(1)
    watch_signals(GM)
    GM.stone_out(1)
    assert_signal_emitted(GM, "player_stoned_out")
```

- [ ] **Step 2: Run tests — expect FAIL**

GUT → Run `tests/test_game_manager.gd`
Expected: FAIL (methods not found)

- [ ] **Step 3: Add infection methods to game_manager.gd**

Append to `autoloads/game_manager.gd`:
```gdscript
signal player_stoned_out(peer_id: int)
signal infection_transferred(from_peer: int, to_peer: int)
signal game_over(winner_peer: int)

const INFECTION_DURATION = 10.0

func start_infection(peer_id: int) -> void:
    infected_peer = peer_id
    infection_time_left = INFECTION_DURATION
    game_state = GameState.PLAYING

func try_tag(tagger_peer: int, target_peer: int) -> void:
    if tagger_peer != infected_peer:
        return
    if target_peer not in alive_peers:
        return
    var from = infected_peer
    infected_peer = target_peer
    infection_time_left = INFECTION_DURATION
    infection_transferred.emit(from, target_peer)

func stone_out(peer_id: int) -> void:
    alive_peers.erase(peer_id)
    infected_peer = -1
    player_stoned_out.emit(peer_id)
    if alive_peers.size() == 1:
        game_over.emit(alive_peers[0])

func _process(delta: float) -> void:
    if game_state != GameState.PLAYING or infected_peer == -1:
        return
    infection_time_left -= delta
    if infection_time_left <= 0.0:
        stone_out(infected_peer)
```

- [ ] **Step 4: Run tests — expect PASS**

GUT → Run `tests/test_game_manager.gd`
Expected: All PASS

- [ ] **Step 5: Commit**

```bash
git add autoloads/game_manager.gd tests/test_game_manager.gd
git commit -m "feat: infection state machine with timer and stone-out"
```

---

### Task 6: Tagging via physics overlap

**Files:**
- Modify: `player.gd`
- Modify: `player.tscn`

- [ ] **Step 1: Add Area2D overlap detection to player**

In editor: open `player.tscn`, add child `Area2D` (name: `TagArea`), add `CollisionShape2D` child to it with a slightly larger `CapsuleShape2D` (radius 30, height 70). Set monitoring = true.

- [ ] **Step 2: Wire overlap signal in player.gd**

Add to `player.gd`:
```gdscript
@onready var tag_area: Area2D = $TagArea

func _ready() -> void:
    tag_area.body_entered.connect(_on_body_entered)

func _on_body_entered(body: Node) -> void:
    if not is_multiplayer_authority():
        return
    if body == self:
        return
    if GameManager.infected_peer != peer_id:
        return
    if body.has_method("get_peer_id"):
        var target_id = body.get_peer_id()
        # Tell server to process the tag
        GameManager.try_tag.rpc_id(1, peer_id, target_id)

func get_peer_id() -> int:
    return peer_id
```

- [ ] **Step 3: Verify tag works locally**

Press F5, spawn two player instances manually in world.gd to test overlap triggers GameManager.try_tag. Check output logs show "infection transferred."

- [ ] **Step 4: Commit**

```bash
git add player.gd player.tscn
git commit -m "feat: player tagging via Area2D overlap"
```

---

## Chunk 3: RPS Popup + Stone-out + Bug

### Task 7: RPS popup scene

**Files:**
- Create: `scenes/rps_popup.tscn`
- Create: `scripts/rps_popup.gd`

- [ ] **Step 1: Build rps_popup.tscn in editor**

1. New scene, root type `CanvasLayer`, name `RPSPopup`
2. Add `Panel` child (full-screen dimmer, modulate alpha 0.7)
3. Add `VBoxContainer` centered:
   - `Label` (name: `PromptLabel`, text: "Pick one!")
   - `Label` (name: `TimerLabel`, text: "3.0")
   - `HBoxContainer` with 3 `Button` children: "Duck", "Jump", "Stand"
4. Attach `scripts/rps_popup.gd`
5. Save as `scenes/rps_popup.tscn`

- [ ] **Step 2: Create rps_popup.gd**

```gdscript
extends CanvasLayer

signal choice_made(choice: String, timestamp: float)

const COUNTDOWN = 3.0
var time_left: float = COUNTDOWN
var chose: bool = false

@onready var timer_label: Label = $Panel/VBox/TimerLabel
@onready var duck_btn: Button = $Panel/VBox/HBox/Duck
@onready var jump_btn: Button = $Panel/VBox/HBox/Jump
@onready var stand_btn: Button = $Panel/VBox/HBox/Stand

func _ready() -> void:
    duck_btn.pressed.connect(func(): _submit("duck"))
    jump_btn.pressed.connect(func(): _submit("jump"))
    stand_btn.pressed.connect(func(): _submit("stand"))

func _process(delta: float) -> void:
    if chose:
        return
    time_left -= delta
    timer_label.text = "%.1f" % max(time_left, 0.0)
    if time_left <= 0.0:
        # No input — submit a random choice with a very high timestamp so the
        # server's tiebreaker treats this player as the slowest responder.
        var choices = ["duck", "jump", "stand"]
        _submit(choices[randi() % 3])

func _submit(choice: String) -> void:
    if chose:
        return
    chose = true
    duck_btn.disabled = true
    jump_btn.disabled = true
    stand_btn.disabled = true
    choice_made.emit(choice, Time.get_unix_time_from_system())

func show_popup() -> void:
    time_left = COUNTDOWN
    chose = false
    duck_btn.disabled = false
    jump_btn.disabled = false
    stand_btn.disabled = false
    show()

func show_result(loser_peer: int) -> void:
    timer_label.text = "Peer %d gets it!" % loser_peer
    await get_tree().create_timer(1.5).timeout
    hide()
```

- [ ] **Step 3: Test popup appears and emits signal**

Temporarily add popup to world scene and call `show_popup()` on game start. Press F5, verify popup appears, buttons work, and signal fires with correct choice string.

- [ ] **Step 4: Commit**

```bash
git add scenes/rps_popup.tscn scripts/rps_popup.gd
git commit -m "feat: RPS popup with 3-second countdown and choice emission"
```

---

### Task 8: Stone-out animation + bug fly

**Files:**
- Create: `scenes/bug.tscn`
- Create: `scripts/bug.gd`
- Modify: `scripts/world.gd`

- [ ] **Step 1: Create bug.tscn**

1. New scene, root `Node2D`, name `Bug`
2. Add `Sprite2D` child — use `art/enemyFlyingAlt_1.png` (small enemy as stand-in for bug), scale 0.3
3. Attach `scripts/bug.gd`
4. Save as `scenes/bug.tscn`

- [ ] **Step 2: Create bug.gd**

```gdscript
extends Node2D

signal arrived_at_target

const FLY_SPEED = 400.0

func fly_to(target_pos: Vector2) -> void:
    var tween = create_tween()
    var duration = position.distance_to(target_pos) / FLY_SPEED
    tween.tween_property(self, "position", target_pos, duration)
    tween.tween_callback(func(): arrived_at_target.emit())
```

- [ ] **Step 3: Wire stone-out into world.gd**

Add to `scripts/world.gd`:
```gdscript
const BUG_SCENE = preload("res://scenes/bug.tscn")
@onready var rps_popup: CanvasLayer = $RPSPopup  # add to world.tscn

func _ready() -> void:
    GameManager.player_stoned_out.connect(_on_player_stoned_out)
    GameManager.game_over.connect(_on_game_over)

func _on_player_stoned_out(peer_id: int) -> void:
    # Visual: freeze stoned player (state already set via network)
    var stoned_player = players_node.get_node_or_null(str(peer_id))
    if stoned_player:
        # Play stone modulate (already handled in set_state)
        # Spawn bug at stoned player position
        var bug = BUG_SCENE.instantiate()
        bug.position = stoned_player.position
        add_child(bug)
        # Bug flies to screen center, then RPS popup opens
        bug.fly_to(get_viewport_rect().size / 2)
        await bug.arrived_at_target
        bug.queue_free()
        _start_rps_round()

func _start_rps_round() -> void:
    rps_popup.show_popup()
    # CONNECT_ONE_SHOT ensures the signal auto-disconnects after one call,
    # so repeated RPS rounds (each stone-out triggers a new round) don't stack handlers.
    if not rps_popup.choice_made.is_connected(_on_rps_choice):
        rps_popup.choice_made.connect(_on_rps_choice, CONNECT_ONE_SHOT)

func _on_rps_choice(choice: String, timestamp: float) -> void:
    # Send to server (networking task wires this properly)
    GameManager.rps_inputs[multiplayer.get_unique_id()] = [choice, timestamp]

func _on_game_over(winner_peer: int) -> void:
    print("Game over! Winner: peer ", winner_peer)
```

- [ ] **Step 4: Add RPSPopup to world.tscn**

In editor: open `scenes/world.tscn`, instance `scenes/rps_popup.tscn` as child, name it `RPSPopup`, hide it by default.

- [ ] **Step 5: Test locally**

F5 → manually trigger `GameManager.stone_out(1)` from console. Verify:
- Bug appears at player position
- Bug flies to center
- RPS popup appears after bug arrives

- [ ] **Step 6: Commit**

```bash
git add scenes/bug.tscn scripts/bug.gd scripts/world.gd scenes/world.tscn
git commit -m "feat: stone-out triggers bug fly then RPS popup"
```

---

## Chunk 4: Terrain Enemies + Minimap + HUD

### Task 9: Enemy scenes (walking, swimming, flying)

**Files:**
- Create: `scripts/enemy.gd`
- Create: `scenes/enemy_walking.tscn`
- Create: `scenes/enemy_swimming.tscn`
- Create: `scenes/enemy_flying.tscn`

- [ ] **Step 1: Create base enemy.gd**

```gdscript
extends CharacterBody2D

const PATROL_SPEED = 80.0
const CHASE_SPEED = 120.0
const CHASE_RANGE = 200.0
const PATROL_RANGE = 100.0

var patrol_origin: Vector2
var patrol_dir: Vector2 = Vector2.RIGHT
var terrain_slow_mult: float = 1.0  # overridden per type

func _ready() -> void:
    patrol_origin = position

func _physics_process(_delta: float) -> void:
    var nearest = _nearest_player()
    if nearest and position.distance_to(nearest.position) < CHASE_RANGE:
        _chase(nearest)
    else:
        _patrol()

func _nearest_player() -> Node:
    var world = get_tree().get_first_node_in_group("world")
    if not world:
        return null
    var nearest = null
    var nearest_dist = INF
    for p in world.get_all_players():
        if p.state == p.State.STONE:
            continue
        var d = position.distance_to(p.position)
        if d < nearest_dist:
            nearest_dist = d
            nearest = p
    return nearest

func _chase(target: Node) -> void:
    velocity = (target.position - position).normalized() * CHASE_SPEED
    move_and_slide()

func _patrol() -> void:
    if position.distance_to(patrol_origin) > PATROL_RANGE:
        patrol_dir = (patrol_origin - position).normalized()
    velocity = patrol_dir * PATROL_SPEED
    move_and_slide()
```

- [ ] **Step 2a: Create enemy_walking.tscn**

1. New scene, root `CharacterBody2D`, name `EnemyWalking`
2. Add `AnimatedSprite2D` — add animation `walk` with `art/enemyWalking_1.png` and `art/enemyWalking_2.png`, speed 5fps, loop
3. Add `CollisionShape2D` with `CapsuleShape2D` (radius 20, height 48)
4. Attach `scripts/enemy.gd`
5. Save as `scenes/enemy_walking.tscn`
6. In the scene, with the root node selected, add script override to set patrol speed to default (no change needed — `enemy.gd` defaults apply)

- [ ] **Step 2b: Update enemy.gd to use exported patrol_speed**

Before creating enemy_swimming.tscn, change `enemy.gd` so patrol speed can be overridden per scene. Replace:
```gdscript
const PATROL_SPEED = 80.0
```
with:
```gdscript
@export var patrol_speed: float = 80.0
```
And in `_patrol()`, replace `PATROL_SPEED` with `patrol_speed`. This allows swimming enemies to have a lower speed set in their scene inspector without subclassing.

- [ ] **Step 2c: Create enemy_swimming.tscn**

1. New scene, root `CharacterBody2D`, name `EnemySwimming`
2. Add `AnimatedSprite2D` — add animation `walk` with `art/enemySwimming_1.png` and `art/enemySwimming_2.png`, speed 5fps, loop
3. Add `CollisionShape2D` with `CircleShape2D` (radius 20) — rounder hitbox for water creature
4. Attach `scripts/enemy.gd`
5. Save as `scenes/enemy_swimming.tscn`
6. Select root node → Inspector → Script Variables → set `patrol_speed` to `50.0` (slower in water)

- [ ] **Step 2d: Create enemy_flying.tscn**

1. New scene, root `Node2D` (not CharacterBody2D — flying enemies don't collide with TileMap), name `EnemyFlying`
2. Add `AnimatedSprite2D` — add animation `fly` with `art/enemyFlyingAlt_1.png` and `art/enemyFlyingAlt_2.png`, speed 8fps, loop
3. Add `Area2D` child with `CircleShape2D` (radius 24) — for player proximity detection only, no TileMap physics
4. Create `scripts/enemy_flying.gd` (separate from enemy.gd since movement is different):
```gdscript
extends Node2D

const SPEED = 100.0
var dir: Vector2 = Vector2.RIGHT
var patrol_origin: Vector2
const PATROL_RANGE = 150.0

func _ready() -> void:
    patrol_origin = position

func _process(delta: float) -> void:
    if position.distance_to(patrol_origin) > PATROL_RANGE:
        dir = (patrol_origin - position).normalized()
    position += dir * SPEED * delta
```
5. Save as `scenes/enemy_flying.tscn`

- [ ] **Step 3: Place enemies in world.tscn**

In editor: instance 2–3 of each enemy type in `scenes/world.tscn`, position them in matching terrain zones. Add `world` group to World node (`add_to_group("world")` in `world.gd _ready`).

- [ ] **Step 4: Test enemies patrol and chase**

F5 → walk player near an enemy. Verify it switches from patrol to chase within 200px.

- [ ] **Step 5: Add water slow-down to player**

Add to `player.gd _physics_process`:
```gdscript
func _get_terrain_speed_mult() -> float:
    var tilemap = get_tree().get_first_node_in_group("tilemap")
    if not tilemap:
        return 1.0
    var tile_pos = tilemap.local_to_map(tilemap.to_local(global_position))
    var tile_data = tilemap.get_cell_tile_data(0, tile_pos)
    if tile_data and tile_data.get_custom_data("terrain") == "water":
        return 0.5
    return 1.0
```
Add `tilemap` group to the TileMap node. Set custom data layer "terrain" (string) on tile types in the TileSet.

- [ ] **Step 6: Commit**

```bash
git add scripts/enemy.gd scenes/enemy_walking.tscn scenes/enemy_swimming.tscn scenes/enemy_flying.tscn player.gd
git commit -m "feat: enemy AI with patrol/chase and water slowdown"
```

---

### Task 10: Minimap (radar blips)

**Files:**
- Create: `scenes/minimap.tscn`
- Create: `scripts/minimap.gd`

- [ ] **Step 1: Create minimap.tscn**

`CanvasLayer` does not support `_draw()` — drawing must happen on a `Node2D` child inside the layer.

1. New scene, root `CanvasLayer` (layer 2), name `Minimap`
2. Add child `Node2D` (name: `BlipCanvas`) — this is where custom drawing happens
3. Attach `scripts/minimap.gd` to the root `CanvasLayer`
4. Save as `scenes/minimap.tscn`

- [ ] **Step 2: Create minimap.gd**

```gdscript
extends CanvasLayer

const MAP_SIZE = Vector2(64, 64)
const MAP_OFFSET = Vector2(8, 8)  # top-right corner padding (position set on BlipCanvas)
const WORLD_SIZE = Vector2(1024, 768)  # adjust to match TileMap bounds
const BLIP_RADIUS = 2.0

@onready var blip_canvas: Node2D = $BlipCanvas

func _ready() -> void:
    # Position the drawing canvas in the top-right corner
    var vp_size = get_viewport().get_visible_rect().size
    blip_canvas.position = Vector2(vp_size.x - MAP_SIZE.x - MAP_OFFSET.x, MAP_OFFSET.y)

func _process(_delta: float) -> void:
    blip_canvas.queue_redraw()

# Attach this _draw to BlipCanvas via a separate inline script, or override using:
# In Godot editor, attach a short script directly to BlipCanvas node:
```

Create a second script `scripts/minimap_canvas.gd` and attach it to the `BlipCanvas` node:
```gdscript
extends Node2D

const MAP_SIZE = Vector2(64, 64)
const WORLD_SIZE = Vector2(1024, 768)
const BLIP_RADIUS = 2.0

func _draw() -> void:
    draw_rect(Rect2(Vector2.ZERO, MAP_SIZE), Color(0, 0, 0, 0.6))
    var world = get_tree().get_first_node_in_group("world")
    if not world:
        return
    for player in world.get_all_players():
        if player.state == player.State.STONE:
            continue
        var normalized = player.global_position / WORLD_SIZE
        var blip_pos = normalized * MAP_SIZE
        draw_circle(blip_pos, BLIP_RADIUS, Color.WHITE)
```

- [ ] **Step 3: Determine actual world bounds and update WORLD_SIZE**

In the Godot editor, select the `TileMap` node in `world.tscn`. In the inspector, note the used rect: right-click TileMap → "Select all" or check the "Used Rect" in the TileMap's inspector (shows cell range). Multiply cell count by tile size (64px) to get pixel bounds. Update `WORLD_SIZE` in `scripts/minimap_canvas.gd` to match.

For example, if the TileMap spans 16×12 tiles at 64px each: `WORLD_SIZE = Vector2(1024, 768)` is correct. Adjust if your map differs.

- [ ] **Step 4: Add minimap to world.tscn**

Instance `scenes/minimap.tscn` as child of world scene.

- [ ] **Step 5: Test minimap**

F5 → move player. White blip should move on the minimap in the top-right corner.

- [ ] **Step 6: Commit**

```bash
git add scenes/minimap.tscn scripts/minimap.gd scripts/minimap_canvas.gd scenes/world.tscn
git commit -m "feat: minimap with anonymous radar blips"
```

---

### Task 11: HUD + directional audio

**Files:**
- Create: `scenes/hud.tscn`
- Create: `scripts/hud.gd`
- Modify: `player.gd` (add proximity audio)

- [ ] **Step 1: Create hud.tscn**

1. New scene, root `CanvasLayer`, name `HUD`
2. Add `Label` (name: `TimerLabel`, top-center) — shows infection countdown
3. Add `Label` (name: `PlayerCount`, top-left) — shows remaining players
4. Use font: Project Settings → Theme → set default font to `fonts/Xolonium-Regular.ttf`
5. Attach `scripts/hud.gd`
6. Save as `scenes/hud.tscn`

- [ ] **Step 2: Create hud.gd**

```gdscript
extends CanvasLayer

@onready var timer_label: Label = $TimerLabel
@onready var count_label: Label = $PlayerCount

func _process(_delta: float) -> void:
    if GameManager.infected_peer != -1 and GameManager.game_state == GameManager.GameState.PLAYING:
        timer_label.text = "%.1f" % max(GameManager.infection_time_left, 0.0)
        timer_label.modulate = Color.RED if GameManager.infection_time_left < 3.0 else Color.WHITE
    else:
        timer_label.text = ""
    count_label.text = "Players: %d" % GameManager.alive_peers.size()
```

- [ ] **Step 3: Add proximity audio to player**

In `player.tscn`: add `AudioStreamPlayer2D` child (name: `ProximityAudio`).
Set stream to `art/House In a Forest Loop.ogg`.
Set `max_distance = 600`, `attenuation = 2`.

Note: The background music (`BGMusic` in world.tscn) and the proximity audio both use the same OGG file. The proximity audio plays only on the infected player's node and is spatially attenuated, so it functions as an ambient directional cue rather than a musical loop. If a dedicated pulse sound is created later, swap it in here without changing any other code.

Add to `player.gd`:
```gdscript
@onready var proximity_audio: AudioStreamPlayer2D = $ProximityAudio

func set_state(new_state: State) -> void:
    # ... existing code ...
    if new_state == State.INFECTED:
        proximity_audio.play()  # infected player emits positional audio
    else:
        proximity_audio.stop()
```

Each player's `AudioStreamPlayer2D` plays only when that player is infected. The stream is `art/House In a Forest Loop.ogg` (used permanently as the proximity cue — its looping forest ambience works as a tension builder). Since the camera follows the local player, Godot's built-in positional audio handles distance falloff and stereo panning automatically.

- [ ] **Step 4: Add HUD to world.tscn**

Instance `scenes/hud.tscn` as child of world scene.

- [ ] **Step 5: Test HUD and audio**

F5 → trigger infection via GameManager. Verify:
- Timer counts down and turns red below 3s
- Player count shows correctly
- Moving away from infected player reduces audio volume

- [ ] **Step 6: Commit**

```bash
git add scenes/hud.tscn scripts/hud.gd player.gd scenes/world.tscn
git commit -m "feat: HUD timer/count and directional proximity audio"
```

---

## Chunk 5: Networking

### Task 12: NetworkManager + lobby

**Files:**
- Create: `autoloads/network_manager.gd`
- Create: `scenes/lobby.tscn`
- Create: `scripts/lobby.gd`

- [ ] **Step 1: Create network_manager.gd**

```gdscript
extends Node

const PORT = 7777
const MAX_PEERS = 4

signal player_connected(peer_id: int)
signal player_disconnected(peer_id: int)
signal server_disconnected

var players: Dictionary = {}  # peer_id -> {name}

func host_game() -> void:
    var peer = ENetMultiplayerPeer.new()
    peer.create_server(PORT, MAX_PEERS)
    multiplayer.multiplayer_peer = peer
    multiplayer.peer_connected.connect(_on_peer_connected)
    multiplayer.peer_disconnected.connect(_on_peer_disconnected)
    players[1] = {name = "Host"}

func join_game(address: String) -> void:
    var peer = ENetMultiplayerPeer.new()
    peer.create_client(address, PORT)
    multiplayer.multiplayer_peer = peer
    multiplayer.connected_to_server.connect(_on_connected_to_server)
    multiplayer.server_disconnected.connect(_on_server_disconnected)

func _on_peer_connected(peer_id: int) -> void:
    players[peer_id] = {name = "Player %d" % peer_id}
    player_connected.emit(peer_id)

func _on_peer_disconnected(peer_id: int) -> void:
    players.erase(peer_id)
    player_disconnected.emit(peer_id)
    GameManager.alive_peers.erase(peer_id)

func _on_connected_to_server() -> void:
    var peer_id = multiplayer.get_unique_id()
    players[peer_id] = {name = "Player %d" % peer_id}

func _on_server_disconnected() -> void:
    multiplayer.multiplayer_peer = null
    players.clear()
    server_disconnected.emit()

func start_match() -> void:
    if not multiplayer.is_server():
        return
    _load_world.rpc()

@rpc("authority", "call_local", "reliable")
func _load_world() -> void:
    get_tree().change_scene_to_file("res://scenes/world.tscn")
```

- [ ] **Step 2: Create lobby.tscn**

1. New scene, root `Control`, name `Lobby`
2. Add `VBoxContainer` centered with:
   - `Label` ("Cooties")
   - `Button` (name: `HostBtn`, text: "Host Game")
   - `LineEdit` (name: `AddressInput`, placeholder: "127.0.0.1")
   - `Button` (name: `JoinBtn`, text: "Join Game")
   - `Label` (name: `StatusLabel`)
   - `Button` (name: `StartBtn`, text: "Start Match", visible: false)
3. Attach `scripts/lobby.gd`
4. Save as `scenes/lobby.tscn`

- [ ] **Step 3: Create lobby.gd**

```gdscript
extends Control

@onready var host_btn: Button = $VBox/HostBtn
@onready var join_btn: Button = $VBox/JoinBtn
@onready var address_input: LineEdit = $VBox/AddressInput
@onready var status_label: Label = $VBox/StatusLabel
@onready var start_btn: Button = $VBox/StartBtn

func _ready() -> void:
    host_btn.pressed.connect(_on_host)
    join_btn.pressed.connect(_on_join)
    start_btn.pressed.connect(_on_start)
    NetworkManager.player_connected.connect(_on_player_update)
    NetworkManager.player_disconnected.connect(_on_player_update)

func _on_host() -> void:
    NetworkManager.host_game()
    status_label.text = "Hosting on port %d..." % NetworkManager.PORT
    start_btn.visible = true

func _on_join() -> void:
    NetworkManager.join_game(address_input.text)
    status_label.text = "Joining %s..." % address_input.text

func _on_player_update(_peer_id: int) -> void:
    status_label.text = "%d/4 players connected" % NetworkManager.players.size()

func _on_start() -> void:
    if NetworkManager.players.size() < 2:
        status_label.text = "Need at least 2 players"
        return
    NetworkManager.start_match()
```

- [ ] **Step 4: Register NetworkManager as autoload and set lobby as main scene**

Project Settings → AutoLoad → add `res://autoloads/network_manager.gd` as `NetworkManager`
Project Settings → Application → Run → Main Scene → `res://scenes/lobby.tscn`

- [ ] **Step 5: Test host/join locally**

Run two instances of the game (Project → Debug → Run Multiple Instances → 2).
- Instance 1: Host → see "Hosting..."
- Instance 2: Join 127.0.0.1 → see "2/4 players connected"
- Host: Start Match → both instances load world scene

- [ ] **Step 6: Commit**

```bash
git add autoloads/network_manager.gd scenes/lobby.tscn scripts/lobby.gd project.godot
git commit -m "feat: networking lobby with host/join and scene transition"
```

---

### Task 13: Synchronize player positions and game state over network

**Files:**
- Modify: `scripts/world.gd`
- Modify: `autoloads/game_manager.gd`
- Modify: `player.gd`

- [ ] **Step 1: Spawn players for all peers in world.gd**

Replace `world.gd _ready` with:
```gdscript
func _ready() -> void:
    add_to_group("world")
    GameManager.player_stoned_out.connect(_on_player_stoned_out)
    GameManager.game_over.connect(_on_game_over)

    if multiplayer.is_server():
        # Spawn a player for each connected peer (including host = peer 1)
        var peers = NetworkManager.players.keys()
        for i in range(peers.size()):
            _spawn_player_rpc.rpc(peers[i], i)
        # Start RPS for first infection
        await get_tree().create_timer(0.5).timeout
        GameManager.begin_match_rpc.rpc()

@rpc("authority", "call_local", "reliable")
func _spawn_player_rpc(peer_id: int, spawn_index: int) -> void:
    spawn_player(peer_id, spawn_index)
```

Note: `spawn_player()` was defined in Task 3 (`scripts/world.gd`). `INFECTION_DURATION` constant was defined in Task 5 (`autoloads/game_manager.gd`). These are referenced here — confirm both exist before continuing.

- [ ] **Step 2: Add MultiplayerSynchronizer to player.tscn**

In editor: open `player.tscn`, add `MultiplayerSynchronizer` child.
In its inspector → Replication:
- Add property: `position` (sync on change)
- Add property: `state` (sync on change, reliable)
- Root Node: `..` (the CharacterBody2D)

- [ ] **Step 3: Add server-authoritative RPCs to game_manager.gd**

Append the following to the **top-level** of `autoloads/game_manager.gd` (outside any existing function, after the existing variable declarations):
```gdscript
signal rps_round_started  # add near other signal declarations at top of file

@rpc("any_peer", "call_local", "reliable")
func try_tag_rpc(tagger_peer: int, target_peer: int) -> void:
    if not multiplayer.is_server():
        return
    try_tag(tagger_peer, target_peer)
    sync_infection.rpc(infected_peer, infection_time_left)

@rpc("authority", "call_local", "reliable")
func sync_infection(peer_id: int, time_left: float) -> void:
    infected_peer = peer_id
    infection_time_left = time_left
    var world = get_tree().get_first_node_in_group("world")
    if world:
        for p in world.get_all_players():
            p.set_state(p.State.INFECTED if p.peer_id == peer_id else p.State.HEALTHY)

@rpc("authority", "call_local", "reliable")
func begin_match_rpc() -> void:
    game_state = GameState.RPS
    alive_peers = NetworkManager.players.keys()
    rps_round_started.emit()
```

- [ ] **Step 4: Connect rps_round_started signal in world.gd**

Now that `rps_round_started` is declared in `game_manager.gd`, wire it in `scripts/world.gd _ready()`:
```gdscript
GameManager.rps_round_started.connect(_start_rps_round)
```
This ensures every client starts the RPS popup when the server fires `begin_match_rpc`.

- [ ] **Step 5: Wire RPS choices to server**

Modify `world.gd _on_rps_choice`:
```gdscript
func _on_rps_choice(choice: String, timestamp: float) -> void:
    var my_id = multiplayer.get_unique_id()
    _submit_rps.rpc_id(1, my_id, choice, timestamp)

@rpc("any_peer", "call_local", "reliable")
func _submit_rps(peer_id: int, choice: String, timestamp: float) -> void:
    if not multiplayer.is_server():
        return
    GameManager.rps_inputs[peer_id] = [choice, timestamp]
    if GameManager.rps_inputs.size() >= GameManager.alive_peers.size():
        var loser = GameManager.resolve_rps(GameManager.rps_inputs)
        GameManager.rps_inputs.clear()
        _rps_result.rpc(loser)

@rpc("authority", "call_local", "reliable")
func _rps_result(loser_peer: int) -> void:
    rps_popup.show_result(loser_peer)
    await get_tree().create_timer(1.5).timeout
    GameManager.sync_infection.rpc(loser_peer, GameManager.INFECTION_DURATION)
```

- [ ] **Step 6: Test full loop with 2 instances**

Run 2 instances (Project → Debug → Run Multiple Instances → 2), host + join, start match. Verify:
- Both instances see players spawn
- Movement syncs between instances
- Infection transfers on tag
- Stone-out → bug → RPS → new infected all visible on both instances
- Play through 2+ stone-outs to confirm the RPS signal guard (`CONNECT_ONE_SHOT` + `is_connected` check) does not double-fire on round 3

- [ ] **Step 7: Commit**

```bash
git add scripts/world.gd autoloads/game_manager.gd player.gd player.tscn
git commit -m "feat: authoritative multiplayer sync for infection and RPS"
```

---

### Task 14: Game over screen

**Files:**
- Modify: `scripts/world.gd`
- Modify: `scenes/world.tscn`

- [ ] **Step 1: Add AudioStreamPlayer nodes to world.tscn**

In editor, open `scenes/world.tscn` and add two `AudioStreamPlayer` children to the root:
1. Name: `SFXPlayer` — stream: (none, set in code), for game over sound
2. Name: `BGMusic` — stream: `art/House In a Forest Loop.ogg`, autoplay: true (background music throughout the match)

Also add a `CanvasLayer` child (name: `GameOverLayer`) with a centered `Label` child (name: `GameOverLabel`, font size 64, empty text by default).

- [ ] **Step 2: Add game over handling to world.gd**

```gdscript
@onready var sfx_player: AudioStreamPlayer = $SFXPlayer
@onready var game_over_label: Label = $GameOverLayer/GameOverLabel

func _on_game_over(winner_peer: int) -> void:
    var is_winner = winner_peer == multiplayer.get_unique_id()
    game_over_label.text = "You Win!" if is_winner else "You Lose!"
    sfx_player.stream = preload("res://art/gameover.wav")
    sfx_player.play()
    await get_tree().create_timer(4.0).timeout
    get_tree().change_scene_to_file("res://scenes/lobby.tscn")
```

- [ ] **Step 3: Test game over**

Play a 2-player game to completion. Verify:
- Background music plays from match start
- Winner/loser label is visible and centered on screen
- Game over sound plays on stone-out of final player
- Lobby scene loads after 4 seconds on both instances

- [ ] **Step 4: Commit**

```bash
git add scripts/world.gd scenes/world.tscn
git commit -m "feat: game over screen with winner display and lobby return"
```

---

## Push to GitHub

- [ ] **Push all commits**

```bash
git push origin main
```
