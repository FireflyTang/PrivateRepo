grep -hE '\[ERROR\]|timeout|fail' "$TASK_ROOT"/bw/plogs_node*/*/plog/plog-*.log 2>/dev/null | tail -n 10

ls -t "$TASK_ROOT"/preflight/plogs_node0/*/plog/plog-*.log "$TASK_ROOT"/bw/plogs_node0/*/plog/plog-*.log ~/ascend/log/debug/plog/plog-*.log 2>/dev/null | head -n 1 | xargs tail -n 8


python3 -c 'import socket; s=socket.create_server(("0.0.0.0", 45678)); s.settimeout(15); c,a=s.accept(); print("OK from", a); c.close()'

python3 -c 'import socket,os; s=socket.create_connection((os.environ["MASTER_ADDR"], 45678), timeout=3); print("OK", s.getsockname(), "->", s.getpeername()); s.close()'


grep -rnE "RankGraphBuilder|netLayer|UB_MEM|superPod|superpod|\[ERROR\] HCCL" \
  "$TASK_ROOT/netcheck/plogs_node${NODE_RANK:-0}" | tail -n 30
