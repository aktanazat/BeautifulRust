# Bevy

Checked against bevy 0.20.0. Bevy breaks its API every release; follow the version in
`Cargo.lock` when it disagrees with this file. Everything else in SKILL.md still applies.

## Keep Bevy's conventions

- System parameters (`Res`, `ResMut`, `Query`, `Single`, `Commands`, `Local`,
  `MessageReader`, `MessageWriter`) are taken by value. Never change them to references or
  report them as needless pass-by-value. Helpers a system calls still take `&Health`.
- Keep `use bevy::prelude::*`; don't replace it with explicit imports or invent your own
  prelude.
- Plain-data components and resources (`Health(pub u32)`, config like a rate and a cap)
  keep public fields: no getters, setters, or panicking constructors. Enforce caps in the
  system that applies them. Private fields only for a real joint invariant.
- `clippy::type_complexity` and `too_many_arguments` are normal: allow them at crate level
  (as Bevy's workspace does) or alias a reused query type. Never split a system or wrap
  a query in a `SystemParam` just to silence them.
- With the BeautifulRust lints, add to `[lints.rust]`
  `elided_lifetimes_in_paths = "allow"` and to `[lints.clippy]`
  `needless_pass_by_value`, `type_complexity`, `too_many_arguments` = `"allow"`.

## Correctness checks

- Conflicting queries compile but panic on first run (B0001): two queries reaching the
  same component mutably, e.g. `Query<&mut Health, With<Player>>` and
  `Query<&mut Health, With<Enemy>>`. Make them disjoint with `Without<..>` matching the
  game's rules, or use a `ParamSet`. `Res<T>` beside `ResMut<T>` panics too (B0002).
- `Commands` are deferred until the next sync point, which Bevy inserts only between
  explicitly ordered systems. Systems in one tuple without `.chain()` run in either
  order. Any system reading what another writes this frame (resource, message,
  component, spawn/despawn) needs `.chain()`, `.before()`/`.after()`, or a system set:
  `(check_wave_cleared, spawn_wave).chain()`.
- Never `unwrap()` `single()`, `get()`, or `get_mut()`. Use `Single<D, F>` (system skips
  unless exactly one match) or `let Ok(..) = .. else { return };`. Returning `Result`
  with `?` still panics under the default error handler.
- Commands on an entity despawned earlier in the frame panic when applied: guard double
  despawns or use `try_insert` / `try_despawn`.
- A `MessageReader` ordered before its writer sees the message a frame late.

## Testing systems

Use a headless `App` without `DefaultPlugins` and advance `Time` by hand:

```rust
#[test]
fn units_move_by_velocity() {
    let mut app = App::new();
    app.init_resource::<Time>().add_systems(Update, move_units);
    let unit = app.world_mut().spawn((Position(Vec2::ZERO), Velocity(Vec2::X * 10.0))).id();
    app.world_mut().resource_mut::<Time>().advance_by(Duration::from_secs(2));

    app.update();

    assert_eq!(app.world().get::<Position>(unit), Some(&Position(Vec2::X * 20.0)));
}
```

Add one smoke test that adds the whole plugin and calls `app.update()` twice; query
conflicts and missing resources only surface when a system first runs.
