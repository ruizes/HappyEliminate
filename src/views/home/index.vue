<template>
  <div class="all">
    <div v-if="gameState === 'levelSelect'" class="level-select">
      <h2 class="title">选择关卡</h2>
      <div class="level-buttons">
        <button
          v-for="level in levels"
          :key="level.id"
          :class="['level-btn', { 'level-btn-locked': level.id > highestUnlockedLevel }]"
          @click="selectLevel(level.id)">
          <span class="level-num">第{{level.id}}关</span>
          <span class="level-info">目标: {{level.targetScore}}分</span>
          <span v-if="level.id > highestUnlockedLevel" class="level-lock">🔒</span>
        </button>
      </div>
    </div>

    <div v-else class="game-container">
      <h2 class="title">第{{currentLevel}}关 - 开心消消乐</h2>
      <div class="game-info">
        <div class="info-row">
          <span class="info-item">当前得分: <b class="score">{{score}}</b> 分</span>
          <span class="info-item">目标分数: <b class="target">{{currentLevelConfig.targetScore}}</b> 分</span>
        </div>
        <div class="info-row">
          <span class="info-item">剩余步数: <b class="steps">{{moves}}</b> 步</span>
          <span class="info-item">最高关卡: <b class="highest">{{highestUnlockedLevel}}</b> 关</span>
        </div>
        <div class="progress-bar">
          <div class="progress-fill" :style="{ width: progressPercent + '%' }"></div>
        </div>
      </div>
      <div class="game-controls">
        <button class="btn" @click="showLevelSelect">返回关卡</button>
        <button class="btn btn-restart" @click="init">重新开始</button>
      </div>
      <div
        v-for="(item, index) in squareData"
        :key="index"
        class="row">
        <div
          v-for="(_item, _index) in item"
          :key="_index"
          class="square"
          :class="[_item, { 'square-selected': isSelected(index, _index) }]"
          @mousedown="dragStart(index, _index)"
          @mouseup="dragEnd">
          {{_item}}
        </div>
      </div>
    </div>

    <div v-if="showWinModal" class="modal-overlay">
      <div class="modal-content">
        <h3 class="modal-title">🎉 恭喜过关！</h3>
        <p class="modal-text">你获得了 <b>{{score}}</b> 分！</p>
        <div class="modal-buttons">
          <button v-if="currentLevel < 5" class="btn btn-primary" @click="nextLevel">下一关</button>
          <button v-else class="btn btn-primary" @click="showLevelSelect">全部通关！</button>
          <button class="btn" @click="replayLevel">重玩本关</button>
        </div>
      </div>
    </div>

    <div v-if="showLoseModal" class="modal-overlay">
      <div class="modal-content">
        <h3 class="modal-title">😢 挑战失败</h3>
        <p class="modal-text">当前得分: <b>{{score}}</b> 分<br>目标分数: <b>{{currentLevelConfig.targetScore}}</b> 分</p>
        <div class="modal-buttons">
          <button class="btn btn-primary" @click="replayLevel">再试一次</button>
          <button class="btn" @click="showLevelSelect">返回关卡</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script lang="ts">
import Vue from 'vue';

interface LevelConfig {
  id: number;
  initialMoves: number;
  targetScore: number;
  gridSize: number;
  charCount: number;
}

export default Vue.extend({
  name: 'Home',
  data() {
    return {
      gameState: 'levelSelect' as string,
      squareData: [] as string[][],
      score: 10,
      moves: 20,
      currentLevel: 1,
      highestUnlockedLevel: 1,
      startCoordinates: [0, 0],
      endCoordinates: [0, 0],
      clickSquare: [] as number[],
      selectedSquare: null as number[] | null,
      showWinModal: false,
      showLoseModal: false,
      levels: [
        { id: 1, initialMoves: 25, targetScore: 50, gridSize: 8, charCount: 5 },
        { id: 2, initialMoves: 22, targetScore: 80, gridSize: 8, charCount: 6 },
        { id: 3, initialMoves: 20, targetScore: 120, gridSize: 9, charCount: 6 },
        { id: 4, initialMoves: 18, targetScore: 160, gridSize: 9, charCount: 7 },
        { id: 5, initialMoves: 15, targetScore: 200, gridSize: 10, charCount: 7 }
      ] as LevelConfig[]
    };
  },
  computed: {
    currentLevelConfig(): LevelConfig {
      return this.levels.find(l => l.id === this.currentLevel) || this.levels[0];
    },
    progressPercent(): number {
      const percent = (this.score / this.currentLevelConfig.targetScore) * 100;
      return Math.min(percent, 100);
    },
    gridSize(): number {
      return this.currentLevelConfig.gridSize;
    },
    availableChars(): string[] {
      const allChars: string[] = ['A', 'S', 'D', 'F', 'G', 'H', 'J'];
      return allChars.slice(0, this.currentLevelConfig.charCount);
    }
  },
  methods: {
    init(): void {
      this.showWinModal = false;
      this.showLoseModal = false;
      this.squareData = [];
      const m = this.gridSize;
      const n = this.gridSize;
      for (let i = 0; i < m; i++) {
        for (let j = 0; j < n; j++) {
          if (j === 0) {
            this.squareData.push([this.availableChars[Math.floor(Math.random() * this.currentLevelConfig.charCount)]]);
          } else {
            this.$set(this.squareData[i], j, this.availableChars[Math.floor(Math.random() * this.currentLevelConfig.charCount)]);
          }
        }
      }
      this.score = 0;
      this.moves = this.currentLevelConfig.initialMoves;
      this.clear();
    },
    selectLevel(levelId: number): void {
      if (levelId <= this.highestUnlockedLevel) {
        this.currentLevel = levelId;
        this.gameState = 'playing';
        this.init();
      }
    },
    showLevelSelect(): void {
      this.gameState = 'levelSelect';
      this.showWinModal = false;
      this.showLoseModal = false;
    },
    isSelected(row: number, col: number): boolean {
      if (!this.selectedSquare) return false;
      return this.selectedSquare[0] === row && this.selectedSquare[1] === col;
    },
    clear(): void {
      const m: number = this.gridSize;
      const n: number = this.gridSize;
      while (true) {
        const del: any[] = [];
        for (let i: number = 0; i < m; i++) {
          for (let j: number = 0; j < n; j++) {
            if (this.squareData[i][j] === '0') {
              continue;
            }
            let x0: number = i;
            let x1: number = i;
            let y0: number = j;
            let y1: number = j;
            while (x0 >= 0 && x0 > i - 3 && this.squareData[x0][j] === this.squareData[i][j]) {
              --x0;
            }
            while (x1 < m && x1 < i + 3 && this.squareData[x1][j] === this.squareData[i][j]) {
              ++x1;
            }
            while (y0 >= 0 && y0 > j - 3 && this.squareData[i][y0] === this.squareData[i][j]) {
              --y0;
            }
            while (y1 < n && y1 < j + 3 && this.squareData[i][y1] === this.squareData[i][j]) {
              ++y1;
            }
            if (x1 - x0 > 3 || y1 - y0 > 3) {
              del.push([i, j]);
            }
          }
        }
        if (del.length === 0) {
          break;
        }
        this.score += del.length;
        for (const square of del) {
          this.$set(this.squareData[square[0]], square[1], '0');
        }
        this.dropSquares();
      }
      this.fillSquare();
    },
    dropSquares(): void {
      const m: number = this.gridSize;
      const n: number = this.gridSize;
      for (let j: number = 0; j < n; j++) {
        const column: string[] = [];
        for (let i: number = m - 1; i >= 0; i--) {
          if (this.squareData[i][j] !== '0') {
            column.push(this.squareData[i][j]);
          }
        }
        const emptyCount: number = m - column.length;
        for (let i: number = 0; i < m; i++) {
          if (i < emptyCount) {
            this.$set(this.squareData[i], j, '0');
          } else {
            this.$set(this.squareData[i], j, column[m - 1 - i]);
          }
        }
      }
    },
    dragStart(row: number, col: number): void {
      const event = window.event || arguments[0];
      this.startCoordinates = [event.clientX, event.clientY];
      this.$set(this.clickSquare, 0, row);
      this.$set(this.clickSquare, 1, col);
      this.selectedSquare = [row, col];
    },
    dragEnd(event: any): void {
      this.endCoordinates = [event.clientX, event.clientY];
      const x: number = this.endCoordinates[0] - this.startCoordinates[0];
      const y: number = this.endCoordinates[1] - this.startCoordinates[1];
      const row: number = this.clickSquare[0];
      const col: number = this.clickSquare[1];
      const m: number = this.gridSize;
      const n: number = this.gridSize;
      
      let moved = false;
      if (Math.abs(x) >= Math.abs(y)) {
        if (x < 0 && col > 0) {
          const a: string = this.squareData[row][col];
          const b: string = this.squareData[row][col - 1];
          this.$set(this.squareData[row], col, b);
          this.$set(this.squareData[row], col - 1, a);
          moved = true;
        } else if (x > 0 && col < n - 1) {
          const a: string = this.squareData[row][col];
          const b: string = this.squareData[row][col + 1];
          this.$set(this.squareData[row], col, b);
          this.$set(this.squareData[row], col + 1, a);
          moved = true;
        }
      } else {
        if (y > 0 && row < m - 1) {
          const a: string = this.squareData[row][col];
          const b: string = this.squareData[row + 1][col];
          this.$set(this.squareData[row], col, b);
          this.$set(this.squareData[row + 1], col, a);
          moved = true;
        } else if (y < 0 && row > 0) {
          const a: string = this.squareData[row][col];
          const b: string = this.squareData[row - 1][col];
          this.$set(this.squareData[row], col, b);
          this.$set(this.squareData[row - 1], col, a);
          moved = true;
        }
      }
      
      if (moved) {
        this.moves -= 1;
        const beforeScore = this.score;
        this.clear();
        
        if (this.score <= beforeScore) {
          this.swapBack(row, col, x, y);
          this.moves += 1;
        } else {
          this.checkGameEnd();
        }
      }
      this.selectedSquare = null;
    },
    swapBack(row: number, col: number, x: number, y: number): void {
      const m: number = this.gridSize;
      const n: number = this.gridSize;
      if (Math.abs(x) >= Math.abs(y)) {
        if (x < 0 && col > 0) {
          const a: string = this.squareData[row][col];
          const b: string = this.squareData[row][col - 1];
          this.$set(this.squareData[row], col, b);
          this.$set(this.squareData[row], col - 1, a);
        } else if (x > 0 && col < n - 1) {
          const a: string = this.squareData[row][col];
          const b: string = this.squareData[row][col + 1];
          this.$set(this.squareData[row], col, b);
          this.$set(this.squareData[row], col + 1, a);
        }
      } else {
        if (y > 0 && row < m - 1) {
          const a: string = this.squareData[row][col];
          const b: string = this.squareData[row + 1][col];
          this.$set(this.squareData[row], col, b);
          this.$set(this.squareData[row + 1], col, a);
        } else if (y < 0 && row > 0) {
          const a: string = this.squareData[row][col];
          const b: string = this.squareData[row - 1][col];
          this.$set(this.squareData[row], col, b);
          this.$set(this.squareData[row - 1], col, a);
        }
      }
    },
    checkGameEnd(): void {
      if (this.score >= this.currentLevelConfig.targetScore) {
        this.showWinModal = true;
        if (this.currentLevel >= this.highestUnlockedLevel && this.currentLevel < 5) {
          this.highestUnlockedLevel = this.currentLevel + 1;
        }
      } else if (this.moves <= 0) {
        this.showLoseModal = true;
      }
    },
    nextLevel(): void {
      if (this.currentLevel < 5) {
        this.currentLevel += 1;
        this.showWinModal = false;
        this.init();
      }
    },
    replayLevel(): void {
      this.showWinModal = false;
      this.showLoseModal = false;
      this.init();
    },
    fillSquare(): void {
      const m: number = this.gridSize;
      const n: number = this.gridSize;
      for (let i = 0; i < m; i++) {
        for (let j = 0; j < n; j++) {
          if (this.squareData[i][j] === '0') {
            this.$set(this.squareData[i], j, this.availableChars[Math.floor(Math.random() * this.currentLevelConfig.charCount)]);
          }
        }
      }
    },
  },
  mounted() {
    const saved = localStorage.getItem('happyEliminateProgress');
    if (saved) {
      const data = JSON.parse(saved);
      this.highestUnlockedLevel = data.highestLevel || 1;
    }
  },
  watch: {
    highestUnlockedLevel(newVal: number) {
      localStorage.setItem('happyEliminateProgress', JSON.stringify({ highestLevel: newVal }));
    }
  }
});
</script>

<style>
.all {
  text-align: center;
  user-select: none;
  min-height: 100vh;
  padding: 20px;
}

.title {
  margin-top: 20px;
  margin-bottom: 30px;
  color: #2c3e50;
}

.level-select {
  max-width: 600px;
  margin: 0 auto;
}

.level-buttons {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
  gap: 15px;
  padding: 20px;
}

.level-btn {
  position: relative;
  padding: 20px 15px;
  border: none;
  border-radius: 12px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  font-size: 16px;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 4px 15px rgba(102, 126, 234, 0.4);
}

.level-btn:hover:not(.level-btn-locked) {
  transform: translateY(-3px);
  box-shadow: 0 6px 20px rgba(102, 126, 234, 0.6);
}

.level-btn-locked {
  background: linear-gradient(135deg, #95a5a6 0%, #7f8c8d 100%);
  cursor: not-allowed;
  box-shadow: 0 4px 15px rgba(149, 165, 166, 0.4);
}

.level-num {
  display: block;
  font-weight: bold;
  font-size: 18px;
  margin-bottom: 5px;
}

.level-info {
  display: block;
  font-size: 12px;
  opacity: 0.9;
}

.level-lock {
  position: absolute;
  top: 8px;
  right: 8px;
  font-size: 16px;
}

.game-container {
  max-width: 500px;
  margin: 0 auto;
}

.game-info {
  background: #f8f9fa;
  border-radius: 12px;
  padding: 15px;
  margin-bottom: 15px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}

.info-row {
  display: flex;
  justify-content: space-between;
  margin-bottom: 10px;
}

.info-item {
  font-size: 14px;
  color: #555;
}

.score {
  color: #27ae60;
}

.target {
  color: #e74c3c;
}

.steps {
  color: #3498db;
}

.highest {
  color: #9b59b6;
}

.progress-bar {
  height: 8px;
  background: #e0e0e0;
  border-radius: 4px;
  overflow: hidden;
  margin-top: 5px;
}

.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, #27ae60, #2ecc71);
  transition: width 0.3s ease;
}

.game-controls {
  display: flex;
  justify-content: center;
  gap: 10px;
  margin-bottom: 15px;
}

.btn {
  padding: 8px 20px;
  border: none;
  border-radius: 20px;
  background: #95a5a6;
  color: white;
  font-size: 14px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.btn:hover {
  background: #7f8c8d;
}

.btn-restart {
  background: #00e2ba;
}

.btn-restart:hover {
  background: #00c4a0;
}

.btn-primary {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

.btn-primary:hover {
  background: linear-gradient(135deg, #5a6fd6 0%, #6a4190 100%);
}

.row {
  display: flex;
  line-height: 40px;
  width: fit-content;
  margin: 0 auto;
  font-weight: bold;
}

.square {
  width: 40px;
  height: 40px;
  cursor: pointer;
  border-radius: 6px;
  margin: 2px;
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: transform 0.1s ease, box-shadow 0.1s ease;
}

.square:hover {
  transform: scale(1.05);
}

.square-selected {
  box-shadow: 0 0 0 3px #f39c12, 0 0 15px rgba(243, 156, 18, 0.5);
}

.square:active {
  animation-name: jitter;
  animation-duration: 0.5s;
  animation-iteration-count: infinite;
}

.square.A {
  background-color: #8D98CA;
}

.square.S {
  background-color: #A9A2F6;
}

.square.D {
  background-color: #56CAD9;
}

.square.F {
  background-color: #CDBEB0;
}

.square.G {
  background-color: #D2E08E;
}

.square.H {
  background-color: rgb(142, 224, 167);
}

.square.J {
  background-color: rgb(142, 180, 224);
}

.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}

.modal-content {
  background: white;
  border-radius: 16px;
  padding: 30px;
  text-align: center;
  min-width: 300px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.3);
  animation: modalIn 0.3s ease;
}

@keyframes modalIn {
  from {
    opacity: 0;
    transform: scale(0.8);
  }
  to {
    opacity: 1;
    transform: scale(1);
  }
}

.modal-title {
  margin: 0 0 15px 0;
  font-size: 24px;
  color: #2c3e50;
}

.modal-text {
  margin: 0 0 20px 0;
  color: #555;
  font-size: 16px;
  line-height: 1.6;
}

.modal-buttons {
  display: flex;
  justify-content: center;
  gap: 10px;
}

@keyframes jitter {
  from, 50%, to {
    transform: rotate(0deg);
  }
  10%, 30% {
    transform: rotate(10deg);
  }
  20% {
    transform: rotate(20deg);
  }
  60%, 80% {
    transform: rotate(-10deg);
  }
  70% {
    transform: rotate(-20deg);
  }
}
</style>