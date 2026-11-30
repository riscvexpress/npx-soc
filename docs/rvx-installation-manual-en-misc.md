# NPX Installation Manual: Miscellaneous

## Checking NPX Version

```text
cd ${RVX_RELEASE_HOME}
make rvx_version
```

## Changing RTL Simulators

The RTL simulator is selected automatically. To change it, see [FAQ](faq.md#the-rtl-simulator-is-not-detected-or-i-want-to-use-a-different-one).

## Regenerating Path Configuration

If you moved the repository, regenerate the path configuration with `make path`. See [FAQ](faq.md#npx-stopped-working-after-i-moved-the-repository).

## Updating

After the update, you need to clean the platform and restart with `make syn`.

### Instruction @ Any OS

If you have any work in progress, backup it.

```text
cd ${RVX_RELEASE_HOME}
make update
```

close and reopen the terminal.
