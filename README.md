# Recipe Viewer — egui Top & Bottom Panels

Episode 11 of the **Learn egui in Neovim** series.

A recipe viewer app with a top menu bar for switching recipes, a bottom status bar showing metadata, and a central panel displaying ingredients and steps.

## What You'll Learn

- `egui::TopBottomPanel::top()` for a persistent menu bar
- `egui::TopBottomPanel::bottom()` for a persistent status bar
- `selectable_label()` for tab-style navigation in a panel
- Structuring a multi-panel app with top, bottom, and central regions

## Run

```bash
cargo run
```

## Key Code

```rust
egui::TopBottomPanel::top("menu_bar").show(ctx, |ui| {
    ui.horizontal(|ui| {
        ui.heading("Recipe Viewer");
        ui.separator();
        for i in 0..self.recipes.len() {
            if ui.selectable_label(i == self.selected, &self.recipes[i].title).clicked() {
                self.selected = i;
            }
        }
    });
});

egui::TopBottomPanel::bottom("status_bar").show(ctx, |ui| {
    let recipe = &self.recipes[self.selected];
    ui.horizontal(|ui| {
        ui.label(format!("Category: {}", recipe.category));
        ui.separator();
        ui.label(format!("Time: {}", recipe.time));
    });
});
```

## Series

This is part of the [Learn egui in Neovim](https://www.youtube.com/@CelesteAI) series, where we build Rust GUI apps step by step.
