# A new way to build audio plugins.

Soundor brings modern software development to audio. Write a plugin's
interface in React and TypeScript, its sound in Rust, and run it as a native
VST3 plugin or in the browser — with the freedom to create, experiment, and
share.

We build the tools we want to use ourselves: an open-source framework, a
growing set of libraries for audio interfaces, and real audio plugins made with
them.

**[soundor.dev](https://soundor.dev)** ·
[Getting started](https://soundor.dev/docs/getting-started/) ·
[Documentation](https://soundor.dev/docs/) ·
[Blog](https://blog.soundor.dev/)

## For developers

Tools that work together, from the first parameter to a finished plugin.

**[Soundor](https://github.com/soundor/soundor)** is the framework. You declare
a plugin once, build its UI with React and TypeScript, and process audio in
Rust. The same plugin runs natively as a VST3 and in the browser, with a dev
server, a CLI, and tests along the way.<br>
[Docs](https://soundor.dev/docs/) · [Source](https://github.com/soundor/soundor)

**[Soundor Skills](https://github.com/soundor/skills)** guide your AI coding
agent through building audio plugins with Soundor. Describe the plugin you
want, and the skills guide the agent through project setup, audio processing,
UI design, and testing.<br>
[Build your first plugin with AI](https://skills.soundor.dev/docs/first-plugin/) ·
[Source](https://github.com/soundor/skills)

**[Soundor Components](https://github.com/soundor/components)** are the
controls audio interfaces are made of: knobs, faders, meters, XY pads, EQ
curves, and envelope editors. Bind one to a parameter and it takes its range,
formatting, and host gestures; every control works with the keyboard and screen
readers. Orbit and Prism are built with them.<br>
[Showcase](https://components.soundor.dev) ·
[Source](https://github.com/soundor/components)

**[Soundor Icons](https://github.com/soundor/icons)** bring Lucide, Tabler,
Phosphor, Heroicons, and Material Symbols to Soundor in one package, drawn
natively in a plugin and as SVG in the browser. Each collection keeps its own
license.<br>
[Browse icons](https://icons.soundor.dev) ·
[Source](https://github.com/soundor/icons)

## For musicians

Free and open-source audio plugins. Built with Soundor, made for making music.
Each one runs as a VST3 on Linux and Windows, and right in your browser.

<a href="https://prism.soundor.dev"><img src="assets/prism.webp" width="640" alt="Soundor Prism: an EQ curve with five numbered bands over a live spectrum, a dynamic bell cutting at 240 Hz with its range shaded, a band inspector with dynamics controls below, and input and output meters."></a>

**[Soundor Prism](https://prism.soundor.dev)** is a dynamic equalizer. Shape
your sound with up to 24 bands, directly on the response graph over a live
spectrum. Let bands react to the level of the sound, hear only what the EQ
changes with delta listening, and start from 25 factory presets or save your
own.<br>
[Try it](https://prism.soundor.dev/demo) ·
[Download](https://github.com/soundor/prism/releases/latest) ·
[Source](https://github.com/soundor/prism)

<a href="https://orbit.soundor.dev"><img src="assets/orbit.webp" width="640" alt="Soundor Orbit: an echo map with three numbered echoes and their fading repeats, above knobs for feedback, tone, motion, spread, and mix, and a Hold button, with the preset menu, theme switch, and Bypass in the header."></a>

**[Soundor Orbit](https://orbit.soundor.dev)** is a stereo delay with three
echoes you play on a map. Drag each one to set its time and level, in sync with
your project or free. Shape the repeats with feedback, tone, motion, and stereo
spread, and hold them in a loop while you play over it. Audition presets before
loading one, or save your own.<br>
[Try it](https://orbit.soundor.dev/demo) ·
[Download](https://github.com/soundor/orbit/releases/latest) ·
[Source](https://github.com/soundor/orbit)

## Built in the open

We believe powerful audio software should be accessible to everyone, whether
you're writing your first plugin or making your next track.

Soundor is built in the open, with a focus on developer experience, thoughtful
interfaces, real-time audio processing, and the freedom to experiment. Ideas,
bug reports, and pull requests are welcome in every repository.

## License & Branding

Each Soundor project has its own licensing terms; see its repository for
details. The [Soundor Blog's licensing notice](https://github.com/soundor/blog/blob/main/LICENSING.md)
covers its MIT-licensed site code and code examples, and its CC BY-NC-ND 4.0
article text and original illustrations.

See the [Soundor Brand Guidelines](https://soundor.dev/brand/) for use of the
Soundor names and logos.
