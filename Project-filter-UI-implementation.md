Drafting ideas on intended improvement to project filter UI.

## visual changes

Currently for projects a, b.c, b.c.d, we might see simply the
following:

```
a        3
b.c      7
b.c.d    5
```

The implication here is that there are 3 tasks with project:a, 2 tasks
with project:b.c, and 5 tasks with project:b.c.d.

But I'm imagining a better and more expected interface would be the
following.


```
a        3
b        7
```

Where b is an expandable section to see the following:

```
a        3
b        7
 b.c     7
```

And in turn, to unfold the b.c as a button:

```
a        3
b        7
 b.c     7
  b.c.d  5
```

## Action/press/tap

I guess then buttons would be expandable but also each a bullet. So
somehow the non-leaf items would need to have two types of
taps/presses. For example, there could be an icon for one action, and
the rest of the button serves as another kind of action.

Once I look at what widgets seem to work, I'll likely be influenced by
path of least resistance, or possibly referring to Material
guidelines.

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

If that assumption is right, it might be a wise idea to implement this
in one of two ways. 1. brute force the algorithm, copying subtrees for
updates, or 2. research tree algorithms for an easy way to construct
this tree with a reasonable time complexity.
