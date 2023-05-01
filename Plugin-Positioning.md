The positioning of the plugins in `carefree-drawboard` 🎨 is relatively simple. We only need to keep three things in mind:

1. Should the plugin always be displayed, or should the plugin be displayed if and only if certain [`Node`](https://github.com/carefree0910/carefree-drawboard/wiki/Terminology#node)(s) are selected?
2. Should the plugin 'follow' the selected [`Node`](https://github.com/carefree0910/carefree-drawboard/wiki/Terminology#node)(s), or should it stick at the edge of the drawboard 🎨?
3. Which [`Pivot`](https://github.com/carefree0910/carefree-drawboard/wiki/Terminology#pivot) should we place our plugin?

These three things correspond to three settings in the `IPluginSettings`: `nodeConstraint`/`nodeConstraintRules`, `follow` & `pivot`.

Let's show three examples below!

---

```python
dict(
    nodeConstraint=NodeConstraints.IMAGE,
    follow=True,
    pivot=PivotType.RT,
}
```

* The plugin will be displayed if and only if the `ImageNode` is selected.
* The plugin will follow the right top corner of (the bounding box of) the `ImageNode`.

[Demo Video](https://user-images.githubusercontent.com/15677328/231755350-0e805ea4-2977-43ce-9332-6e0cb5528f93.mp4)

---

```python
dict(
    nodeConstraint=NodeConstraints.NONE,
    follow=False,
    pivot=PivotType.RT,
}
```

* The plugin will always be displayed.
* The plugin will be placed at the right top corner of the entire drawboard 🎨.

[Demo Video](https://user-images.githubusercontent.com/15677328/231756113-8f812860-c7af-44da-9afd-17b5f469f7f6.mp4)

---

```python
dict(
    nodeConstraintRules=NodeConstraintRules(
        exactly=[NodeConstraints.IMAGE, NodeConstraints.PATH]
    )
    follow=True,
    pivot=PivotType.RT,
}
```

* The plugin will be displayed if and only if (exactly) an `ImageNode` & a `PathNode` are selected.
* The plugin will follow the right top corner of (the bounding box of) the selected `Node`s.

[Demo Video](https://user-images.githubusercontent.com/15677328/235454904-65a383e8-ef7c-46f8-9e94-fb576b762222.mp4)

---
