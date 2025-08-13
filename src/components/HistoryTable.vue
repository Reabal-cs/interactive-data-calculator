<template>
  <div class="history">
    <h2>History</h2>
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
</template>

<script>
export default {
  props: ["history"]
};
</script>

<style>
.history {
  flex: 1;
}
table {
  width: 100%;
  border-collapse: collapse;
}
th, td {
  padding: 6px;
  border: 1px solid #ccc;
}
</style>
