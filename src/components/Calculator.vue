<template>
  <div class="calculator-container">
    <div class="calc">
      <h2 class="title">Simple Calculator</h2>
      <input type="text" v-model="display" class="display" readonly />

      <div class="buttons">
        <button v-for="btn in buttons" :key="btn" @click="handleInput(btn)">
          {{ btn }}
        </button>
        <button @click="calculateResult">=</button>
        <button @click="clearDisplay">C</button>
      </div>
    </div>

    <div class="history">
      <h3>History</h3>
      <table>
        <thead>
          <tr>
            <th>Expression</th>
            <th>Result</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="(item, index) in history" :key="index">
            <td>{{ item.expression }}</td>
            <td>{{ item.result }}</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<script>
export default {
  name: "Calculator",
  data() {
    return {
      display: "",
      history: [],
      buttons: ["7", "8", "9", "+", "4", "5", "6", "-", "1", "2", "3", "*", "0", ".", "/"],
      operators: ["+", "-", "*", "/"]
    };
  },
  methods: {
    handleInput(value) {
      const lastChar = this.display.slice(-1);
      if (this.operators.includes(value)) {
        // Prevent multiple operators
        if (!this.display || this.operators.includes(lastChar)) return;
      }
      // Only allow one decimal per number segment
      if (value === ".") {
        const parts = this.display.split(/[\+\-\*\/]/);
        if (parts[parts.length - 1].includes(".")) return;
      }
      this.display += value;
    },
    calculateResult() {
      try {
        if (!this.display) return;
        let result = eval(this.display);
        result = parseFloat(result.toFixed(5)); // Limit decimals
        this.history.unshift({ expression: this.display, result });
        this.display = String(result);
      } catch {
        this.display = "Error";
      }
    },
    clearDisplay() {
      this.display = "";
    }
  }
};
</script>

<style scoped>
.calculator-container {
  display: flex;
  flex-wrap: wrap;
  gap: 2rem;
}

.calc {
  min-width: 250px;
}

.title {
  text-align: center;
}

.display {
  width: 100%;
  height: 40px;
  font-size: 1.2rem;
  margin-bottom: 10px;
  padding: 5px;
}

.buttons {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 5px;
}

button {
  padding: 10px;
  font-size: 1.2rem;
  cursor: pointer;
}

.history {
  flex: 1;
  min-width: 200px;
}

table {
  width: 100%;
  border-collapse: collapse;
}

th, td {
  border: 1px solid #ccc;
  padding: 5px;
  text-align: center;
}

@media (max-width: 768px) {
  .calculator-container {
    flex-direction: column;
  }
}
</style>
