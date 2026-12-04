# GUGU Creator

Build and validate imaging recipes and WGSL nodes for the GUGU camera. Use a LUT or existing nodes to make a testable recipe, or build a new node when you need different image processing.

- [GUGU camera](https://gugu.cam/)
- [Public specification, examples, and original Skill](https://github.com/oudelabs/gugu-hub)
- [Skill licenses](skills/gugu-creator/LICENSE.md)

This distribution contains the Skill from [GUGU Hub revision a299497](https://github.com/oudelabs/gugu-hub/tree/a2994970450a60ba4485eede1652034c9f4034c9/skills/gugu-creator). The command-line packager and checker require Python 3.11 or later. WebGPU preview uses a supported local browser. Try the downloaded package in GUGU for camera and image-quality checks.

## Gemini CLI

```sh
gemini extensions install https://github.com/oudelabs/gugu-creator
```

In a Gemini CLI session, use `/skills list` to find `gugu-creator`.

## Claude Code

In a checkout of this distribution, run `claude --plugin-dir .` to try the plugin for the current session.

## Try it

- Make a testable GUGU recipe from my .cube LUT.
- Check this .g4r package and tell me what I still need to verify on my phone.
- Make a two-tone WGSL effect as a GUGU .g4n node.

Support: support@oude.ai
