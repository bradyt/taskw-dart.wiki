Drafting ideas on intended improvement to project filter UI.

## visual changes

Currently for projects `a`, `b.c`, `b.c.d`, we might see simply the
following:

```
a        3
b.c      7
b.c.d    5
```

The implication here is that there are 3 tasks with `project:a`, 2 tasks
with `project:b.c`, and 5 tasks with `project:b.c.d`.

But I'm imagining a better and more expected interface would be the
following.


```
a        3
b        7
```

Where `b` is an expandable section to see the following:

```
a        3
b        7
 b.c     7
```

And in turn, to unfold the `b.c` as a button:

```
a        3
b        7
 b.c     7
  b.c.d  5
```

Or maybe something like the following:

```
a     3
b     7
 .c   7
   .d 5
```

## Action/press/tap

I guess then buttons would be expandable but also each a bullet. So
somehow the non-leaf items would need to have two types of
taps/presses. For example, there could be an icon for one action, and
the rest of the button serves as another kind of action.

Once I look at what widgets seem to work, I'll likely be influenced by
path of least resistance, or possibly referring to Material
guidelines.

Update on layout ideas:

Recently changed project filter tiles to RadioListTile, which put
radio indicators on left.

If I keep leaf projects as RadioListTile, I think alignment is no
issue if I then use ExpansionTile for non-leaf projects, put Radio as
leading icon, and set ExpansionTile with `controlAffinity:
ListTileControlAffinity.leading`, which implies the expansion arrow
indicator icon is replaced by radio icon, and so the non-leaf project
tiles are aligned well with leaf project tiles.

Leaf projects would then be easy to toggle filter. Non-leaf projects,
with above design, means most of tile toggles expansion of children,
user will have to reach for radio icon to toggle non-leaf filter.

But it works, and allows us to focus on just getting the algorithm,
scrolling, etc, working.

Try the following to reverse colors:

```dart
ExpansionTile(
  textColor: Theme.of(context).textTheme.subtitle1!.color,
  collapsedTextColor: Theme.of(context).colorScheme.primary,
)
```

## algorithm

Presumably a custom tree object is the most natural representation, to
facilitate recursively building the expandable subproject buttons.

```dart
class ProjectNode {
  const ProjectNode({
    required this.project,
    required this.frequency,
    this.subprojects,
  });

  final String project;
  final int frequency;
  final List<ProjectNode>? subprojects;
}
```

If that assumption is right, I would then want to consider if any tree
algorithms would have any significant improvements in terms of time or
space complexity.

## tricky points; filters from hidden tasks

The entire app needs to have a good sense of what filter buttons are
available, given that some filters may not apply to pending data, for


So we need a deliberate system to decide what tasks generate the
available filters.

Also, if a filter results in an empty list, that filter in a sense
isn't available, but we might need it to be still visible as a filter,
so that it can be deselected, if not at least automatically.
