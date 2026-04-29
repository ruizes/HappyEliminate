<template>
  <div class="all">
    <h2 class="title">开心消消乐</h2>
    <div style="margin-bottom:20px">
      <span>得分: <b>{{score}}</b> 分</span>
      <span class="effect-message" :class="{ 'show': showEffectMessage }">{{effectMessage}}</span>
      <button class="restart" @click="init">重新开始</button>
    </div>
    <div
      v-for="(item, index) in squareData"
      :key="index"
      class="row">
      <div
        v-for="(_item, _index) in item"
        :key="_index"
        class="square"
        :class="getSquareClass(index, _index, _item)"
        @mousedown="dragStart(index, _index)"
        @mouseup="dragEnd">
        {{getSquareDisplay(_item)}}
      </div>
    </div>
  </div>
</template>

<script lang="ts">
import Vue from 'vue';
export default Vue.extend({
  name: 'Home',
  data() {
    return {
      squareData: [],
      score: 10,
      startCoordinates: [0, 0],
      endCoordinates: [0, 0],
      clickSquare: [],
      isClearing: false,
      effectMessage: '',
      showEffectMessage: false,
      effectPositions: {} as { [key: string]: string },
      highlightPositions: {} as { [key: string]: string },
    };
  },
  methods: {
    init(): void {
      this.squareData = [];
      const chars: string[] = ['A', 'S', 'D', 'F', 'G', 'H', 'J'];
      for (let i = 0; i < 10; i++) {
        for (let j = 0; j < 10; j++) {
          if (j === 0) {
            // @ts-ignore
            this.squareData.push([chars[Math.floor(Math.random() * 7)]]);
          } else {
            this.$set(this.squareData[i], j, chars[Math.floor(Math.random() * 7)]);
          }
        }
      }
      this.score = 10;
      this.isClearing = false;
      this.effectMessage = '';
      this.showEffectMessage = false;
      this.effectPositions = {} as { [key: string]: string };
      this.highlightPositions = {} as { [key: string]: string };
      this.clearAsync();
    },
    getSquareClass(row: number, col: number, value: string): string {
      const key = `${row}-${col}`;
      let classes = value;
      if (this.effectPositions[key]) {
        classes += ' ' + this.effectPositions[key];
      }
      if (this.highlightPositions[key]) {
        classes += ' ' + this.highlightPositions[key];
      }
      return classes;
    },
    getSquareDisplay(value: string): string {
      if (value === '0') {
        return '';
      }
      return value;
    },
    showEffect(type: string): void {
      const messages: any = {
        'line_row': '🚀 横向直线消除！',
        'line_col': '🚀 纵向直线消除！',
        'bomb': '💥 区域爆炸！',
        'combo': '✨ 连锁消除！'
      };
      this.effectMessage = messages[type] || '';
      this.showEffectMessage = true;
      setTimeout(() => {
        this.showEffectMessage = false;
      }, 1500);
    },
    async clearAsync(): Promise<void> {
      if (this.isClearing) {
        return;
      }
      this.isClearing = true;
      
      const m: number = 10;
      const n: number = 10;
      let comboCount = 0;
      
      while (true) {
        const result = this.findMatches();
        if (!result.hasMatches) {
          break;
        }
        
        comboCount++;
        
        this.highlightPositions = {};
        for (const pos of result.del) {
          const key = `${pos[0]}-${pos[1]}`;
          this.highlightPositions[key] = 'highlight';
        }
        
        for (const effect of result.specialEffects) {
          if (effect.type === 'line_row') {
            this.showEffect('line_row');
            for (let j = 0; j < n; j++) {
              const key = `${effect.row}-${j}`;
              this.effectPositions[key] = 'line-effect';
            }
          } else if (effect.type === 'line_col') {
            this.showEffect('line_col');
            for (let i = 0; i < m; i++) {
              const key = `${i}-${effect.col}`;
              this.effectPositions[key] = 'line-effect';
            }
          } else if (effect.type === 'bomb') {
            this.showEffect('bomb');
            for (let di = -1; di <= 1; di++) {
              for (let dj = -1; dj <= 1; dj++) {
                const ni = effect.row + di;
                const nj = effect.col + dj;
                if (ni >= 0 && ni < m && nj >= 0 && nj < n) {
                  const key = `${ni}-${nj}`;
                  this.effectPositions[key] = 'bomb-effect';
                }
              }
            }
          }
        }
        
        await this.delay(400);
        
        this.score += result.del.length;
        
        for (const pos of result.del) {
          this.$set(this.squareData[pos[0]], pos[1], '0');
        }
        
        this.effectPositions = {};
        this.highlightPositions = {};
        
        await this.delay(200);
        
        this.applyGravity();
        
        await this.delay(300);
        
        this.fillSquare();
        
        await this.delay(200);
      }
      
      this.isClearing = false;
    },
    findMatches(): any {
      const m: number = 10;
      const n: number = 10;
      const del: any[] = [];
      const specialEffects: any[] = [];
      const processed = new Set<string>();
      const processedRegions = new Set<string>();
      
      for (let i: number = 0; i < m; i++) {
        for (let j: number = 0; j < n; j++) {
          if (this.squareData[i][j] === '0') {
            continue;
          }
          
          let x0: number = i;
          let x1: number = i;
          let y0: number = j;
          let y1: number = j;
          
          while (x0 >= 0 && x0 > i - 10 && this.squareData[x0][j] === this.squareData[i][j]) {
            --x0;
          }
          x0++;
          
          while (x1 < m && x1 < i + 10 && this.squareData[x1][j] === this.squareData[i][j]) {
            ++x1;
          }
          x1--;
          
          while (y0 >= 0 && y0 > j - 10 && this.squareData[i][y0] === this.squareData[i][j]) {
            --y0;
          }
          y0++;
          
          while (y1 < n && y1 < j + 10 && this.squareData[i][y1] === this.squareData[i][j]) {
            ++y1;
          }
          y1--;
          
          const verticalCount = x1 - x0 + 1;
          const horizontalCount = y1 - y0 + 1;
          
          if (i === x0 && verticalCount >= 4) {
            const regionKey = `v_${j}_${x0}_${x1}`;
            if (!processedRegions.has(regionKey)) {
              processedRegions.add(regionKey);
              if (verticalCount >= 5) {
                specialEffects.push({
                  type: 'bomb',
                  row: Math.floor((x0 + x1) / 2),
                  col: j,
                });
              } else {
                specialEffects.push({
                  type: 'line_col',
                  col: j,
                });
              }
            }
          }
          
          if (j === y0 && horizontalCount >= 4) {
            const regionKey = `h_${i}_${y0}_${y1}`;
            if (!processedRegions.has(regionKey)) {
              processedRegions.add(regionKey);
              if (horizontalCount >= 5) {
                const hasExistingBomb = specialEffects.some(
                  (e: any) => e.type === 'bomb' && 
                    e.row >= Math.floor((x0 + x1) / 2) - 1 && 
                    e.row <= Math.floor((x0 + x1) / 2) + 1 &&
                    e.col >= Math.floor((y0 + y1) / 2) - 1 &&
                    e.col <= Math.floor((y0 + y1) / 2) + 1
                );
                if (!hasExistingBomb) {
                  specialEffects.push({
                    type: 'bomb',
                    row: i,
                    col: Math.floor((y0 + y1) / 2),
                  });
                }
              } else {
                const hasBombInCol = specialEffects.some(
                  (e: any) => e.type === 'bomb' && e.col === j
                );
                const hasBombInRow = specialEffects.some(
                  (e: any) => e.type === 'bomb' && e.row === i
                );
                if (!hasBombInCol && !hasBombInRow) {
                  specialEffects.push({
                    type: 'line_row',
                    row: i,
                  });
                }
              }
            }
          }
          
          const key = `${i}-${j}`;
          if (processed.has(key)) {
            continue;
          }
          
          if (verticalCount >= 3 || horizontalCount >= 3) {
            if (verticalCount >= 3) {
              for (let k = x0; k <= x1; k++) {
                const posKey = `${k}-${j}`;
                if (!processed.has(posKey)) {
                  processed.add(posKey);
                  del.push([k, j]);
                }
              }
            }
            if (horizontalCount >= 3) {
              for (let k = y0; k <= y1; k++) {
                const posKey = `${i}-${k}`;
                if (!processed.has(posKey)) {
                  processed.add(posKey);
                  del.push([i, k]);
                }
              }
            }
          }
        }
      }
      
      const allDel = [...del];
      for (const effect of specialEffects) {
        if (effect.type === 'line_row') {
          for (let j = 0; j < n; j++) {
            if (!allDel.some((d: any[]) => d[0] === effect.row && d[1] === j)) {
              allDel.push([effect.row, j]);
            }
          }
        } else if (effect.type === 'line_col') {
          for (let i = 0; i < m; i++) {
            if (!allDel.some((d: any[]) => d[0] === i && d[1] === effect.col)) {
              allDel.push([i, effect.col]);
            }
          }
        } else if (effect.type === 'bomb') {
          for (let di = -1; di <= 1; di++) {
            for (let dj = -1; dj <= 1; dj++) {
              const ni = effect.row + di;
              const nj = effect.col + dj;
              if (ni >= 0 && ni < m && nj >= 0 && nj < n) {
                if (!allDel.some((d: any[]) => d[0] === ni && d[1] === nj)) {
                  allDel.push([ni, nj]);
                }
              }
            }
          }
        }
      }
      
      return {
        hasMatches: allDel.length > 0,
        del: allDel,
        specialEffects,
      };
    },
    applyGravity(): void {
      const m: number = 10;
      const n: number = 10;
      for (let j: number = 0; j < n; ++j) {
        let t: number = m - 1;
        for (let i: number = m - 1; i >= 0; --i) {
          if (this.squareData[i][j] !== '0') {
            [this.squareData[t][j], this.squareData[i][j]] = [this.squareData[i][j], this.squareData[t][j]];
            t -= 1;
          }
        }
      }
    },
    delay(ms: number): Promise<void> {
      return new Promise((resolve) => setTimeout(resolve, ms));
    },
    dragStart(row: number, col: number): void {
      const event = window.event || arguments[0];
      this.startCoordinates = [event.clientX, event.clientY];
      this.$set(this.clickSquare, 0, row);
      this.$set(this.clickSquare, 1, col);
    },
    async dragEnd(event: any): Promise<void> {
      if (this.isClearing) {
        return;
      }
      
      this.endCoordinates = [event.clientX, event.clientY];
      const x: number = this.endCoordinates[0] - this.startCoordinates[0];
      const y: number = this.endCoordinates[1] - this.startCoordinates[1];
      const row: number = this.clickSquare[0];
      const col: number = this.clickSquare[1];
      let swapped = false;
      
      if (Math.abs(x) >= Math.abs(y)) {
        if (x < 0 && col > 0) {
          const a: string = this.squareData[row][col];
          const b: string = this.squareData[row][col - 1];
          this.$set(this.squareData[row], col, b);
          this.$set(this.squareData[row], col - 1, a);
          swapped = true;
        } else if (x > 0 && col < 9) {
          const a: string = this.squareData[row][col];
          const b: string = this.squareData[row][col + 1];
          this.$set(this.squareData[row], col, b);
          this.$set(this.squareData[row], col + 1, a);
          swapped = true;
        }
      } else {
        if (y > 0 && row < 9) {
          const a: string = this.squareData[row][col];
          const b: string = this.squareData[row + 1][col];
          this.$set(this.squareData[row], col, b);
          this.$set(this.squareData[row + 1], col, a);
          swapped = true;
        } else if (y < 0 && row > 0) {
          const a: string = this.squareData[row][col];
          const b: string = this.squareData[row - 1][col];
          this.$set(this.squareData[row], col, b);
          this.$set(this.squareData[row - 1], col, a);
          swapped = true;
        }
      }
      
      if (swapped) {
        this.score -= 1;
        
        const result = this.findMatches();
        if (result.hasMatches) {
          await this.clearAsync();
        } else {
          if (Math.abs(x) >= Math.abs(y)) {
            if (x < 0 && col > 0) {
              const a: string = this.squareData[row][col];
              const b: string = this.squareData[row][col - 1];
              this.$set(this.squareData[row], col, b);
              this.$set(this.squareData[row], col - 1, a);
            } else if (x > 0 && col < 9) {
              const a: string = this.squareData[row][col];
              const b: string = this.squareData[row][col + 1];
              this.$set(this.squareData[row], col, b);
              this.$set(this.squareData[row], col + 1, a);
            }
          } else {
            if (y > 0 && row < 9) {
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
          this.score += 1;
        }
        
        if (this.score <= 0) {
          if (confirm('分数用光了哦~~')) {
            this.init();
          } else {
            this.init();
          }
        }
      }
    },
    fillSquare(): void {
      const chars: string[] = ['A', 'S', 'D', 'F', 'G', 'H', 'J'];
      for (let i = 0; i < 10; i++) {
        for (let j = 0; j < 10; j++) {
          if (this.squareData[i][j] === '0') {
            this.$set(this.squareData[i], j, chars[Math.floor(Math.random() * 7)]);
          }
        }
      }
    },
  },
  mounted() {
    this.init();
  },
});
</script>

<style>
.all{
  text-align: center;
  user-select: none;
}
.title{
  margin-top: 30px;
  margin-bottom: 60px;
}
.row{
  display: flex;
  line-height: 40px;
  width: 400px;
  margin: 0 auto;
  font-weight: bold;
}
.square{
  width: 40px;
  cursor: pointer;
  border-radius: 4px;
  margin: 2px;
  color: white;
  transition: all 0.3s ease;
}
.square:active{
  animation-name: jitter;
  animation-duration: 0.5s;
  animation-iteration-count: infinite;
}
.square.A{
  background-color: #8D98CA;
}
.square.S{
  background-color: #A9A2F6;
}
.square.D{
  background-color: #56CAD9;
}
.square.F{
  background-color: #CDBEB0;
}
.square.G{
  background-color: #D2E08E;
}
.square.H{
  background-color: rgb(142, 224, 167);
}
.square.J{
  background-color: rgb(142, 180, 224);
}

.square.highlight {
  animation: pulse 0.4s ease-in-out infinite alternate;
  box-shadow: 0 0 15px 5px rgba(255, 255, 255, 0.7);
  transform: scale(1.1);
}

.square.line-effect {
  animation: lineFlash 0.4s ease-in-out infinite alternate;
  box-shadow: 0 0 20px 8px rgba(255, 215, 0, 0.8);
  transform: scale(1.15);
}

.square.bomb-effect {
  animation: bombFlash 0.3s ease-in-out infinite alternate;
  box-shadow: 0 0 25px 10px rgba(255, 100, 100, 0.9);
  transform: scale(1.2);
}

.effect-message {
  display: inline-block;
  margin-left: 20px;
  padding: 5px 15px;
  background: linear-gradient(135deg, #FF6B6B, #FFE66D);
  color: #333;
  border-radius: 20px;
  font-weight: bold;
  opacity: 0;
  transform: scale(0.5);
  transition: all 0.3s ease;
}

.effect-message.show {
  opacity: 1;
  transform: scale(1);
  animation: messagePop 0.5s ease-out;
}

.restart{
  border: 0;
  border-radius: 14px;
  background-color: #00e2ba;
  color: white;
  padding-left: 10px;
  padding-right: 10px;
  height: 25px;
  margin-left: 10px;
  outline: none;
  cursor: pointer;
}
.restart:active{
  background-color:aquamarine;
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

@keyframes pulse {
  from {
    box-shadow: 0 0 10px 3px rgba(255, 255, 255, 0.5);
  }
  to {
    box-shadow: 0 0 20px 8px rgba(255, 255, 255, 0.9);
  }
}

@keyframes lineFlash {
  from {
    box-shadow: 0 0 15px 5px rgba(255, 215, 0, 0.6);
    background-color: rgba(255, 215, 0, 0.3);
  }
  to {
    box-shadow: 0 0 30px 12px rgba(255, 215, 0, 1);
    background-color: rgba(255, 215, 0, 0.5);
  }
}

@keyframes bombFlash {
  0% {
    box-shadow: 0 0 15px 5px rgba(255, 100, 100, 0.6);
    transform: scale(1.1);
  }
  50% {
    box-shadow: 0 0 35px 15px rgba(255, 50, 50, 1);
    transform: scale(1.3);
  }
  100% {
    box-shadow: 0 0 25px 10px rgba(255, 100, 100, 0.8);
    transform: scale(1.2);
  }
}

@keyframes messagePop {
  0% {
    opacity: 0;
    transform: scale(0.3);
  }
  50% {
    transform: scale(1.2);
  }
  100% {
    opacity: 1;
    transform: scale(1);
  }
}
</style>