## Creating Web Component

As you know before [Folder Structure](Folder%20Structure.md), if you are create `button`, `input`, `radio`, etc you can create inside **atoms** folder, As well as others **Molecules** and **Organisms** too.

### Creating first Web Component.

Let say, we wanna create link component:

1. Because `link` is very small component so we must categorized it into atoms.
2. Create folder with name `link`.
3. Create Web Component with `.ce.vue` extenstion, `link.ce.vue`.
4. Write you code in that file.
5. Create `index.ts` to define your component `link.ce.vue` into Web Component.

```
├── link
│   ├── index.ts
│   └── link.ce.vue
└── ...
```

- Every component must have own folder
- **Folder name** must be same with **Component name**.
- Component name use `kebab-case`

### How to Implement that Web Component

Check [index.html](https://github.com/misteraladin/frontend-flight-checkout-wc/blob/shared-homepage/index.html) for example. As html tag, you can do like this:

```html
<ma-link
  class="mb-2"
  variant="badge"
  arrow
  expanded
>
  Mister Aladin
</ma-link>
```
