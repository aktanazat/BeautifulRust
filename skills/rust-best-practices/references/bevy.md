# Bevy

Checked against bevy 0.20.0; follow `Cargo.lock` when it disagrees.

## Keep Bevy's conventions

- System parameters (`Res`, `ResMut`, `Query`, `Single`, `Commands`, `Local`,
  `MessageReader`, `MessageWriter`) are taken by value; never flag or change that.
- Keep `use bevy::prelude::*`.
- Plain-data components and resources keep public fields: no getters, setters or
  panicking constructors. Enforce caps in the system that applies them.
- `clippy::type_complexity` and `too_many_arguments`: crate-level allow or a type alias,
  never a split system. With the BeautifulRust lints add `elided_lifetimes_in_paths =
  "allow"` to `[lints.rust]` and `needless_pass_by_value`, `type_complexity`,
  `too_many_arguments` = `"allow"` to `[lints.clippy]`.

## Correctness checks

- Two queries reaching one component mutably panic on first run (B0001): make them
  disjoint with `Without<..>` or use a `ParamSet`. `Res<T>` beside `ResMut<T>` is B0002.
- Systems in one tuple without `.chain()` run in either order, and `Commands` apply only
  at sync points between ordered systems. A system reading what another writes this
  frame needs `.chain()` or `.before()`/`.after()`.
- Never `unwrap()` `single()`, `get()` or `get_mut()`: use `Single<D, F>` or
  `let Ok(..) = .. else { return };`. Returning `Result` still panics by default.
- Commands on an entity despawned this frame panic: `try_insert`/`try_despawn`.

## Testing systems

Headless `App` without `DefaultPlugins`, `Time` advanced by hand:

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

Add one smoke test that adds the whole plugin and calls `app.update()` twice.
