# Vulkan Haskell Example

## About

I did not write (most of) this code!

It comes from the [sdl-triangle example](https://github.com/expipiplus1/vulkan/blob/main/examples/sdl-triangle/Main.hs) in these [Haskell Vulkan bindings](https://github.com/expipiplus1/vulkan/). However, I wasn't able to get that example working even after following the [video](https://www.youtube.com/watch?v=BaBt-CNBfd0).

So, I boiled it down to this single-file (`app/Main.hs`) example repo.

One of the biggest changes is that I'm using explicit import lists, so it's a little easier to tell where things are coming from just by jumping around in the file.

## Usage

Run the code to draw a triangle using Vulkan and SDL:

```
cabal run
```

Run a typechecker while working on the code:

```
ghcid
```
