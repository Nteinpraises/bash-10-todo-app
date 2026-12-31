# Bash Day 10: Terminal To-Do App

A Bash script for adding, listing, completing and deleting
tasks directly from the terminal.

## Features

- Add tasks with low, medium or high priority.
- List tasks with high priority first.
- Mark tasks as completed or delete them.
- Validate task IDs, priorities and titles.
- Store tasks locally.

## Installation

```bash
git clone https://github.com/Nteinpraises/bash-10-todo-app.git
cd bash-10-todo-app
chmod +x todo.sh
```

## Usage

```bash
./todo.sh add "Finish report"
./todo.sh add -p high "Submit project"
./todo.sh list
./todo.sh done 1
./todo.sh delete 2
./todo.sh help
```

Running `./todo.sh` without arguments displays the task list.

The default priority is `medium`.

## Storage

Tasks are stored in `~/.local/share/todo/todo.txt`
using the format `id|status|priority|title`.

Use `TODO_FILE` to override the storage location.

New IDs are generated using the highest existing ID plus one.
Updates use a temporary file and `mv`.

## Error Handling

Invalid or unknown IDs, missing titles, unsupported priorities,
titles containing `|` and unknown commands return exit code `1`.

## Testing

```bash
bash -n todo.sh
shellcheck todo.sh
```

## Screenshot

![assets/img/Pasted image.png](<assets/img/Pasted image.png>)

## Known Limitations

- Deleting the highest ID allows that ID to be reused.
- Titles cannot contain `|`.
- IDs above 999 may affect column alignment.

## Author

Ntein Praises
