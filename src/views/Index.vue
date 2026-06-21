<template>
  <div class="island-container">
    <div class="island-header">
      <h1>🏝️ 海岛生存</h1>
      <p>在荒岛上建立你的生存基地</p>
    </div>
    
    <div class="island-main">
      <div class="stats-panel">
        <div class="stat-card">
          <div class="stat-icon">🍖</div>
          <div class="stat-content">
            <div class="stat-number">{{ resources.food }}</div>
            <div class="stat-label">食物</div>
          </div>
        </div>
        
        <div class="stat-card">
          <div class="stat-icon">💧</div>
          <div class="stat-content">
            <div class="stat-number">{{ resources.water }}</div>
            <div class="stat-label">淡水</div>
          </div>
        </div>
        
        <div class="stat-card">
          <div class="stat-icon">🪵</div>
          <div class="stat-content">
            <div class="stat-number">{{ resources.wood }}</div>
            <div class="stat-label">木材</div>
          </div>
        </div>
        
        <div class="stat-card">
          <div class="stat-icon">⛏️</div>
          <div class="stat-content">
            <div class="stat-number">{{ resources.stone }}</div>
            <div class="stat-label">石头</div>
          </div>
        </div>
      </div>
      
      <div class="actions-panel">
        <h3>📋 可执行操作</h3>
        
        <div class="action-grid">
          <div class="action-card" @click="gatherFood">
            <div class="action-icon">🍓</div>
            <div class="action-title">采集食物</div>
            <div class="action-desc">在岛上寻找可食用的果实和动物</div>
            <div class="action-time">耗时: 30秒</div>
          </div>
          
          <div class="action-card" @click="collectWater">
            <div class="action-icon">💧</div>
            <div class="action-title">收集淡水</div>
            <div class="action-desc">收集雨水或净化海水</div>
            <div class="action-time">耗时: 1分钟</div>
          </div>
          
          <div class="action-card" @click="chopWood">
            <div class="action-icon">🪓</div>
            <div class="action-title">砍伐木材</div>
            <div class="action-desc">砍伐树木获取木材资源</div>
            <div class="action-time">耗时: 2分钟</div>
          </div>
          
          <div class="action-card" @click="mineStone">
            <div class="action-icon">⛏️</div>
            <div class="action-title">挖掘石头</div>
            <div class="action-desc">在岛上挖掘石头资源</div>
            <div class="action-time">耗时: 3分钟</div>
          </div>
          
          <div class="action-card" @click="buildShelter">
            <div class="action-icon">🏠</div>
            <div class="action-title">建造庇护所</div>
            <div class="action-desc">建造一个安全的住所</div>
            <div class="action-cost">需要: 50木材, 30石头</div>
          </div>
          
          <div class="action-card" @click="craftTools">
            <div class="action-icon">🔨</div>
            <div class="action-title">制作工具</div>
            <div class="action-desc">制作更高效的生存工具</div>
            <div class="action-cost">需要: 20木材, 10石头</div>
          </div>
        </div>
      </div>
      
      <div class="map-panel">
        <h3>🗺️ 海岛地图</h3>
        <div class="map-container">
          <div class="map-grid">
            <div v-for="(cell, index) in mapGrid" :key="index" 
                 :class="['map-cell', cell.type, { explored: cell.explored, exploring: exploreState.targetIndex === index }]"
                 @click="exploreCell(index)">
              {{ cell.icon }}
            </div>
          </div>
          <div class="map-legend">
            <div class="legend-item">
              <span class="legend-icon">🌳</span>
              <span>森林</span>
            </div>
            <div class="legend-item">
              <span class="legend-icon">🏔️</span>
              <span>山地</span>
            </div>
            <div class="legend-item">
              <span class="legend-icon">🌊</span>
              <span>海洋</span>
            </div>
            <div class="legend-item">
              <span class="legend-icon">🏠</span>
              <span>营地</span>
            </div>
          </div>
        </div>
      </div>
    </div>
    
    <div class="message-log">
      <h3>📜 生存日志</h3>
      <div class="log-list">
        <div v-for="(msg, index) in messageLog" :key="index" class="log-item">
          <span class="log-time">{{ msg.time }}</span>
          <span class="log-content">{{ msg.content }}</span>
        </div>
      </div>
    </div>

    <div v-if="exploreStage !== 'idle'" class="explore-overlay" @click.self="closeExplore">
      <div class="explore-dialog">
        <div class="explore-header">
          <div class="explore-steps">
            <div :class="['step', { active: exploreStage === 'prepare', done: ['journey', 'review'].includes(exploreStage) }]">
              <span class="step-num">1</span>
              <span class="step-label">出发准备</span>
            </div>
            <div class="step-line" :class="{ active: exploreStage !== 'prepare' }"></div>
            <div :class="['step', { active: exploreStage === 'journey', done: exploreStage === 'review' }]">
              <span class="step-num">2</span>
              <span class="step-label">途中抉择</span>
            </div>
            <div class="step-line" :class="{ active: exploreStage === 'review' }"></div>
            <div :class="['step', { active: exploreStage === 'review' }]">
              <span class="step-num">3</span>
              <span class="step-label">返程复盘</span>
            </div>
          </div>
          <button class="close-btn" @click="closeExplore">✕</button>
        </div>

        <div class="explore-body">
          <div v-if="exploreStage === 'prepare'" class="prepare-stage">
            <div class="target-info">
              <div class="target-icon">{{ exploreState.targetCell.icon }}</div>
              <div class="target-detail">
                <h3>{{ terrainConfig[exploreState.targetCell.type].name }}</h3>
                <p>{{ terrainConfig[exploreState.targetCell.type].description }}</p>
                <div class="risk-bar">
                  <span class="risk-label">危险等级</span>
                  <div class="risk-dots">
                    <span v-for="i in 5" :key="i" 
                          :class="['dot', { filled: i <= terrainConfig[exploreState.targetCell.type].risk }]">●</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="supply-section">
              <h4>🎒 选择携带补给</h4>
              <div class="supply-items">
                <div class="supply-item">
                  <span class="supply-icon">🍖</span>
                  <div class="supply-control">
                    <span class="supply-name">食物</span>
                    <div class="counter">
                      <button @click="adjustSupply('food', -5)" :disabled="exploreState.supplies.food <= 0">−</button>
                      <span class="count">{{ exploreState.supplies.food }}</span>
                      <button @click="adjustSupply('food', 5)" :disabled="exploreState.supplies.food >= resources.food">+</button>
                    </div>
                    <span class="supply-available">可用: {{ resources.food }}</span>
                  </div>
                </div>
                <div class="supply-item">
                  <span class="supply-icon">💧</span>
                  <div class="supply-control">
                    <span class="supply-name">淡水</span>
                    <div class="counter">
                      <button @click="adjustSupply('water', -5)" :disabled="exploreState.supplies.water <= 0">−</button>
                      <span class="count">{{ exploreState.supplies.water }}</span>
                      <button @click="adjustSupply('water', 5)" :disabled="exploreState.supplies.water >= resources.water">+</button>
                    </div>
                    <span class="supply-available">可用: {{ resources.water }}</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="estimate-section">
              <h4>📊 预估信息</h4>
              <div class="estimate-grid">
                <div class="estimate-item">
                  <span class="estimate-label">基础消耗</span>
                  <span class="estimate-value">🍖 {{ terrainConfig[exploreState.targetCell.type].baseCost.food }} / 💧 {{ terrainConfig[exploreState.targetCell.type].baseCost.water }}</span>
                </div>
                <div class="estimate-item">
                  <span class="estimate-label">预估事件数</span>
                  <span class="estimate-value">{{ terrainConfig[exploreState.targetCell.type].eventCount.min }} - {{ terrainConfig[exploreState.targetCell.type].eventCount.max }} 个</span>
                </div>
                <div class="estimate-item">
                  <span class="estimate-label">可能资源</span>
                  <span class="estimate-value">{{ terrainConfig[exploreState.targetCell.type].possibleRewards.map(r => resourceIcons[r]).join(' ') }}</span>
                </div>
              </div>
              <div class="warning-tip" v-if="totalSupplyNeeded > exploreState.supplies.food + exploreState.supplies.water">
                ⚠️ 携带补给可能不足，建议增加
              </div>
            </div>

            <div class="explore-footer">
              <button class="btn-secondary" @click="closeExplore">取消</button>
              <button class="btn-primary" @click="startJourney" :disabled="exploreState.supplies.food === 0 && exploreState.supplies.water === 0">
                🚶 出发探索
              </button>
            </div>
          </div>

          <div v-else-if="exploreStage === 'journey'" class="journey-stage">
            <div class="journey-progress">
              <div class="progress-header">
                <span>探索进度</span>
                <span>{{ exploreState.currentEventIndex + 1 }} / {{ exploreState.events.length }}</span>
              </div>
              <div class="progress-bar">
                <div class="progress-fill" :style="{ width: ((exploreState.currentEventIndex + 1) / exploreState.events.length * 100) + '%' }"></div>
              </div>
            </div>

            <div class="journey-supplies">
              <div class="supply-status">
                <span class="supply-icon">🍖</span>
                <span>剩余食物: {{ exploreState.supplies.food }}</span>
              </div>
              <div class="supply-status">
                <span class="supply-icon">💧</span>
                <span>剩余淡水: {{ exploreState.supplies.water }}</span>
              </div>
            </div>

            <div v-if="currentEvent" class="event-card">
              <div class="event-icon">{{ currentEvent.icon }}</div>
              <h4 class="event-title">{{ currentEvent.title }}</h4>
              <p class="event-desc">{{ currentEvent.description }}</p>
              <div class="event-choices">
                <button v-for="(choice, idx) in currentEvent.choices" :key="idx" 
                        class="choice-btn" 
                        @click="makeChoice(idx)">
                  <span class="choice-text">{{ choice.text }}</span>
                  <span class="choice-hint">{{ choice.hint }}</span>
                </button>
              </div>
            </div>

            <div class="journey-log">
              <h5>📝 本次探索记录</h5>
              <div class="mini-log">
                <div v-for="(log, idx) in exploreState.journeyLog" :key="idx" 
                     :class="['mini-log-item', log.type]">
                  {{ log.content }}
                </div>
                <div v-if="exploreState.journeyLog.length === 0" class="mini-log-empty">
                  探索刚刚开始...
                </div>
              </div>
            </div>
          </div>

          <div v-else-if="exploreStage === 'review'" class="review-stage">
            <div class="review-header">
              <div class="result-icon">{{ exploreState.survived ? '🎉' : '💀' }}</div>
              <h3>{{ exploreState.survived ? '探索成功！' : '探索失败...' }}</h3>
              <p>{{ exploreState.survived ? '你平安返回了营地' : '你在途中耗尽了补给，勉强逃回' }}</p>
            </div>

            <div class="review-section">
              <h4>📦 资源结算</h4>
              <div class="review-grid">
                <div class="review-item">
                  <span class="review-label">消耗食物</span>
                  <span class="review-value negative">-{{ exploreState.usedSupplies.food }}</span>
                </div>
                <div class="review-item">
                  <span class="review-label">消耗淡水</span>
                  <span class="review-value negative">-{{ exploreState.usedSupplies.water }}</span>
                </div>
                <div v-for="(amount, res) in exploreState.gainedResources" :key="res" class="review-item">
                  <span class="review-label">获得{{ resourceNames[res] }}</span>
                  <span class="review-value positive">+{{ amount }}</span>
                </div>
                <div v-if="Object.keys(exploreState.gainedResources).length === 0" class="review-item">
                  <span class="review-label">获得资源</span>
                  <span class="review-value">无</span>
                </div>
              </div>
              <div class="net-result">
                <span>净收益:</span>
                <span :class="{ positive: netGain > 0, negative: netGain < 0 }">
                  {{ netGain > 0 ? '+' : '' }}{{ netGain }}
                </span>
              </div>
            </div>

            <div class="review-section">
              <h4>📜 探索日志</h4>
              <div class="review-log">
                <div v-for="(log, idx) in exploreState.journeyLog" :key="idx" 
                     :class="['review-log-item', log.type]">
                  <span class="log-step">{{ idx + 1 }}.</span>
                  <span>{{ log.content }}</span>
                </div>
              </div>
            </div>

            <div class="explore-footer">
              <button class="btn-primary" @click="finishExplore">
                ✅ 完成探索
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue';
import { ElMessage } from 'element-plus';

const resources = ref({
  food: 100,
  water: 100,
  wood: 100,
  stone: 100
});

const messageLog = ref([
  { time: '00:00', content: '你来到了一个荒岛，开始你的生存之旅吧！' }
]);

const mapGrid = ref([
  { type: 'forest', icon: '🌳', explored: true },
  { type: 'forest', icon: '🌳', explored: true },
  { type: 'mountain', icon: '🏔️', explored: false },
  { type: 'ocean', icon: '🌊', explored: false },
  { type: 'camp', icon: '🏠', explored: true },
  { type: 'forest', icon: '🌳', explored: false },
  { type: 'ocean', icon: '🌊', explored: false },
  { type: 'mountain', icon: '🏔️', explored: false },
  { type: 'forest', icon: '🌳', explored: false }
]);

const resourceIcons = {
  food: '🍖',
  water: '💧',
  wood: '🪵',
  stone: '⛏️'
};

const resourceNames = {
  food: '食物',
  water: '淡水',
  wood: '木材',
  stone: '石头'
};

const terrainConfig = {
  forest: {
    name: '茂密森林',
    description: '高大的树木遮天蔽日，林中可能藏有果实、木材，也可能有野兽出没。',
    risk: 2,
    baseCost: { food: 10, water: 15 },
    eventCount: { min: 2, max: 3 },
    possibleRewards: ['food', 'wood']
  },
  mountain: {
    name: '险峻山地',
    description: '岩石嶙峋的山路，蕴藏着丰富的石材，但攀爬需要大量体力。',
    risk: 4,
    baseCost: { food: 20, water: 20 },
    eventCount: { min: 3, max: 4 },
    possibleRewards: ['stone', 'wood']
  },
  ocean: {
    name: '海岸边',
    description: '潮起潮落的海滩，可以捕捞海鲜和收集淡水，但要注意潮汐。',
    risk: 3,
    baseCost: { food: 15, water: 10 },
    eventCount: { min: 2, max: 3 },
    possibleRewards: ['food', 'water']
  },
  camp: {
    name: '营地',
    description: '你的安全基地，无需探索。',
    risk: 0,
    baseCost: { food: 0, water: 0 },
    eventCount: { min: 0, max: 0 },
    possibleRewards: []
  }
};

const eventPool = {
  forest: [
    {
      icon: '🍓',
      title: '发现野果丛',
      description: '你发现了一丛长满红色果实的灌木，但旁边有蜂巢在嗡嗡作响。',
      choices: [
        { text: '小心采摘', hint: '稳妥获取少量食物', result: { food: [10, 20], water: [0, 0], wood: [0, 0], stone: [0, 0], risk: 0.1, riskLoss: { food: 5, water: 5 }, log: '你小心翼翼地摘下了一些野果' } },
        { text: '冒险多摘', hint: '可能收获更多但有风险', result: { food: [25, 40], water: [0, 0], wood: [0, 0], stone: [0, 0], risk: 0.4, riskLoss: { food: 15, water: 10 }, log: '你冒险深入丛中，收获颇丰' } },
        { text: '放弃离开', hint: '安全第一', result: { food: [0, 0], water: [0, 0], wood: [0, 0], stone: [0, 0], risk: 0, riskLoss: {}, log: '你决定不冒险，继续前进' } }
      ]
    },
    {
      icon: '🌲',
      title: '倒下的大树',
      description: '一棵粗壮的大树横在路中央，看起来可以获取不少木材。',
      choices: [
        { text: '徒手掰取树枝', hint: '少量木材，消耗食物', result: { food: [-5, -5], water: [0, 0], wood: [8, 15], stone: [0, 0], risk: 0.05, riskLoss: { food: 5 }, log: '你掰下了一些可用的树枝' } },
        { text: '仔细拆解树干', hint: '大量木材，消耗更多', result: { food: [-15, -15], water: [-10, -10], wood: [25, 40], stone: [0, 0], risk: 0.15, riskLoss: { food: 10, water: 5 }, log: '你花了不少功夫拆解树干' } },
        { text: '绕道而行', hint: '节省体力', result: { food: [0, 0], water: [-5, -5], wood: [0, 0], stone: [0, 0], risk: 0, riskLoss: {}, log: '你选择绕道，节省了体力' } }
      ]
    },
    {
      icon: '🐗',
      title: '野猪出没',
      description: '一头野猪正在前方觅食，它似乎没有注意到你。',
      choices: [
        { text: '尝试捕猎', hint: '高风险高回报', result: { food: [30, 60], water: [-10, -10], wood: [0, 0], stone: [0, 0], risk: 0.5, riskLoss: { food: 20, water: 15 }, log: '你与野猪搏斗，拼尽全力' } },
        { text: '悄悄跟踪', hint: '可能找到它的巢穴', result: { food: [10, 25], water: [-5, -5], wood: [0, 0], stone: [0, 0], risk: 0.25, riskLoss: { food: 10 }, log: '你跟踪野猪发现了一些食物痕迹' } },
        { text: '安静躲避', hint: '安全但无收获', result: { food: [0, 0], water: [-3, -3], wood: [0, 0], stone: [0, 0], risk: 0, riskLoss: {}, log: '你屏住呼吸等野猪离开' } }
      ]
    },
    {
      icon: '🍄',
      title: '奇特的蘑菇',
      description: '地上长着一片颜色鲜艳的蘑菇，看起来很诱人但可能有毒。',
      choices: [
        { text: '采摘尝试', hint: '可能是美味也可能中毒', result: { food: [15, 30], water: [0, 0], wood: [0, 0], stone: [0, 0], risk: 0.35, riskLoss: { food: 20, water: 10 }, log: '你尝了一些蘑菇，味道...很特别' } },
        { text: '只采确认安全的', hint: '稳妥少量获取', result: { food: [5, 12], water: [0, 0], wood: [0, 0], stone: [0, 0], risk: 0.05, riskLoss: { food: 5 }, log: '你只采了那些你认识的蘑菇' } },
        { text: '不碰为妙', hint: '安全第一', result: { food: [0, 0], water: [0, 0], wood: [0, 0], stone: [0, 0], risk: 0, riskLoss: {}, log: '你决定不拿自己的生命开玩笑' } }
      ]
    }
  ],
  mountain: [
    {
      icon: '⛏️',
      title: '裸露的矿石',
      description: '岩壁上露出了一些石块，似乎可以敲下来。',
      choices: [
        { text: '仔细开采', hint: '大量石头，消耗大', result: { food: [-10, -10], water: [-15, -15], wood: [0, 0], stone: [25, 45], risk: 0.2, riskLoss: { food: 10, water: 10 }, log: '你仔细开采，收获了大量石材' } },
        { text: '简单敲取', hint: '少量石头', result: { food: [-3, -3], water: [-5, -5], wood: [0, 0], stone: [8, 18], risk: 0.05, riskLoss: { stone: 5 }, log: '你敲下了一些表面的石头' } },
        { text: '标记位置离开', hint: '下次带工具来', result: { food: [0, 0], water: [0, 0], wood: [0, 0], stone: [0, 0], risk: 0, riskLoss: {}, log: '你记下了这个位置，准备下次再来' } }
      ]
    },
    {
      icon: '🪨',
      title: '滑坡路段',
      description: '前方发生了小型滑坡，需要想办法通过。',
      choices: [
        { text: '徒手攀爬', hint: '消耗大但能捡石头', result: { food: [-15, -15], water: [-15, -15], wood: [0, 0], stone: [15, 30], risk: 0.4, riskLoss: { food: 15, water: 15 }, log: '你艰难地爬过滑坡，顺便捡了些石头' } },
        { text: '寻找绕行', hint: '消耗少但费时间', result: { food: [-5, -5], water: [-10, -10], wood: [0, 0], stone: [0, 0], risk: 0.05, riskLoss: { water: 5 }, log: '你绕了远路，但平安通过' } },
        { text: '等待松动稳定', hint: '消耗水但安全', result: { food: [0, 0], water: [-8, -8], wood: [0, 0], stone: [5, 10], risk: 0, riskLoss: {}, log: '你等了一会儿，捡了些滚落的碎石' } }
      ]
    },
    {
      icon: '🏔️',
      title: '高处的视野',
      description: '爬上这块岩石可以俯瞰周围，也许能发现资源点。',
      choices: [
        { text: '奋力攀登', hint: '消耗大可能有大发现', result: { food: [-10, -10], water: [-12, -12], wood: [10, 20], stone: [10, 20], risk: 0.3, riskLoss: { food: 15, water: 10 }, log: '你爬上高处，发现了周围的资源分布' } },
        { text: '谨慎观察', hint: '适度消耗', result: { food: [-3, -3], water: [-5, -5], wood: [0, 10], stone: [0, 10], risk: 0.1, riskLoss: { food: 5 }, log: '你观察了一会儿地形，有一些收获' } },
        { text: '不爬了', hint: '保存体力', result: { food: [0, 0], water: [0, 0], wood: [0, 0], stone: [0, 0], risk: 0, riskLoss: {}, log: '你决定不冒这个险' } }
      ]
    },
    {
      icon: '🌿',
      title: '山涧小溪',
      description: '山间有一条清澈的小溪，旁边长着一些杂草灌木。',
      choices: [
        { text: '大量取水', hint: '补水并采集植物', result: { food: [5, 15], water: [20, 35], wood: [0, 5], stone: [0, 0], risk: 0.05, riskLoss: { water: 5 }, log: '你痛快地喝够了水，还采了些可食用植物' } },
        { text: '只补充必需', hint: '简单补水', result: { food: [0, 0], water: [10, 18], wood: [0, 0], stone: [0, 0], risk: 0, riskLoss: {}, log: '你补了一些水，继续赶路' } },
        { text: '顺流而下探索', hint: '可能有更多发现', result: { food: [10, 20], water: [15, 25], wood: [5, 15], stone: [0, 10], risk: 0.2, riskLoss: { food: 10, water: 5 }, log: '你沿着小溪走，有了不少发现' } }
      ]
    }
  ],
  ocean: [
    {
      icon: '🐟',
      title: '浅滩鱼群',
      description: '退潮后，一些鱼被困在浅滩的水洼里。',
      choices: [
        { text: '全力捕捞', hint: '大量食物消耗淡水', result: { food: [30, 50], water: [-15, -15], wood: [0, 0], stone: [0, 0], risk: 0.2, riskLoss: { food: 10, water: 10 }, log: '你花了不少力气抓了很多鱼' } },
        { text: '轻松捡拾', hint: '稳妥获取', result: { food: [10, 22], water: [-5, -5], wood: [0, 0], stone: [0, 0], risk: 0.05, riskLoss: { food: 5 }, log: '你捡了几条容易到手的鱼' } },
        { text: '制作简易鱼叉', hint: '消耗木材换食物', result: { food: [20, 35], water: [-5, -5], wood: [-10, -10], stone: [0, 0], risk: 0.1, riskLoss: { wood: 5 }, log: '你用木材做了鱼叉，效率提高了' } }
      ]
    },
    {
      icon: '💧',
      title: '雨水坑',
      description: '海边岩石上有几个积满雨水的坑洼。',
      choices: [
        { text: '全部收集', hint: '大量淡水', result: { food: [0, 0], water: [25, 45], wood: [0, 0], stone: [0, 0], risk: 0.1, riskLoss: { water: 10 }, log: '你仔细收集了所有雨水' } },
        { text: '优先取干净的', hint: '稳妥补水', result: { food: [0, 0], water: [12, 25], wood: [0, 0], stone: [0, 0], risk: 0, riskLoss: {}, log: '你只取了看起来干净的雨水' } },
        { text: '顺便看看周围', hint: '可能有贝类', result: { food: [5, 15], water: [10, 20], wood: [0, 0], stone: [0, 0], risk: 0.1, riskLoss: { water: 5 }, log: '你在水坑附近捡到了一些贝类' } }
      ]
    },
    {
      icon: '🌊',
      title: '潮汐到来',
      description: '潮水正在上涨，有一些漂流物被冲上岸。',
      choices: [
        { text: '冒险下海捞取', hint: '可能收获大但危险', result: { food: [15, 30], water: [5, 15], wood: [10, 25], stone: [0, 0], risk: 0.45, riskLoss: { food: 20, water: 15 }, log: '你冲进齐腰的海水中捞取漂流物' } },
        { text: '在岸边捡拾', hint: '安全获取', result: { food: [5, 12], water: [0, 0], wood: [5, 15], stone: [0, 5], risk: 0.05, riskLoss: { food: 3 }, log: '你在岸边捡到了一些冲上来的东西' } },
        { text: '等潮水退去', hint: '消耗时间和水', result: { food: [0, 0], water: [-5, -5], wood: [0, 0], stone: [0, 0], risk: 0, riskLoss: {}, log: '你决定等潮水退去再说' } }
      ]
    },
    {
      icon: '🦀',
      title: '螃蟹洞',
      description: '沙滩上有很多螃蟹洞，它们似乎在觅食。',
      choices: [
        { text: '挖洞抓蟹', hint: '消耗体力换食物', result: { food: [20, 35], water: [-10, -10], wood: [0, 0], stone: [0, 0], risk: 0.15, riskLoss: { food: 8, water: 5 }, log: '你挖开沙子，抓到不少螃蟹' } },
        { text: '设置陷阱', hint: '消耗木材效率高', result: { food: [15, 28], water: [-3, -3], wood: [-8, -8], stone: [0, 0], risk: 0.05, riskLoss: { wood: 3 }, log: '你用简单的陷阱捕获了一些螃蟹' } },
        { text: '徒手抓几只', hint: '少量收获', result: { food: [5, 12], water: [-2, -2], wood: [0, 0], stone: [0, 0], risk: 0.1, riskLoss: { food: 3 }, log: '你眼疾手快抓了几只' } }
      ]
    }
  ]
};

const exploreStage = ref('idle');

const exploreState = ref({
  targetIndex: null,
  targetCell: null,
  supplies: { food: 0, water: 0 },
  usedSupplies: { food: 0, water: 0 },
  gainedResources: {},
  events: [],
  currentEventIndex: 0,
  journeyLog: [],
  survived: true
});

const currentEvent = computed(() => {
  if (exploreStage.value !== 'journey') return null;
  return exploreState.value.events[exploreState.value.currentEventIndex] || null;
});

const totalSupplyNeeded = computed(() => {
  if (!exploreState.value.targetCell) return 0;
  const cfg = terrainConfig[exploreState.value.targetCell.type];
  return cfg.baseCost.food + cfg.baseCost.water + cfg.eventCount.max * 10;
});

const netGain = computed(() => {
  let total = 0;
  total -= exploreState.value.usedSupplies.food;
  total -= exploreState.value.usedSupplies.water;
  for (const key in exploreState.value.gainedResources) {
    total += exploreState.value.gainedResources[key];
  }
  return total;
});

const addMessage = (content) => {
  const now = new Date();
  const time = `${now.getHours().toString().padStart(2, '0')}:${now.getMinutes().toString().padStart(2, '0')}`;
  messageLog.value.push({ time, content });
  if (messageLog.value.length > 20) {
    messageLog.value.shift();
  }
};

const performAction = (name, cost, gain, time) => {
  for (const [resource, amount] of Object.entries(cost)) {
    if (resources.value[resource] < amount) {
      ElMessage.error(`资源不足，无法${name}`);
      return false;
    }
  }
  
  for (const [resource, amount] of Object.entries(cost)) {
    resources.value[resource] -= amount;
  }
  
  addMessage(`开始${name}...`);
  
  setTimeout(() => {
    for (const [resource, amount] of Object.entries(gain)) {
      resources.value[resource] += amount;
    }
    const gainStr = Object.entries(gain).map(([k, v]) => `${v}${resourceNames[k]}`).join('、');
    addMessage(`${name}完成！获得了${gainStr || '成就'}`);
    ElMessage.success(`${name}完成！`);
  }, time);
  
  return true;
};

const gatherFood = () => {
  performAction('采集食物', {}, { food: 20 }, 30000);
};

const collectWater = () => {
  performAction('收集淡水', {}, { water: 30 }, 60000);
};

const chopWood = () => {
  performAction('砍伐木材', {}, { wood: 15 }, 120000);
};

const mineStone = () => {
  performAction('挖掘石头', {}, { stone: 10 }, 180000);
};

const buildShelter = () => {
  if (performAction('建造庇护所', { wood: 50, stone: 30 }, {}, 300000)) {
    addMessage('庇护所建造完成！你现在有了一个安全的住所。');
  }
};

const craftTools = () => {
  if (performAction('制作工具', { wood: 20, stone: 10 }, {}, 120000)) {
    addMessage('工具制作完成！你的工作效率提高了。');
  }
};

const exploreCell = (index) => {
  const cell = mapGrid.value[index];
  if (cell.type === 'camp') {
    ElMessage.info('这里是你的营地，无需探索');
    return;
  }
  if (cell.explored) {
    ElMessage.info('这个区域已经探索过了');
    return;
  }
  
  const cfg = terrainConfig[cell.type];
  exploreState.value = {
    targetIndex: index,
    targetCell: { ...cell },
    supplies: { 
      food: Math.min(cfg.baseCost.food + 10, resources.value.food),
      water: Math.min(cfg.baseCost.water + 10, resources.value.water)
    },
    usedSupplies: { food: 0, water: 0 },
    gainedResources: {},
    events: [],
    currentEventIndex: 0,
    journeyLog: [],
    survived: true
  };
  exploreStage.value = 'prepare';
};

const adjustSupply = (type, delta) => {
  const newValue = exploreState.value.supplies[type] + delta;
  if (newValue < 0) return;
  if (newValue > resources.value[type]) return;
  exploreState.value.supplies[type] = newValue;
};

const startJourney = () => {
  const cell = exploreState.value.targetCell;
  const cfg = terrainConfig[cell.type];
  
  resources.value.food -= exploreState.value.supplies.food;
  resources.value.water -= exploreState.value.supplies.water;
  
  exploreState.value.usedSupplies.food += cfg.baseCost.food;
  exploreState.value.usedSupplies.water += cfg.baseCost.water;
  exploreState.value.supplies.food -= cfg.baseCost.food;
  exploreState.value.supplies.water -= cfg.baseCost.water;
  
  if (exploreState.value.supplies.food < 0) exploreState.value.supplies.food = 0;
  if (exploreState.value.supplies.water < 0) exploreState.value.supplies.water = 0;
  
  exploreState.value.journeyLog.push({
    type: 'info',
    content: `进入${cfg.name}，消耗基础补给 🍖${cfg.baseCost.food} 💧${cfg.baseCost.water}`
  });
  
  if (exploreState.value.supplies.food <= 0 && exploreState.value.supplies.water <= 0) {
    addMessage('补给不够，还没开始就耗尽了！');
    goToReview(false);
    return;
  }
  
  const eventCount = Math.floor(
    Math.random() * (cfg.eventCount.max - cfg.eventCount.min + 1)
  ) + cfg.eventCount.min;
  
  const pool = eventPool[cell.type] || [];
  const shuffled = [...pool].sort(() => Math.random() - 0.5);
  exploreState.value.events = shuffled.slice(0, eventCount);
  
  addMessage(`出发探索${cfg.name}...`);
  exploreStage.value = 'journey';
};

const makeChoice = (choiceIdx) => {
  const event = currentEvent.value;
  const choice = event.choices[choiceIdx];
  const result = choice.result;
  
  let logContent = `【${event.title}】${choice.text}：`;
  let logType = 'info';
  
  const hitRisk = Math.random() < result.risk;
  
  if (hitRisk) {
    logType = 'danger';
    logContent += '遭遇意外！';
    const lossParts = [];
    for (const [res, amt] of Object.entries(result.riskLoss)) {
      exploreState.value.supplies[res] = Math.max(0, exploreState.value.supplies[res] - amt);
      exploreState.value.usedSupplies[res] = (exploreState.value.usedSupplies[res] || 0) + amt;
      lossParts.push(`${resourceIcons[res]}${amt}`);
    }
    if (lossParts.length > 0) {
      logContent += `损失 ${lossParts.join(' ')}`;
    }
  } else {
    const gainParts = [];
    const lossParts = [];
    
    for (const res of ['food', 'water', 'wood', 'stone']) {
      if (result[res]) {
        const [min, max] = result[res];
        const amount = Math.floor(Math.random() * (max - min + 1)) + min;
        
        if (amount > 0) {
          exploreState.value.gainedResources[res] = (exploreState.value.gainedResources[res] || 0) + amount;
          gainParts.push(`${resourceIcons[res]}+${amount}`);
        } else if (amount < 0) {
          const absAmount = Math.abs(amount);
          if (res === 'food' || res === 'water') {
            exploreState.value.supplies[res] = Math.max(0, exploreState.value.supplies[res] - absAmount);
            exploreState.value.usedSupplies[res] = (exploreState.value.usedSupplies[res] || 0) + absAmount;
          } else {
            exploreState.value.gainedResources[res] = (exploreState.value.gainedResources[res] || 0) - absAmount;
          }
          lossParts.push(`${resourceIcons[res]}${amount}`);
        }
      }
    }
    
    if (gainParts.length > 0) {
      logType = 'success';
      logContent += `获得 ${gainParts.join(' ')}`;
    }
    if (lossParts.length > 0) {
      logContent += ` 消耗 ${lossParts.join(' ')}`;
    }
    if (gainParts.length === 0 && lossParts.length === 0) {
      logContent += choice.log || '平安度过';
    }
  }
  
  exploreState.value.journeyLog.push({ type: logType, content: logContent });
  
  if (exploreState.value.supplies.food <= 0 && exploreState.value.supplies.water <= 0) {
    exploreState.value.journeyLog.push({
      type: 'danger',
      content: '⚠️ 补给耗尽，你必须立刻返回！'
    });
    setTimeout(() => goToReview(false), 800);
    return;
  }
  
  if (exploreState.value.currentEventIndex < exploreState.value.events.length - 1) {
    exploreState.value.currentEventIndex++;
  } else {
    setTimeout(() => goToReview(true), 600);
  }
};

const goToReview = (survived) => {
  exploreState.value.survived = survived;
  
  if (!survived) {
    for (const res in exploreState.value.gainedResources) {
      exploreState.value.gainedResources[res] = Math.floor(exploreState.value.gainedResources[res] * 0.5);
    }
    exploreState.value.journeyLog.push({
      type: 'warning',
      content: '由于补给耗尽，丢失了一半收获...'
    });
  }
  
  exploreStage.value = 'review';
};

const finishExplore = () => {
  for (const [res, amount] of Object.entries(exploreState.value.gainedResources)) {
    resources.value[res] = Math.max(0, (resources.value[res] || 0) + amount);
  }
  
  if (exploreState.value.survived) {
    mapGrid.value[exploreState.value.targetIndex].explored = true;
    const parts = Object.entries(exploreState.value.gainedResources)
      .map(([k, v]) => `${v}${resourceNames[k]}`).join('、');
    addMessage(`探索完成！获得了${parts || '资源'}`);
    ElMessage.success('探索完成！');
  } else {
    ElMessage.warning('勉强逃回，部分物资丢失了...');
    addMessage('探索失败，补给耗尽后勉强逃回营地');
  }
  
  closeExplore();
};

const closeExplore = () => {
  exploreStage.value = 'idle';
  exploreState.value = {
    targetIndex: null,
    targetCell: null,
    supplies: { food: 0, water: 0 },
    usedSupplies: { food: 0, water: 0 },
    gainedResources: {},
    events: [],
    currentEventIndex: 0,
    journeyLog: [],
    survived: true
  };
};

onMounted(() => {
  addMessage('欢迎来到海岛生存游戏！');
  setInterval(() => {
    resources.value.food -= 5;
    resources.value.water -= 5;
    
    if (resources.value.food <= 0 || resources.value.water <= 0) {
      resources.value.food = 100;
      resources.value.water = 100;
      resources.value.wood = 100;
      resources.value.stone = 100;
      addMessage('补给耗尽，重新开始游戏！');
      ElMessage.error('你的食物或水耗尽了，重新开始！');
    }
  }, 60000);
});
</script>

<style scoped>
.island-container {
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 20px;
}

.island-header {
  text-align: center;
  color: white;
  margin-bottom: 30px;
}

.island-header h1 {
  font-size: 48px;
  margin: 0 0 10px 0;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
}

.island-header p {
  font-size: 18px;
  margin: 0;
  opacity: 0.9;
}

.island-main {
  max-width: 1200px;
  margin: 0 auto;
}

.stats-panel {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 20px;
  margin-bottom: 30px;
}

.stat-card {
  background: white;
  border-radius: 12px;
  padding: 20px;
  display: flex;
  align-items: center;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.stat-icon {
  font-size: 48px;
  margin-right: 20px;
}

.stat-content {
  flex: 1;
}

.stat-number {
  font-size: 32px;
  font-weight: bold;
  color: #333;
  margin-bottom: 4px;
}

.stat-label {
  font-size: 14px;
  color: #666;
}

.actions-panel {
  background: white;
  border-radius: 12px;
  padding: 30px;
  margin-bottom: 30px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.actions-panel h3 {
  margin: 0 0 20px 0;
  font-size: 24px;
  color: #333;
}

.action-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 20px;
}

.action-card {
  background: #f8f9fa;
  border-radius: 8px;
  padding: 20px;
  cursor: pointer;
  transition: all 0.3s ease;
  border: 2px solid transparent;
}

.action-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 16px rgba(0, 0, 0, 0.1);
  border-color: #667eea;
}

.action-icon {
  font-size: 48px;
  margin-bottom: 12px;
}

.action-title {
  font-size: 18px;
  font-weight: bold;
  color: #333;
  margin-bottom: 8px;
}

.action-desc {
  font-size: 14px;
  color: #666;
  margin-bottom: 8px;
}

.action-time,
.action-cost {
  font-size: 12px;
  color: #999;
}

.map-panel {
  background: white;
  border-radius: 12px;
  padding: 30px;
  margin-bottom: 30px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.map-panel h3 {
  margin: 0 0 20px 0;
  font-size: 24px;
  color: #333;
}

.map-container {
  text-align: center;
}

.map-grid {
  display: grid;
  grid-template-columns: repeat(3, 100px);
  gap: 10px;
  justify-content: center;
  margin-bottom: 30px;
}

.map-cell {
  width: 100px;
  height: 100px;
  background: #f0f0f0;
  border-radius: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 40px;
  cursor: pointer;
  transition: all 0.3s ease;
  border: 2px solid #ddd;
}

.map-cell:hover {
  transform: scale(1.05);
  border-color: #667eea;
}

.map-cell.explored {
  background: #e8f4fa;
  border-color: #409eff;
}

.map-cell.exploring {
  animation: pulse 1.5s infinite;
  border-color: #ff9800;
  background: #fff3e0;
}

@keyframes pulse {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.08); }
}

.map-legend {
  display: flex;
  justify-content: center;
  gap: 30px;
  flex-wrap: wrap;
}

.legend-item {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 14px;
}

.legend-icon {
  font-size: 24px;
}

.message-log {
  background: white;
  border-radius: 12px;
  padding: 30px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  max-width: 1200px;
  margin: 0 auto;
}

.message-log h3 {
  margin: 0 0 20px 0;
  font-size: 24px;
  color: #333;
}

.log-list {
  max-height: 300px;
  overflow-y: auto;
  border: 1px solid #eee;
  border-radius: 8px;
  padding: 10px;
}

.log-item {
  display: flex;
  margin-bottom: 8px;
  padding: 8px;
  background: #f8f9fa;
  border-radius: 4px;
}

.log-time {
  font-weight: bold;
  color: #409eff;
  margin-right: 12px;
  min-width: 60px;
}

.log-content {
  flex: 1;
  color: #666;
}

.explore-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.6);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  padding: 20px;
}

.explore-dialog {
  background: white;
  border-radius: 16px;
  width: 100%;
  max-width: 600px;
  max-height: 90vh;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
}

.explore-header {
  padding: 20px 24px;
  border-bottom: 1px solid #eee;
  position: relative;
}

.explore-steps {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
}

.step {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
  opacity: 0.4;
}

.step.active {
  opacity: 1;
}

.step.done {
  opacity: 0.7;
}

.step-num {
  width: 32px;
  height: 32px;
  border-radius: 50%;
  background: #ddd;
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
  font-size: 14px;
}

.step.active .step-num {
  background: #667eea;
}

.step.done .step-num {
  background: #67c23a;
}

.step-label {
  font-size: 12px;
  color: #666;
}

.step.active .step-label {
  color: #667eea;
  font-weight: bold;
}

.step-line {
  width: 40px;
  height: 2px;
  background: #ddd;
  margin-bottom: 18px;
}

.step-line.active {
  background: #67c23a;
}

.close-btn {
  position: absolute;
  top: 16px;
  right: 20px;
  background: none;
  border: none;
  font-size: 20px;
  color: #999;
  cursor: pointer;
  padding: 4px 8px;
}

.close-btn:hover {
  color: #333;
}

.explore-body {
  flex: 1;
  overflow-y: auto;
  padding: 24px;
}

.explore-footer {
  padding: 16px 24px;
  border-top: 1px solid #eee;
  display: flex;
  justify-content: flex-end;
  gap: 12px;
}

.btn-primary,
.btn-secondary {
  padding: 10px 24px;
  border-radius: 8px;
  font-size: 14px;
  font-weight: bold;
  cursor: pointer;
  border: none;
  transition: all 0.2s;
}

.btn-primary {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
}

.btn-primary:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(102, 126, 234, 0.4);
}

.btn-primary:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.btn-secondary {
  background: #f0f0f0;
  color: #666;
}

.btn-secondary:hover {
  background: #e0e0e0;
}

.target-info {
  display: flex;
  gap: 20px;
  padding: 20px;
  background: #f8f9fa;
  border-radius: 12px;
  margin-bottom: 24px;
}

.target-icon {
  font-size: 64px;
  width: 80px;
  height: 80px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: white;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
}

.target-detail {
  flex: 1;
}

.target-detail h3 {
  margin: 0 0 8px 0;
  font-size: 20px;
  color: #333;
}

.target-detail p {
  margin: 0 0 12px 0;
  font-size: 14px;
  color: #666;
  line-height: 1.5;
}

.risk-bar {
  display: flex;
  align-items: center;
  gap: 10px;
}

.risk-label {
  font-size: 13px;
  color: #999;
}

.risk-dots .dot {
  color: #ddd;
  font-size: 14px;
  margin-right: 2px;
}

.risk-dots .dot.filled {
  color: #f56c6c;
}

.supply-section {
  margin-bottom: 24px;
}

.supply-section h4 {
  margin: 0 0 16px 0;
  font-size: 16px;
  color: #333;
}

.supply-items {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.supply-item {
  display: flex;
  align-items: center;
  gap: 16px;
  padding: 16px;
  background: #fafbfc;
  border-radius: 10px;
  border: 1px solid #eee;
}

.supply-icon {
  font-size: 32px;
}

.supply-control {
  flex: 1;
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 12px;
}

.supply-name {
  font-weight: bold;
  color: #333;
  min-width: 50px;
}

.counter {
  display: flex;
  align-items: center;
  gap: 0;
  background: white;
  border: 1px solid #ddd;
  border-radius: 6px;
  overflow: hidden;
}

.counter button {
  width: 36px;
  height: 36px;
  border: none;
  background: #f5f5f5;
  font-size: 18px;
  cursor: pointer;
  color: #666;
}

.counter button:hover:not(:disabled) {
  background: #e8e8e8;
}

.counter button:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

.count {
  width: 50px;
  text-align: center;
  font-weight: bold;
  color: #333;
}

.supply-available {
  font-size: 12px;
  color: #999;
  margin-left: auto;
}

.estimate-section {
  margin-bottom: 8px;
}

.estimate-section h4 {
  margin: 0 0 16px 0;
  font-size: 16px;
  color: #333;
}

.estimate-grid {
  display: flex;
  flex-direction: column;
  gap: 10px;
  padding: 16px;
  background: #fafbfc;
  border-radius: 10px;
}

.estimate-item {
  display: flex;
  justify-content: space-between;
  font-size: 14px;
}

.estimate-label {
  color: #999;
}

.estimate-value {
  color: #333;
  font-weight: 500;
}

.warning-tip {
  margin-top: 12px;
  padding: 10px 14px;
  background: #fdf6ec;
  border-radius: 6px;
  color: #e6a23c;
  font-size: 13px;
}

.journey-progress {
  margin-bottom: 20px;
}

.progress-header {
  display: flex;
  justify-content: space-between;
  font-size: 14px;
  color: #666;
  margin-bottom: 8px;
}

.progress-bar {
  height: 8px;
  background: #eee;
  border-radius: 4px;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, #667eea 0%, #764ba2 100%);
  border-radius: 4px;
  transition: width 0.4s ease;
}

.journey-supplies {
  display: flex;
  gap: 20px;
  margin-bottom: 24px;
  padding: 14px 20px;
  background: #f8f9fa;
  border-radius: 10px;
}

.supply-status {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 14px;
  color: #333;
  font-weight: 500;
}

.event-card {
  background: linear-gradient(135deg, #f8f9ff 0%, #fff5f8 100%);
  border-radius: 14px;
  padding: 24px;
  margin-bottom: 24px;
  border: 1px solid #e8e8ff;
}

.event-icon {
  font-size: 48px;
  margin-bottom: 12px;
}

.event-title {
  margin: 0 0 10px 0;
  font-size: 20px;
  color: #333;
}

.event-desc {
  margin: 0 0 20px 0;
  font-size: 14px;
  color: #666;
  line-height: 1.6;
}

.event-choices {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.choice-btn {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 4px;
  padding: 14px 18px;
  background: white;
  border: 2px solid #e0e0e0;
  border-radius: 10px;
  cursor: pointer;
  transition: all 0.2s;
  text-align: left;
}

.choice-btn:hover {
  border-color: #667eea;
  background: #f8f9ff;
  transform: translateX(4px);
}

.choice-text {
  font-size: 15px;
  font-weight: bold;
  color: #333;
}

.choice-hint {
  font-size: 12px;
  color: #999;
}

.journey-log {
  margin-top: 8px;
}

.journey-log h5 {
  margin: 0 0 12px 0;
  font-size: 14px;
  color: #333;
}

.mini-log {
  max-height: 160px;
  overflow-y: auto;
  padding: 10px;
  background: #fafbfc;
  border-radius: 8px;
  border: 1px solid #eee;
}

.mini-log-empty {
  text-align: center;
  color: #aaa;
  font-size: 13px;
  padding: 20px 0;
}

.mini-log-item {
  padding: 6px 10px;
  margin-bottom: 6px;
  font-size: 13px;
  border-radius: 4px;
  background: white;
  line-height: 1.5;
}

.mini-log-item.success {
  background: #f0f9eb;
  color: #67c23a;
}

.mini-log-item.danger {
  background: #fef0f0;
  color: #f56c6c;
}

.mini-log-item.warning {
  background: #fdf6ec;
  color: #e6a23c;
}

.mini-log-item.info {
  background: #ecf5ff;
  color: #409eff;
}

.review-header {
  text-align: center;
  padding: 20px 0 30px;
}

.result-icon {
  font-size: 64px;
  margin-bottom: 12px;
}

.review-header h3 {
  margin: 0 0 8px 0;
  font-size: 24px;
  color: #333;
}

.review-header p {
  margin: 0;
  font-size: 14px;
  color: #999;
}

.review-section {
  margin-bottom: 24px;
}

.review-section h4 {
  margin: 0 0 16px 0;
  font-size: 16px;
  color: #333;
}

.review-grid {
  display: flex;
  flex-direction: column;
  gap: 10px;
  padding: 16px;
  background: #fafbfc;
  border-radius: 10px;
}

.review-item {
  display: flex;
  justify-content: space-between;
  font-size: 14px;
}

.review-label {
  color: #999;
}

.review-value {
  color: #333;
  font-weight: 500;
}

.review-value.positive {
  color: #67c23a;
}

.review-value.negative {
  color: #f56c6c;
}

.net-result {
  display: flex;
  justify-content: space-between;
  margin-top: 12px;
  padding: 14px 16px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 10px;
  color: white;
  font-weight: bold;
  font-size: 15px;
}

.net-result .positive {
  color: #a8f0c6;
}

.net-result .negative {
  color: #ffb3b3;
}

.review-log {
  max-height: 250px;
  overflow-y: auto;
  padding: 10px;
  background: #fafbfc;
  border-radius: 10px;
  border: 1px solid #eee;
}

.review-log-item {
  display: flex;
  gap: 8px;
  padding: 8px 12px;
  margin-bottom: 6px;
  font-size: 13px;
  border-radius: 4px;
  background: white;
  line-height: 1.5;
}

.log-step {
  color: #bbb;
  font-weight: bold;
  min-width: 20px;
}

.review-log-item.success {
  background: #f0f9eb;
  color: #67c23a;
}

.review-log-item.danger {
  background: #fef0f0;
  color: #f56c6c;
}

.review-log-item.warning {
  background: #fdf6ec;
  color: #e6a23c;
}

.review-log-item.info {
  background: #ecf5ff;
  color: #409eff;
}

@media (max-width: 768px) {
  .island-header h1 {
    font-size: 32px;
  }

  .stats-panel {
    grid-template-columns: repeat(2, 1fr);
  }

  .action-grid {
    grid-template-columns: 1fr;
  }

  .explore-dialog {
    max-width: 100%;
    border-radius: 12px 12px 0 0;
    max-height: 95vh;
  }

  .explore-steps {
    gap: 4px;
  }

  .step-line {
    width: 20px;
  }

  .step-label {
    font-size: 10px;
  }

  .target-info {
    flex-direction: column;
    align-items: center;
    text-align: center;
  }

  .risk-bar {
    justify-content: center;
  }

  .supply-item {
    flex-direction: column;
    align-items: flex-start;
  }

  .journey-supplies {
    flex-direction: column;
    gap: 8px;
  }
}
</style>