# Quarto Revealjs 20x20 Pechakucha

This quarto template helps you enforce [20x20 Pechakucha](https://www.pechakucha.com/) principles. This is a presentation style where you have 20 slides, each auto-advances after 20 seconds, giving you 400 seconds. A little under 7 minutes.

## Installation

To start a new presentation:

``` bash
quarto use template EmilHvitfeldt/quarto-revealjs-pechakucha
```

## How to use?

The template, by default, isn't turned on, allowing you to actually interact with the slides while you are working on them. Changing the following yaml

```yaml
format:
  revealjs
```

to

```yaml
format:
  pechakucha-revealjs
```

The slides will be automatically reset to start on the first slide. All navigation should have been disabled at this point. Press the start button in the lower left corner to start the auto-advancement. You can pause the auto-advancement while you are on the first slide, but the button will be disabled once it advances the first time.

The 20-slide constraint is strictly enforced. Extra slides will be hidden, and extra empty slides will be added if there are fewer than 20 slides.

Have fun!