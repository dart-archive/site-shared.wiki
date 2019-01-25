## Compressing

Most site have a gulp task that can be used to compress all images, for example:

```terminal
npx gulp compress-images [--path=some/path]
```

## Centering

Ways to center an image, while allowing it to be responsive:

```
{% asset 'ui/AnimatedBuilder-WidgetTree.png'
    alt="AnimatedBuilder widget tree" class="d-block mx-auto" width="160px" %}
```

```markdown
![AnimatedBuilder widget tree][]{:.mx-auto.d-block}

[AnimatedBuilder widget tree]: {% asset 'ui/AnimatedBuilder-WidgetTree.png' @path %}
```

This one adds padding after the image too:

```html
<div class="text-center mb-4">
  {% asset ui/animations/photohero-class.png
      alt="PhotoHero class widget tree"
      class="mw-100" %}
</div>
```