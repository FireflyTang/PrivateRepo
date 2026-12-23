grep -hE '\[ERROR\]|timeout|fail' "$TASK_ROOT"/bw/plogs_node*/*/plog/plog-*.log 2>/dev/null | tail -n 10

ls -t "$TASK_ROOT"/preflight/plogs_node0/*/plog/plog-*.log "$TASK_ROOT"/bw/plogs_node0/*/plog/plog-*.log ~/ascend/log/debug/plog/plog-*.log 2>/dev/null | head -n 1 | xargs tail -n 8
