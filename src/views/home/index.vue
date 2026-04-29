<template>
  <div class="all">
    <h2 class="title">开心消消乐</h2>
    <div style="margin-bottom:20px">
      <span>得分: <b>{{score}}</b> 分</span>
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
        :class="getSquareClass(_item)"
        @mousedown="dragStart(index, _index)"
        @mouseup="dragEnd">
        {{getSquareText(_item)}}
      </div>
    </div>
  </div>
</template>

<script lang="ts">
import Vue from 'vue';

interface Square {
  type: string;
  isIce: boolean;
  iceLayer: number;
  isRock: boolean;
  hasChain: boolean;
  isEmpty: boolean;
}

export default Vue.extend({
  name: 'Home',
  data() {
    return {
      squareData: [] as Square[][],
      score: 10,
      startCoordinates: [0, 0],
      endCoordinates: [0, 0],
      clickSquare: [],
    };
  },
  methods: {
    createSquare(type: string, isIce: boolean = false, iceLayer: number = 0, isRock: boolean = false, hasChain: boolean = false, isEmpty: boolean = false): Square {
      return { type, isIce, iceLayer, isRock, hasChain, isEmpty };
    },
    createEmptySquare(): Square {
      return this.createSquare('0', false, 0, false, false, true);
    },
    getSquareClass(square: Square): string {
      if (square.isEmpty) return 'empty';
      let classes: string[] = [];
      if (square.isRock) {
        classes.push('rock');
      } else if (square.isIce) {
        classes.push(`ice-${square.iceLayer}`);
        classes.push(square.type);
      } else {
        classes.push(square.type);
      }
      if (square.hasChain) {
        classes.push('chain');
      }
      return classes.join(' ');
    },
    getSquareText(square: Square): string {
      if (square.isEmpty) return '';
      if (square.isRock) return '🪨';
      if (square.isIce) {
        if (square.iceLayer === 2) return `❄️${square.type}`;
        return `🧊${square.type}`;
      }
      if (square.hasChain) return `⛓️${square.type}`;
      return square.type;
    },
    init(): void {
      this.squareData = [];
      const chars: string[] = ['A', 'S', 'D', 'F', 'G', 'H', 'J'];
      const obstacleChance = 0.15;
      
      for (let i = 0; i < 10; i++) {
        for (let j = 0; j < 10; j++) {
          if (j === 0) {
            this.squareData.push([this.createEmptySquare()]);
          }
          
          const rand = Math.random();
          let square: Square;
          
          if (rand < obstacleChance * 0.3) {
            square = this.createSquare('R', false, 0, true, false, false);
          } else if (rand < obstacleChance * 0.6) {
            const char = chars[Math.floor(Math.random() * 7)];
            square = this.createSquare(char, true, 2, false, false, false);
          } else if (rand < obstacleChance * 0.9) {
            const char = chars[Math.floor(Math.random() * 7)];
            square = this.createSquare(char, false, 0, false, true, false);
          } else {
            square = this.createSquare(chars[Math.floor(Math.random() * 7)]);
          }
          
          this.$set(this.squareData[i], j, square);
        }
      }
      this.score = 10;
      this.clear();
    },
    canMatch(square1: Square, square2: Square): boolean {
      if (square1.isEmpty || square2.isEmpty) return false;
      if (square1.isRock || square2.isRock) return false;
      return square1.type === square2.type;
    },
    clear(): void {
      const m: number = 10;
      const n: number = 10;
      while (true) {
        const del: any[] = [];
        for (let i: number = 0; i < m; i++) {
          for (let j: number = 0; j < n; j++) {
            const current = this.squareData[i][j];
            if (current.isEmpty || current.isRock) {
              continue;
            }
            let x0: number = i;
            let x1: number = i;
            let y0: number = j;
            let y1: number = j;
            while (x0 >= 0 && x0 > i - 3 && this.canMatch(this.squareData[x0][j], current)) {
              --x0;
            }
            while (x1 < m && x1 < i + 3 && this.canMatch(this.squareData[x1][j], current)) {
              ++x1;
            }
            while (y0 >= 0 && y0 > j - 3 && this.canMatch(this.squareData[i][y0], current)) {
              --y0;
            }
            while (y1 < n && y1 < j + 3 && this.canMatch(this.squareData[i][y1], current)) {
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
          const [i, j] = square;
          const current = this.squareData[i][j];
          
          if (current.isIce) {
            if (current.iceLayer > 1) {
              this.$set(this.squareData[i], j, this.createSquare(
                current.type,
                true,
                current.iceLayer - 1,
                false,
                current.hasChain,
                false
              ));
            } else {
              this.$set(this.squareData[i], j, this.createEmptySquare());
            }
          } else {
            this.$set(this.squareData[i], j, this.createEmptySquare());
          }
        }
        for (let j: number = 0; j < n; ++j) {
          const column: Square[] = [];
          for (let i: number = 0; i < m; ++i) {
            if (!this.squareData[i][j].isEmpty) {
              column.push(this.squareData[i][j]);
            }
          }
          const emptyCount = m - column.length;
          for (let i: number = 0; i < m; ++i) {
            if (i < emptyCount) {
              this.$set(this.squareData[i], j, this.createEmptySquare());
            } else {
              this.$set(this.squareData[i], j, column[i - emptyCount]);
            }
          }
        }
      }
      this.fillSquare();
    },
    dragStart(row: number, col: number): void {
      const event = window.event || arguments[0];
      this.startCoordinates = [event.clientX, event.clientY];
      this.$set(this.clickSquare, 0, row);
      this.$set(this.clickSquare, 1, col);
    },
    canSwap(row1: number, col1: number, row2: number, col2: number): boolean {
      const square1 = this.squareData[row1][col1];
      const square2 = this.squareData[row2][col2];
      if (square1.hasChain || square1.isRock || square1.isIce) return false;
      if (square2.hasChain || square2.isRock || square2.isIce) return false;
      return true;
    },
    dragEnd(event: any): void {
      this.endCoordinates = [event.clientX, event.clientY];
      const x: number = this.endCoordinates[0] - this.startCoordinates[0];
      const y: number = this.endCoordinates[1] - this.startCoordinates[1];
      const row: number = this.clickSquare[0];
      const col: number = this.clickSquare[1];
      
      if (Math.abs(x) >= Math.abs(y)) {
        if (x < 0 && col > 0) {
          if (this.canSwap(row, col, row, col - 1)) {
            const a = this.squareData[row][col];
            const b = this.squareData[row][col - 1];
            this.$set(this.squareData[row], col, b);
            this.$set(this.squareData[row], col - 1, a);
          }
        } else if (x > 0 && col < 9) {
          if (this.canSwap(row, col, row, col + 1)) {
            const a = this.squareData[row][col];
            const b = this.squareData[row][col + 1];
            this.$set(this.squareData[row], col, b);
            this.$set(this.squareData[row], col + 1, a);
          }
        }
      } else {
        if (y > 0 && row < 9) {
          if (this.canSwap(row, col, row + 1, col)) {
            const a = this.squareData[row][col];
            const b = this.squareData[row + 1][col];
            this.$set(this.squareData[row], col, b);
            this.$set(this.squareData[row + 1], col, a);
          }
        } else if (y < 0 && row > 0) {
          if (this.canSwap(row, col, row - 1, col)) {
            const a = this.squareData[row][col];
            const b = this.squareData[row - 1][col];
            this.$set(this.squareData[row], col, b);
            this.$set(this.squareData[row - 1], col, a);
          }
        }
      }
      this.score -= 1;
      this.clear();
      if (this.score <= 0) {
        if (confirm('分数用光了哦~~')) {
          this.init();
        } else {
          this.init();
        }
      }
    },
    fillSquare(): void {
      const chars: string[] = ['A', 'S', 'D', 'F', 'G', 'H', 'J'];
      const obstacleChance = 0.08;
      
      for (let i = 0; i < 10; i++) {
        for (let j = 0; j < 10; j++) {
          if (this.squareData[i][j].isEmpty) {
            const rand = Math.random();
            let square: Square;
            
            if (rand < obstacleChance * 0.3) {
              square = this.createSquare('R', false, 0, true, false, false);
            } else if (rand < obstacleChance * 0.6) {
              const char = chars[Math.floor(Math.random() * 7)];
              square = this.createSquare(char, true, 2, false, false, false);
            } else if (rand < obstacleChance * 0.9) {
              const char = chars[Math.floor(Math.random() * 7)];
              square = this.createSquare(char, false, 0, false, true, false);
            } else {
              square = this.createSquare(chars[Math.floor(Math.random() * 7)]);
            }
            
            this.$set(this.squareData[i], j, square);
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
  font-size: 14px;
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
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

.square.rock{
  background: linear-gradient(135deg, #696969 0%, #808080 50%, #A9A9A9 100%);
  color: #333;
  font-size: 24px;
  border: 2px solid #555;
}

.square.ice-2{
  background: linear-gradient(135deg, #87CEEB 0%, #B0E0E6 50%, #ADD8E6 100%);
  border: 2px solid #4682B4;
  box-shadow: 0 0 8px rgba(135, 206, 235, 0.8), inset 0 0 10px rgba(255, 255, 255, 0.5);
}
.square.ice-1{
  background: linear-gradient(135deg, #B0E0E6 0%, #E0FFFF 50%, #F0FFFF 100%);
  border: 1px solid #87CEEB;
  box-shadow: 0 0 4px rgba(135, 206, 235, 0.5), inset 0 0 5px rgba(255, 255, 255, 0.3);
}

.square.chain{
  position: relative;
}
.square.chain::before{
  content: '';
  position: absolute;
  top: 2px;
  left: 2px;
  right: 2px;
  bottom: 2px;
  border: 2px solid #8B4513;
  border-radius: 2px;
  box-shadow: inset 0 0 10px rgba(139, 69, 19, 0.6);
  pointer-events: none;
}
.square.chain::after{
  content: '';
  position: absolute;
  top: 4px;
  left: 4px;
  right: 4px;
  bottom: 4px;
  background: repeating-linear-gradient(
    45deg,
    transparent,
    transparent 3px,
    rgba(139, 69, 19, 0.2) 3px,
    rgba(139, 69, 19, 0.2) 6px
  );
  border-radius: 2px;
  pointer-events: none;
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
</style>
