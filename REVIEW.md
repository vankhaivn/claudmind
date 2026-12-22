# Profile Review

Follow this when the owner asks to review or rebuild the claudmind profile. It is not loaded in ordinary sessions.

1. Read `~/.claudmind/OWNER.md`, `~/.claudmind/MACHINE.md` and runtime-native memory. Claude Code keeps it in `~/.claude/projects/*/memory/`, where entries typed `user` or `feedback` are the likely candidates. Codex keeps it in `~/.codex/memories/` or `~/.codex/memories_v2/`, where the "User preferences" sections are.
2. Propose additions, merges and removals, naming the memory store behind each addition. Propose removing or rewording an entry that:
   - holds in one project only, naming the project file it should move to;
   - something else already enforces, such as a hook, a setting or a global instruction;
   - names something that no longer exists;
   - agents would follow without being told;
   - the owner cannot understand on first read.
3. List runtime-native entries that duplicate or contradict the profile, with their paths.
4. Write only what the owner approves, and delete only the runtime-native entries the owner approves. Never edit runtime-native memory beyond removing a deleted entry's line from its index, such as Claude Code's `MEMORY.md`.
