# Logging and Errors

CS2 stops sending updates to a server that answers with an error. To keep the updates coming, pygsi always answers with `200 OK`, no matter what goes wrong, and logs the problem instead.

That means the log is the first place to look when something doesn't work.

## Logs

pygsi logs through Python's `logging` module, under the logger name `pygsi.server`.

At the `DEBUG` level, it also logs every raw payload as indented JSON. That's handy for seeing exactly what CS2 sent. This setup turns it on:

```python
import logging

logging.basicConfig(level=logging.INFO)
logging.getLogger("pygsi.server").setLevel(logging.DEBUG)
```

The payloads are long and arrive often. The [example](https://github.com/parkkeo1/pygsi-cs2/tree/main/example) sends them to their own file to keep the console readable.

## Errors in Handlers

When a handler raises an exception, pygsi logs it with its traceback and carries on. The other handlers and events for that payload still run.

Payloads that can't be parsed are handled the same way. If a payload isn't valid JSON, or doesn't match the models, pygsi logs it and drops it, and the stored state stays as it was.

## Slow Handlers

pygsi runs the handlers for a payload before it answers CS2. CS2, for its part, doesn't send the next payload until it gets that answer. So while a handler is busy, no new updates arrive.

If the handlers take longer than the `timeout` in the config file, CS2 counts the request as failed. That's 5 seconds in the config from [Installation and CS2 Setup](./installation.md). After a failed request, CS2 sends the full state again in its next one.

For these reasons, handlers should finish quickly. A handler with slow work to do, like a request to a web API, can start a task and return right away:

```python
import asyncio

from pygsi import GSIServer, PlayerMatchStats

gsi = GSIServer(player_ids="76561198000000000")
background: set[asyncio.Task[None]] = set()


async def post_kill(kills: int) -> None:
    await asyncio.sleep(3)  # stands in for a slow request
    print(f"Posted {kills} kills")


@gsi.on_local_player_kill
async def kill(
    player_id: str, old: PlayerMatchStats | None, new: PlayerMatchStats
) -> None:
    task = asyncio.create_task(post_kill(new.kills))
    background.add(task)
    task.add_done_callback(background.discard)
```

The handler returns as soon as the task is created, and `post_kill` finishes on its own afterward.

The `background` set is there because asyncio only keeps a weak reference to each task. A task that nothing else refers to can be garbage collected before it finishes. Adding it to the set keeps it alive, and the done callback removes it once it's finished.
