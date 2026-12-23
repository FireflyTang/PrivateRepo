grep -hE '\[ERROR\]|timeout|fail' "$TASK_ROOT"/bw/plogs_node*/*/plog/plog-*.log 2>/dev/null | tail -n 10
