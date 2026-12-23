# som-tools

English | [简体中文](README.zh-CN.md)

Development tools for the InHand system-on-module (SoM) family. This repository is intended for host setup scripts, toolchain configuration and board diagnostics.

## Status

This repository does not yet contain tools or installation packages. The table below links to the Core62L SDK and board checks.

## Related repositories

| Task | Resource |
| --- | --- |
| Get the board support package (BSP) and image build scripts | [Core62L](https://github.com/inhandnet/Core62L) |
| Set up the SDK and toolchain on Ubuntu 24.04 | [som-docs · Get the SDK](https://github.com/inhandnet/som-docs/blob/master/docs/core62l/low-level-development/get-the-sdk.mdx) |
| Check the firmware version, storage and network on a Core62L-EVM | [som-docs · Board checks](https://github.com/inhandnet/som-docs/blob/master/docs/core62l/low-level-development/board-checks.mdx) |

## Contributing

Open a pull request against `master`. For a new tool, include the target module, host operating system, dependencies and a command someone else can run. State the expected output and what you tested. If the tool changes the board, describe the effects and how to recover before listing the commands.

## Security

Remove credentials and private network details from logs and screenshots. Report vulnerabilities privately to the maintainers.

## License

This repository is licensed under the [Apache License 2.0](LICENSE). Third-party software retains its own license.
