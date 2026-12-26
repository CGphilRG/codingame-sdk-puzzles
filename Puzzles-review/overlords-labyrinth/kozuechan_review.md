Untrusted player commands should not be passed to `gameManager.addToGameSummary` or `player.deactivate`. The following Python code crashes the referee.

```
import sys
sys.stdout.buffer.write(b"\x80" * 9999 + b"\n")
```