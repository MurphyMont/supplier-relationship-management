<script setup>
import { computed, nextTick, onMounted, ref, watch } from "vue";
import rawSvg from "../assets/procurement-diagram.svg?raw";

const svgHost = ref(null);
const selectedNode = ref(null);
const selectedScenario = ref("performance-improvement");
const simulationMode = ref(false);

const svgMarkup = computed(() => rawSvg);

const nodeIds = [
  "SP",
  "LLM",
  "PD",
  "CE",
  "SS",
  "CL",
  "SU",
  "RQ",
  "SR",
  "OE",
  "DS",
];

const scenarios = {
  "performance-improvement": {
    title: "Performance Improvement",
    focusNodes: ["SP", "LLM", "SU", "RQ"],
    focusEdges: [
      "L_SP_LLM_0",
      "L_SP_LLM_1",
      "L_SP_LLM_2",
      "L_LLM_SU_0",
      "L_SU_RQ_0",
      "L_SU_SP_0",
      "L_RQ_SP_0",
    ],
  },

  "procurement-decision": {
    title: "Procurement Decision",
    focusNodes: ["PD", "CE", "SS", "LLM", "CL", "SR", "OE", "DS"],
    focusEdges: [
      "L_LLM_PD_0",
      "L_LLM_PD_2",
      "L_PD_CE_0",
      "L_CE_PD_0",
      "L_PD_SS_0",
      "L_SS_CL_0",
      "L_LLM_CL_0",
      "L_SS_SR_0",
      "L_SR_OE_0",
      "L_SS_OE_0",
      "L_OE_DS_0",
      "L_DS_OE_0",
      "L_LLM_DS_0",
    ],
  },
};

const currentScenario = computed(() => scenarios[selectedScenario.value]);

const scenarioDescription = computed(() => {
  if (!simulationMode.value) return "";

  if (selectedScenario.value === "performance-improvement") {
    return `LLM acts as an intelligent evaluation tool by analyzing supplier performance data such as KPIs, scorecards, ESG performance, and operational records. It helps identify patterns, weaknesses, and improvement opportunities faster than manual review.<br><br>

This improves supplier performance visibility, supports sustainability performance through early ESG risk detection, and strengthens relationship quality through clearer feedback, faster communication, and better collaboration.<br><br>

<b>Advantage:</b><br><br>

The main advantage is speed, consistency, and predictive support. LLM reduces manual analysis, improves benchmarking accuracy, and supports proactive supplier development, creating stronger and more strategic supplier relationships.<br><br>

<b>Disadvantage:</b><br><br>

The main disadvantage is dependence on data quality. Incomplete or biased data can lead to wrong recommendations and reduced supplier trust. Over-reliance on automation may also weaken human judgment in relationship management and negotiations.`;
  }

  if (selectedScenario.value === "procurement-decision") {
    return `LLM supports procurement decisions by analyzing spend data, supplier contracts, optimization opportunities, strategic sourcing information, compliance records, and risk indicators. It helps improve decision-making across cost efficiency, supplier selection, compliance, supplier risk, operational efficiency, and demand-supply alignment.<br><br>

This improves cost control, supplier selection, compliance, lower supplier risk, and more stable operations. It allows procurement to move from reactive purchasing to more strategic sourcing.<br><br>

<b>Advantage:</b><br><br>

The main advantage is better decision quality across the procurement chain. LLM improves visibility across cost, compliance, supplier risk, and operations, helping managers make faster and more accurate decisions.<br><br>

<b>Disadvantage:</b><br><br>

The main disadvantage is reduced flexibility and over-standardization. If procurement depends too much on LLM recommendations, suppliers may be selected too mechanically, reducing human judgment, supplier trust, and long-term strategic relationships.`;
  }

  return "";
});

function getSvgRoot() {
  return svgHost.value?.querySelector("svg") || null;
}

function clearClasses(root) {
  root
    .querySelectorAll(".is-active-node")
    .forEach((el) => el.classList.remove("is-active-node"));
  root
    .querySelectorAll(".is-active-edge")
    .forEach((el) => el.classList.remove("is-active-edge"));
  root
    .querySelectorAll(".is-dimmed")
    .forEach((el) => el.classList.remove("is-dimmed"));
  root
    .querySelectorAll(".is-scenario-node")
    .forEach((el) => el.classList.remove("is-scenario-node"));
  root
    .querySelectorAll(".is-scenario-edge")
    .forEach((el) => el.classList.remove("is-scenario-edge"));
}

function getConnectedEdgeIds(root, nodeId) {
  const edges = root.querySelectorAll("path.flowchart-link[data-id]");
  const connected = [];

  edges.forEach((edge) => {
    const edgeId = edge.getAttribute("data-id");
    if (!edgeId) return;

    const parts = edgeId.split("_");
    if (parts.length < 4) return;

    const source = parts[1];
    const target = parts[2];

    if (source === nodeId || target === nodeId) {
      connected.push(edgeId);
    }
  });

  return connected;
}

function setAllEdgeLabelsVisible(root) {
  const allEdgeLabels = root.querySelectorAll("g.edgeLabel");
  allEdgeLabels.forEach((label) => {
    label.classList.remove("is-dimmed");
  });
}

function applyNodeSelection(root) {
  const activeNode = selectedNode.value;
  if (!activeNode) return;

  const activeEdges = getConnectedEdgeIds(root, activeNode);

  const allNodes = root.querySelectorAll("g.node[data-id]");
  allNodes.forEach((node) => {
    const id = node.getAttribute("data-id");
    if (id === activeNode) {
      node.classList.add("is-active-node");
    } else {
      node.classList.add("is-dimmed");
    }
  });

  const allEdges = root.querySelectorAll("path.flowchart-link[data-id]");
  allEdges.forEach((edge) => {
    const id = edge.getAttribute("data-id");
    if (activeEdges.includes(id)) {
      edge.classList.add("is-active-edge");
    } else {
      edge.classList.add("is-dimmed");
    }
  });

  setAllEdgeLabelsVisible(root);
}

function applyScenarioSelection(root) {
  const scenario = currentScenario.value;
  if (!scenario) return;

  const allNodes = root.querySelectorAll("g.node[data-id]");
  allNodes.forEach((node) => {
    const id = node.getAttribute("data-id");
    if (scenario.focusNodes.includes(id)) {
      node.classList.add("is-scenario-node");
    } else {
      node.classList.add("is-dimmed");
    }
  });

  const allEdges = root.querySelectorAll("path.flowchart-link[data-id]");
  allEdges.forEach((edge) => {
    const id = edge.getAttribute("data-id");
    const parts = id?.split("_") || [];

    if (parts.length >= 4) {
      const source = parts[1];
      const target = parts[2];

      const bothInsideScenario =
        scenario.focusNodes.includes(source) &&
        scenario.focusNodes.includes(target);

      const explicitlyIncluded = scenario.focusEdges.includes(id);

      if (bothInsideScenario || explicitlyIncluded) {
        edge.classList.add("is-scenario-edge");
      } else {
        edge.classList.add("is-dimmed");
      }
    } else {
      edge.classList.add("is-dimmed");
    }
  });

  setAllEdgeLabelsVisible(root);
}

function applyHighlights() {
  const root = getSvgRoot();
  if (!root) return;

  clearClasses(root);

  if (simulationMode.value) {
    applyScenarioSelection(root);
    return;
  }

  applyNodeSelection(root);
}

function bindNodeClicks() {
  const root = getSvgRoot();
  if (!root) return;

  const nodes = root.querySelectorAll("g.node[data-id]");
  nodes.forEach((node) => {
    const id = node.getAttribute("data-id");
    if (!id || !nodeIds.includes(id)) return;

    node.style.cursor = "pointer";
    node.onclick = () => {
      simulationMode.value = false;
      selectedNode.value = selectedNode.value === id ? null : id;
    };
  });
}

async function initSvg() {
  await nextTick();
  bindNodeClicks();
  applyHighlights();
}

function runScenario() {
  selectedNode.value = null;
  simulationMode.value = true;
  applyHighlights();
}

function exitScenario() {
  simulationMode.value = false;
  applyHighlights();
}

onMounted(async () => {
  await initSvg();
});

watch(svgMarkup, async () => {
  await initSvg();
});

watch([selectedNode, simulationMode, selectedScenario], async () => {
  await nextTick();
  applyHighlights();
});
</script>

<template>
  <div class="page">
    <aside class="sidebar">
      <h2>LLM in Supplier Relationship Management</h2>

      <label class="field-label" for="scenario-select">Choose scenario</label>
      <select id="scenario-select" v-model="selectedScenario" class="select">
        <option value="performance-improvement">Performance Improvement</option>
        <option value="procurement-decision">Procurement Decision</option>
      </select>

      <div class="button-row">
        <button class="primary-btn" @click="runScenario">Run simulation</button>
        <button
          class="secondary-btn"
          @click="exitScenario"
          :disabled="!simulationMode"
        >
          Exit simulation
        </button>
      </div>
    </aside>

    <main class="diagram-area">
      <div class="svg-host" ref="svgHost" v-html="svgMarkup" />
    </main>

    <section
      v-if="simulationMode && scenarioDescription"
      class="description-panel"
    >
      <h3>{{ currentScenario.title }}</h3>
      <div class="description-box" v-html="scenarioDescription" />
    </section>
  </div>
</template>

<style scoped>
.page {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  background: #f3f3f3;
}

.sidebar {
  flex-shrink: 0;
  padding: 8px 16px 4px;
  background: #fafafa;
  border-bottom: 1px solid #ddd;
  font-family: Arial, sans-serif;
}

.sidebar h2 {
  margin: 0 0 6px;
  font-size: 20px;
}

.field-label {
  display: block;
  margin-bottom: 5px;
  font-size: 13px;
  font-weight: 700;
}

.select {
  width: 100%;
  padding: 8px 10px;
  border: 1px solid #cfcfcf;
  border-radius: 8px;
  background: white;
  margin-bottom: 8px;
  font-size: 14px;
}

.button-row {
  display: flex;
  gap: 8px;
  margin-bottom: 0;
  flex-wrap: wrap;
}

.primary-btn,
.secondary-btn {
  padding: 8px 12px;
  border-radius: 8px;
  border: 1px solid #cfcfcf;
  cursor: pointer;
  background: white;
  font-size: 13px;
}

.primary-btn {
  background: #111;
  color: white;
  border-color: #111;
}

.secondary-btn:disabled {
  opacity: 0.45;
  cursor: not-allowed;
}

.diagram-area {
  padding: 0 8px 8px;
  display: flex;
  align-items: flex-start;
  justify-content: center;
}

.svg-host {
  width: 100%;
  display: flex;
  align-items: flex-start;
  justify-content: center;
}

.svg-host :deep(svg) {
  width: 100%;
  height: auto;
  display: block;
  background: white;
  object-fit: contain;
}

.description-panel {
  padding: 8px 16px 16px;
  background: #f3f3f3;
  font-family: Arial, sans-serif;
}

.description-panel h3 {
  margin: 0 0 8px;
  font-size: 18px;
}

.description-box {
  width: 100%;
  min-height: 230px;
  padding: 16px;
  font-size: 14px;
  line-height: 1.6;
  border: 1px solid #cfcfcf;
  border-radius: 8px;
  background: white;
  box-sizing: border-box;
  white-space: normal;
}

/* manual node mode */
.svg-host :deep(g.node.is-active-node rect),
.svg-host :deep(g.node.is-active-node polygon),
.svg-host :deep(g.node.is-active-node path) {
  stroke: #ff6a00 !important;
  stroke-width: 4px !important;
}

.svg-host :deep(path.flowchart-link.is-active-edge) {
  stroke: #ff6a00 !important;
  stroke-width: 4px !important;
}

/* scenario mode */
.svg-host :deep(g.node.is-scenario-node rect),
.svg-host :deep(g.node.is-scenario-node polygon),
.svg-host :deep(g.node.is-scenario-node path) {
  stroke: #2563eb !important;
  stroke-width: 4px !important;
}

.svg-host :deep(path.flowchart-link.is-scenario-edge) {
  stroke: #2563eb !important;
  stroke-width: 4px !important;
}

.svg-host :deep(g.node.is-dimmed),
.svg-host :deep(path.flowchart-link.is-dimmed) {
  opacity: 0.18 !important;
}

.svg-host :deep(g.edgeLabel) {
  opacity: 1 !important;
}
</style>
