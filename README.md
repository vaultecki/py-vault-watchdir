# py-vault-watchdir

[![CI](https://github.com/vaultecki/py-vault-watchdir/actions/workflows/ci.yml/badge.svg)](https://github.com/vaultecki/py-vault-watchdir/actions/workflows/ci.yml)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

Watch a directory and get a signal for every file or folder that is created, modified, deleted or moved.

A small wrapper around [watchdog](https://github.com/gorakhargosh/watchdog) (filesystem events) and [psygnal](https://github.com/pyapp-kit/psygnal) (signals and callbacks): connect a function to the event you care about instead of subclassing an event handler.

## Installation

Requires Python 3.10 or newer. The package is not on PyPI; install it from GitHub:

```bash
pip install git+https://github.com/vaultecki/py-vault-watchdir.git
```

To pin a release, append its tag, e.g. `...py-vault-watchdir.git@v0.1.0`.

## Quick start

```python
from watch_directory_change import VaultWatch

def on_created(path):
    print(f"Created: {path}")

def on_moved(paths):
    src, dest = paths
    print(f"Moved: {src} -> {dest}")

watch = VaultWatch("/path/to/watch")
watch.event_handler.create_signal.connect(on_created)
watch.event_handler.move_signal.connect(on_moved)

with watch:  # starts here, stops when the block ends
    input("Watching. Press Enter to stop...\n")
```

Connect callbacks before starting the watcher so that no early events are missed.

Without a context manager, call `watch.start()` and `watch.stop()` yourself. A stopped watcher can be started again.

## Signals

All signals live on `watch.event_handler`:

| Event    | Files           | Directories         | Callback argument       |
|----------|-----------------|---------------------|-------------------------|
| Created  | `create_signal` | `dir_create_signal` | `path`                  |
| Modified | `change_signal` | `dir_change_signal` | `path`                  |
| Deleted  | `delete_signal` | `dir_delete_signal` | `path`                  |
| Moved    | `move_signal`   | `dir_move_signal`   | `(src_path, dest_path)` |

Paths are strings. A move is passed as **one** tuple, not as two arguments.

## API

### `VaultWatch(watch_directory, recursive=True)`

Raises `ValueError` if the path does not exist or is not a directory. Pass `recursive=False` to ignore events inside subdirectories.

| Member              | Description                                                         |
|---------------------|---------------------------------------------------------------------|
| `start()`           | Start watching. Does nothing if already started.                    |
| `stop(timeout=5.0)` | Stop watching, waiting up to `timeout` seconds for the thread to end. |
| `is_running()`      | `True` while the watcher is active.                                 |
| `event_handler`     | The `Handler` instance that holds the signals.                      |

## Good to know

- **Callbacks run on the watcher's background thread.** Keep them short, and hand work over to your main thread if you update a GUI or other code that is not thread-safe. Calling `stop()` from a callback is fine.
- **Exceptions in callbacks are logged, not raised.** The watcher keeps running, but callbacks connected after the failing one are skipped for that event.
- **Bound methods are held by weak reference** (psygnal's default). Keep the object alive for as long as you want its method to be called.
- **One action can cause several events.** Saving a file often emits more than one `change_signal`, and the exact events depend on the operating system and editor. Debounce if you need to.
- **Large trees can hit system limits.** On Linux, recursive watching uses one inotify watch per directory; use `recursive=False` or raise `fs.inotify.max_user_watches` if you run out.

## Logging

The module logs to `watch_directory_change` and is silent until you configure logging:

```python
import logging

logging.basicConfig(level=logging.INFO)
logging.getLogger("watch_directory_change").setLevel(logging.DEBUG)  # log every event
```

## Development

```bash
git clone https://github.com/vaultecki/py-vault-watchdir.git
cd py-vault-watchdir
pip install -e ".[dev]"

ruff check .
mypy
pytest
```

Run `python watch_directory_change.py` for a short demo in a temporary directory.

Issues and pull requests are welcome.

## License

[Apache-2.0](LICENSE). Copyright 2025 ecki.
