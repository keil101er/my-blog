<script setup>
const flows = [
  {
    direction: 'downlink',
    label: '控制下发',
    route: '主站 → 执行器',
    steps: [
      { name: '解析 RxPDO', detail: '校验后短帧直入，长帧重组', handler: 'APPL_OutputMapping() → can_process_output_pdo()' },
      { name: '29 槽待发环', detail: '整帧原子入队', handler: 'can_tx_queue_push()' },
      { name: '发送调度', detail: 'OP 且输出使能时取帧', handler: 'APPL_Application() → can_process_tx()' },
      { name: 'MCAN 发送', detail: '补零至合法 DLC，写入 TX FIFO', handler: 'can_send_nonblocking()' }
    ]
  },
  {
    direction: 'uplink',
    label: '状态回传',
    route: '主站 ← 执行器',
    steps: [
      { name: 'MCAN 接收中断', detail: '按帧的实际长度拆槽', handler: 'can_rx_handler()' },
      { name: '29 槽接收环', detail: '余量不足时整帧拒收', handler: 'can_rx_queue_push()' },
      { name: '准备输入快照', detail: '每路最多取 10 槽，尾槽清零', handler: 'APPL_Application() → can_prepare_input_snapshot()' },
      { name: '映射 TxPDO', detail: '整块拷贝本周期快照', handler: 'APPL_InputMapping() → can_copy_input_snapshot()' }
    ]
  }
]
</script>

<template>
  <figure class="gateway" aria-label="EtherCAT 八路 CAN FD 网关的系统架构与双向数据流">
    <div class="topology">
      <div class="device">
        <strong>EtherCAT 主站</strong>
        <span>上位机 · 1 ms 周期</span>
      </div>
      <span class="bus" aria-hidden="true"></span>
      <div class="device controller">
        <strong>HPM6E8Y 网关 V2</strong>
        <span>单核裸机 · ESC + 8 路 MCAN</span>
      </div>
      <span class="bus" aria-hidden="true"></span>
      <div class="device">
        <strong>CAN FD 执行器</strong>
        <span>CAN0 ～ CAN7</span>
      </div>
    </div>

    <div class="flows">
      <div v-for="flow in flows" :key="flow.direction" class="lane" :class="flow.direction">
        <div class="lane-heading">
          <strong>{{ flow.label }}</strong>
          <span>{{ flow.route }}</span>
        </div>
        <ol class="steps" :aria-label="flow.label" role="list">
          <li v-for="step in flow.steps" :key="step.name" :title="step.handler">
            <strong>{{ step.name }}</strong>
            <span>{{ step.detail }}</span>
          </li>
        </ol>
      </div>
    </div>

    <figcaption>
      <span><b>单向 PDO</b>8 路 × 10 槽 × 14 B = 1120 B</span>
      <span><b>执行器</b>普通电机 8 B · DexHand 灵巧手 64 B</span>
    </figcaption>
  </figure>
</template>

<style scoped>
.gateway {
  --downlink: #285a8a;
  --uplink: #22685a;
  --wire: var(--vp-c-text-2);
  container-type: inline-size;
  margin: 28px 0;
  border: 1px solid var(--vp-c-divider);
  border-radius: 10px;
  background: var(--vp-c-bg);
  color: var(--vp-c-text-1);
  line-height: 1.5;
}

.dark .gateway {
  --downlink: #94bff0;
  --uplink: #88cbb8;
}

.topology {
  display: grid;
  grid-template-columns: auto minmax(16px, 1fr) auto minmax(16px, 1fr) auto;
  align-items: center;
  gap: 12px;
  padding: 22px;
  border-bottom: 1px solid var(--vp-c-divider);
  border-radius: 10px 10px 0 0;
  background: var(--vp-c-bg-soft);
}

.device {
  text-align: center;
}

.device strong {
  display: block;
  font-size: 15px;
}

.device span,
.steps span,
.lane-heading span,
.gateway figcaption {
  color: var(--vp-c-text-2);
  font-size: 13px;
}

.controller {
  padding: 9px 14px;
  border: 1px solid var(--vp-c-border);
  border-radius: 5px;
  background: var(--vp-c-bg);
}

.controller strong {
  font-size: 17px;
}

.bus {
  position: relative;
  height: 1px;
  background: var(--wire);
}

.bus::before,
.bus::after {
  position: absolute;
  top: -3px;
  width: 7px;
  height: 7px;
  border-top: 1px solid var(--wire);
  border-right: 1px solid var(--wire);
  content: '';
}

.bus::before {
  left: 0;
  transform: rotate(-135deg);
}

.bus::after {
  right: 0;
  transform: rotate(45deg);
}

.flows {
  display: grid;
  gap: 20px;
  padding: 20px 22px;
}

.lane {
  --accent: var(--downlink);
  --gap: 24px;
}

.uplink {
  --accent: var(--uplink);
}

.lane-heading {
  display: flex;
  flex-wrap: wrap;
  align-items: baseline;
  gap: 2px 12px;
  margin-bottom: 10px;
}

.lane-heading strong {
  padding-left: 9px;
  border-left: 3px solid var(--accent);
  color: var(--accent);
  font-size: 15px;
  line-height: 1.2;
}

.gateway .steps {
  display: flex;
  gap: var(--gap);
  margin: 0;
  padding: 0;
  list-style: none;
}

.uplink .steps {
  flex-direction: row-reverse;
}

.gateway .steps li {
  position: relative;
  flex: 1 1 0;
  min-width: 0;
  margin: 0;
  padding: 10px 12px;
  border: 1px solid var(--vp-c-divider);
  border-radius: 5px;
}

.steps strong {
  display: block;
  margin-bottom: 3px;
  font-size: 14px;
}

.steps span {
  display: block;
  text-wrap: pretty;
}

.steps li:not(:last-child)::after {
  position: absolute;
  top: 50%;
  left: 100%;
  width: calc(var(--gap) + 2px);
  transform: translateY(-50%);
  color: var(--accent);
  content: '→';
  font: 18px/1 var(--vp-font-family-base);
  text-align: center;
}

.uplink .steps li:not(:last-child)::after {
  right: 100%;
  left: auto;
  content: '←';
}

.gateway figcaption {
  display: flex;
  flex-wrap: wrap;
  gap: 4px 20px;
  padding: 12px 22px;
  border-top: 1px solid var(--vp-c-divider);
}

.gateway figcaption b {
  margin-right: 8px;
  color: var(--vp-c-text-1);
}

@container (max-width: 570px) {
  .topology {
    grid-template-columns: 1fr;
    justify-items: center;
    gap: 0;
    padding: 14px;
  }

  .device {
    display: flex;
    flex-wrap: wrap;
    align-items: baseline;
    justify-content: center;
    gap: 2px 8px;
  }

  .controller {
    padding: 6px 10px;
  }

  .bus {
    width: 14px;
    margin: 10px 0;
    transform: rotate(90deg);
  }

  .flows {
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 12px;
    padding: 16px 12px;
  }

  .lane {
    display: flex;
    flex-direction: column;
  }

  .lane-heading {
    flex-direction: column;
    gap: 4px;
  }

  .gateway .steps {
    display: grid;
    flex: 1;
    grid-template-rows: repeat(4, 1fr);
    gap: 18px;
  }

  .gateway .steps li {
    padding: 9px;
  }

  .gateway .steps li:not(:last-child)::after {
    inset: 100% 0 auto;
    width: auto;
    line-height: 20px;
    transform: none;
    content: '↓';
  }

  .gateway figcaption {
    padding: 10px 12px;
  }
}
</style>
