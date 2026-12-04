# Shared dma-plugin recipes — imported by each project's root Justfile.
#
# Usage in the project's root Justfile:
#
#     import '.claude/dma/Justfile'
#
# This file lives at `.claude/dma/Justfile` in the project (installed from the dma
# plugin, not a symlink). The launch recipes start Claude with the namespaced
# plugin agent, e.g. `claude --agent dma:team-lead`, so the dma plugin must be
# enabled in that session (marketplace/skills-dir install, or `--plugin-dir`).
#
# Variables `project` and `session` are defined here so that imported
# recipes work on every just version, including ones where `import`
# does not share variable scope with the importing file. They derive
# from `justfile_directory()`, which always points at the *root*
# Justfile (the one the user invoked), so the values are correct
# regardless of which project imports this file.

# Last segment of the project directory; used as the Claude Remote
# Control session label visible at claude.ai/code.
project := file_name(justfile_directory())
# tmux session name (per-project, no collisions across checkouts).
session := "claude-" + project
# Tracker and VCS secrets live outside the repo, written by `dma migrate
# credentials` (mode 0600); the launch exports them so the MCP server's
# `${VAR}` placeholders and the plugin CLI resolve. Absent file → nothing.
env_file := env_var("HOME") + "/.config/dma/" + project + "/.env"
load_env := 'set -a; [ -f "' + env_file + '" ] && . "' + env_file + '"; set +a;'

# Start claude in a per-project tmux session, then attach
claude-start:
    @tmux has-session -t {{session}} 2>/dev/null || tmux new-session -d -s {{session}} -c "{{justfile_directory()}}" '{{load_env}} claude --agent dma:team-lead --permission-mode auto --rc "{{project}}"'
    @tmux attach -t {{session}}

# Attach to the existing per-project claude tmux session (does not create one)
claude-attach:
    @tmux has-session -t {{session}} 2>/dev/null || (echo "session {{session}} not running — start it with: just claude-start | just claude-start-detached" >&2 ; exit 1)
    @tmux attach -t {{session}}

# Stop this project's claude session
claude-stop:
    @tmux has-session -t {{session}} 2>/dev/null && (tmux kill-session -t {{session}} && echo "killed tmux session {{session}}") || echo "session {{session}} not running"

# Start claude detached and print the remote-control chat URL
claude-start-detached:
    #!/usr/bin/env bash
    set -e
    if tmux has-session -t {{session}} 2>/dev/null; then
        echo "session {{session}} already running"
    else
        tmux new-session -d -s {{session}} -c "{{justfile_directory()}}" '{{load_env}} claude --agent dma:team-lead --permission-mode auto --rc "{{project}}"'
    fi
    for i in $(seq 1 30); do
        url=$(tmux capture-pane -p -S -1000 -t {{session}} | grep -oE 'https://claude\.ai/code/session_[A-Za-z0-9_-]+' | tail -1)
        if [ -n "$url" ]; then
            echo "session: {{session}}"
            echo "url:     $url"
            exit 0
        fi
        sleep 1
    done
    echo "URL not detected within 30s. Inspect with: tmux attach -t {{session}}" >&2
    exit 1

# Print the remote-control chat URL of this project's running session (most recent)
claude-url:
    #!/usr/bin/env bash
    url=$(tmux capture-pane -p -S -1000 -t {{session}} 2>/dev/null | grep -oE 'https://claude\.ai/code/session_[A-Za-z0-9_-]+' | tail -1)
    if [ -n "$url" ]; then
        echo "$url"
    else
        echo "session {{session}} not found or URL not in scrollback" >&2
        exit 1
    fi

# Launch the sentinel meta-agent in the foreground
sentinel:
    {{load_env}} claude --agent dma:sentinel --permission-mode auto

# Launch the analyst in the foreground — describe a feature with the customer
analyst:
    {{load_env}} claude --agent dma:analyst --permission-mode auto

# The plugin CLI from a plain terminal: `just dma schema check`, `just dma
# migrate all --dry-run`, `just dma checks --area api`. Inside a Claude session
# `dma` is on PATH by itself; here the path comes from DMA_BIN or the skills-dir
# install, and the credentials file is exported the same way the launches do.
dma_bin := env_var_or_default("DMA_BIN", env_var("HOME") + "/.claude/skills/dma/bin/dma")

dma *args:
    @{{load_env}} "{{dma_bin}}" {{args}}
