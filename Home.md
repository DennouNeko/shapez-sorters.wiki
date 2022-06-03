This mod adds actual filtering based on item definition passed on "wires" layer.

Sorters get unlocked with filters and in theory they should be compatible with any mods.

Without input they don't allow the items to go either way, same as filters.
![No input = no pass](https://user-images.githubusercontent.com/10223792/171942611-335c19af-c212-425a-b8d3-065f32c6221f.png)

For simple boolean signals they also behave basically the same, just provide more input/output direction options.
![Boolean false always outputs the item to red arrow](https://user-images.githubusercontent.com/10223792/171942700-33264c52-ee45-495a-a18f-a00032f2052b.png)
![Bolean true always outputs the item to green arrow](https://user-images.githubusercontent.com/10223792/171942757-1b4e7d82-e94e-4aaa-8631-39ee192a3ec5.png)

When the item type doesn't match the input type, the condition fails. Same if items are of same type, but they are different.
![Square is not a dye, move item to red arrow](https://user-images.githubusercontent.com/10223792/171942833-1a8fea92-88e2-4409-a64a-ecc111569426.png)
![Square is not a star, move item to red arrow](https://user-images.githubusercontent.com/10223792/171942912-4480711b-e674-4685-b743-ffb6a7914edf.png)

Only if items are fully identical, the condition is met and items are let through.
![It is indeed an undyed square, move item to green arrow](https://user-images.githubusercontent.com/10223792/171943005-03f79538-b872-4424-828c-4dc425fe615d.png)

Wiring for this example.
![Wiring example](https://user-images.githubusercontent.com/10223792/171943047-5e169d0b-e85f-4904-8ff5-f038de3b3080.png)

