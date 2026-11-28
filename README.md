# claude-skills

Skills for [Claude Code](https://claude.com/claude-code). A skill is a folder with a `SKILL.md`
that teaches Claude how to do one kind of thing well; Claude uses it on its own when it fits,
or when you ask for it by name.

## Skills

### terminal-style

![A cherry blossom drawn in text characters](terminal-style/preview.png)

3D objects drawn out of text characters, like an old terminal screen: a spinning, lit, colored
shape made of `.,-~:;=!*#$@`, with a soft screen glow, scanlines and a blinking prompt.
Ask for a spinning flower, a planet, a logo, a donut, anything, and Claude builds the 3D shape and
hands you one HTML file you can open in a browser or use as a background.

- `SKILL.md` - how the look works and how Claude should make new ones
- `template.html` - the engine plus three examples (open it, or add `?scene=donut` / `?scene=globe`)
- `shapes.md` - recipes for petals, leaves, hearts, vases, boxes, extruded text and more

## Install

For all your projects:

```sh
git clone https://github.com/xabiper/claude-skills.git
mkdir -p ~/.claude/skills
cp -r claude-skills/terminal-style ~/.claude/skills/
```

Or for one project only, copy the folder into that project's `.claude/skills/` instead.

## Use

In Claude Code, just ask:

> make me a terminal style spinning koi fish

or run it by name with `/terminal-style`.
