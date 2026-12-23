说得对，人家肯定不看我们自己的脚本——**直接把 CANN/HCCL 官方自己打出来的 plog 原话**（外加 `npu-smi info -t spod-info -i 0`）正常机 vs 异常机左右一贴，人家不用碰我们任何代码就能直接认账。

### 1. 怎么不沾我们脚本就打出这份官方 plog？
在两台机上跑任意一次 `HCCL` 建组时加上 `ASCEND_GLOBAL_LOG_LEVEL=1`（默认级别只打 ERROR，加 `=1` 才会把 HCCL 构图明细打进 plog）；想完全不沾我们脚本，直接用 1 行纯官方 PyTorch 即可（或者在原来跑 `netcheck` 前加 `ASCEND_GLOBAL_LOG_LEVEL=1` 顺手捞 `$TASK_ROOT/netcheck/plogs_node*` 也一样）：
```bash
ASCEND_GLOBAL_LOG_LEVEL=1 ASCEND_PROCESS_LOG_PATH=/tmp/hccl_plog \
  "$PYTHON_BIN" -m torch.distributed.run --nnodes=2 --nproc_per_node=16 \
  --node_rank="$NODE_RANK" --master_addr="$MASTER_ADDR" --master_port=29509 \
  -c "import torch, torch_npu, torch.distributed as dist; dist.init_process_group('hccl'); dist.all_reduce(torch.ones(1, device='npu')); dist.destroy_process_group()"
```

### 2. plog 里具体怎么看（只捞这 3 类官方日志行）
在**正常机**和**异常机**各自跑：
```bash
grep -rnE "LocalRank Key Info|PhysicalLevel\]\[Build|\[ERROR\] HCCL" /tmp/hccl_plog | head -n 30
```
对照下面这 **3 行真实 CANN 9.3.0 正常样例**，一眼就能指出异常机错在哪：

1. **看 `rootinfoDetail`（跨机拓扑层和域 ID）**：
   ```text
   [coll_comm.cc:380] [LocalRank Key Info] rootinfoDetail: layer[0]{netLayer=0, netInstId=..., netType=NetType::TOPO_FILE_DESC}
   [coll_comm.cc:380] [LocalRank Key Info] rootinfoDetail: layer[1]{netLayer=1, netInstId=921ce715-..., netType=NetType::CLOS}
   ```
   - **怎么判**：正常情况下两台机都应有 `layer[0]` 和 `layer[1]`，且跨机 `layer[1]` 的 **`netInstId` 必须一致**。异常机如果缺 `layer[1]`、或 `netInstId` 跟正常机不同，直接坐实。

2. **看 `deviceLogicId[0]` 这一行（卡挂在哪些层 + EID）**：
   ```text
   [coll_comm.cc:401] [LocalRank Key Info] deviceLogicId[0] devicePhyId[0] hostIp[...] planeId[1] netLayer[0,1] eid[0000:...]
   ```
   - **怎么判**：正常能看到 `netLayer[0,1]` 和完整非空 `eid[...]`；异常机常出现少了 `1`（只有 `[0]`）或 `eid` 异常。

3. **看 `[PhysicalLevel][Build]`（最直观：成没成组、有几种协议）**：
   ```text
   [physical_level_build.cc:649] [PhysicalLevel][Build] rank[0] level[0/2] rankNum[16] ... instSizeListByLayer[16,16] ... protocolNum[2]
   [physical_level_build.cc:649] [PhysicalLevel][Build] rank[0] level[1/2] rankNum[32] ranks[0..31] ... instSizeListByLayer[32] ... protocolNum[2]
   ```
   - **怎么判**：
     - **`protocolNum`**：正常是 **`protocolNum[2]`**（同时具备普通通信协议 + `UB_MEM`）；如果异常机变成 **`protocolNum[1]`**（甚至 `0`），说明 HCCL 自己就只给这台机建了 1 种协议、**没给它建 `UB_MEM`**。
     - **`instSizeListByLayer`**：32P 正常在 `level[1]` 里合并成 **`[32]`**；如果裂成 `[16,16]` 或根本没有 `level[1/2]`，说明两台机没在同一个 L1 域。

4. 若有 **`[ERROR] HCCL`**（例如之前出过的 `netLayer[1] not exist in topo`），一并截出去。

把**正常机 vs 异常机**这 3 行 CANN 官方 plog 左右一贴（再补个 `npu-smi info -t spod-info -i 0` 对比），完全不依赖我们任何脚本，就是最硬的证据。
