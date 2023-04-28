This page will explain some of the implementation details of `carefree-drawboard` 🎨.

# `RequestQueue`

> Source codes: [`cfdraw/app/endpoints/queue.py`](https://github.com/carefree0910/carefree-drawboard/blob/dev/cfdraw/app/endpoints/queue.py).

In order to manage the tasks submitted by users properly, `carefree-drawboard` 🎨 implements `RequestQueue`, which can assign resources to each user in a fair way. In short:

* The `RequestQueue` maintains many `UserRequestQueue`s, and each `UserRequestQueue` holds the tasks submitted by a user.
* The `RequestQueue` run through all the tasks in the following way:
    * If there aren't any tasks in the `RequestQueue`, exit.
    * Otherwise, it calls the `next` method to get the next target task, execute it, and then remove it from the `RequestQueue`.

Here's the core (pseudo) code of the `next` method:

```python
# cfdraw/utils/data_structures.py - QueuesInQueue

def next(self) -> Task | None:
    if self.queues.is_empty:
        return None
    self.cursor %= len(self.queues)
    # get the `UserRequestQueue` at the current cursor
    queue = self.queues.get_index(self.cursor)
    # get the next task in the `UserRequestQueue`.
    # A queue should be first-in-first-out (FIFO), so we use `queue.data.first`
    task = queue.data.first
    if task is None:
        # if the first `task` is `None`, which means the `UserRequestQueue` is not empty,
        # remove the entire `UserRequestQueue` from the `RequestQueue`
        self.queues.remove(queue.key)
        return self.next()
    # otherwise, move the cursor to the next `UserRequestQueue` before returning the `task`
    self.cursor += 1
    return task
```

As you can see, even if a `UserRequestQueue` holds hundreds of tasks, only the first task will be executed, and the `cursor` will move to the next `UserRequestQueue`. This indicates that users can get their tasks done in a more 'even' way.

> * Yes, this is the round-robin scheduling.
>
> * You may also check [this section](https://github.com/carefree0910/carefree-drawboard/wiki/Features#queueing-system) for some demo videos.
