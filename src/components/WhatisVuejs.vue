<script setup>
import { ref } from "vue";
import reactivevalue from "../assets/images/reactivevalue.png";
import vifvelsecodeblock from "../assets/images/vifvelsecodeblock.png";
import hero from "../assets/images/hero.png";

const stock = ref(3);

function buy() {
  if (stock.value > 0) {
    stock.value--;
  }
}
</script>

<template>
  <section>
    <figure>
      <img class="hero" :src="hero" alt="Vue.js Hero Image" />
    </figure>
    <h2>1. What is Vue.js and what are its main features?</h2>
    <figure>
      <img class="hero" :src="hero" alt="Vue.js Hero Image" />
    </figure>
    <h3>
      Vue.js is a JavaScript framework for building user interfaces. You build
      the UI from reusable components, use templates to describe what should
      appear, and rely on reactivity to update the page when your data changes.
      Vue.js is called a progressive framework because you can use it for a
      single part of a page or build an entire frontend with it.
    </h3>
    <figure>
      <img :src="reactivevalue" alt="Vue.js script code" />
      <h4>
        What to notice: ref(3) gives Vue a reactive value to track. In
        JavaScript, you read and change that value through stock.value.
      </h4>
    </figure>
    <figure>
      <img :src="vifvelsecodeblock" alt="Vue.js Code Example" />
      <section class="code-notes">
        <h3>What the code does</h3>

        <dl>
          <dt>
            <code v-pre>{{ stock }}</code>
          </dt>
          <dd>
            <strong>Text interpolation.</strong> Displays the current stock
            count. Vue unwraps the ref in the template, so you can write
            <code>stock</code> there.
          </dd>

          <dt><code>v-if</code> and <code>v-else</code></dt>
          <dd>
            <strong>Conditional rendering.</strong> Shows the stock count while
            items are available and “Sold out” when the count reaches zero.
          </dd>

          <dt><code>@click="buy"</code></dt>
          <dd>
            <strong>Event handling.</strong> Calls <code>buy()</code> when you
            click <strong>Buy one</strong>.
          </dd>

          <dt><code>:disabled="stock === 0"</code></dt>
          <dd>
            <strong>Attribute binding.</strong> Disables the Buy one button when
            stock reaches zero.
          </dd>
        </dl>
      </section>
    </figure>
    <section class="code-demo">
      <h3>Code in action</h3>

      <p v-if="stock > 0" class="stock-status">In stock: {{ stock }}</p>
      <p v-else class="stock-status sold-out">Sold out</p>

      <div class="stock-actions">
        <button type="button" @click="buy" :disabled="stock === 0">
          Buy one
        </button>
        <button type="button" @click="stock = 3" :disabled="stock > 0">
          Restock
        </button>
      </div>
    </section>
  </section>
</template>
//CSS
<style scoped>
.stock-actions {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
}

figure img.hero {
  max-width: min(100%, 50px);
  height: auto;
}

.code-demo {
  max-width: 420px;
  margin: 2rem auto;
  padding: 1.5rem;
  border: 1px solid #bbded0;
  border-radius: 12px;
  background-color: #f0faf6;
  color: #183c31;
  text-align: center;
}

.code-demo h3 {
  margin: 0 0 0.75rem;
}

.stock-status {
  margin: 0 0 1rem;
  font-size: 1.25rem;
  font-weight: 700;
}

.sold-out {
  color: #a02c24;
}

.stock-actions {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
}

.stock-actions button {
  width: 9rem;
  padding: 0.5rem 1rem;
  border: 1px solid #17634b;
  border-radius: 6px;
  background-color: #17634b;
  color: white;
  font: inherit;
  cursor: pointer;
}

.stock-actions button:disabled {
  border-color: #c8d7d1;
  background-color: #e3ebe7;
  color: #4b6259;
  cursor: default;
}

.code-notes {
  max-width: 640px;
  margin: 2rem auto;
  padding: 1.25rem;
  border: 1px solid #bbded0;
  border-radius: 12px;
  text-align: left;
}

.code-notes h3,
.code-notes dl {
  margin: 0;
}

.code-notes dt {
  margin-top: 1rem;
}

.code-notes dd {
  margin: 0.35rem 0 0;
  line-height: 1.55;
}

.code-notes code {
  padding: 0.1em 0.35em;
  border-radius: 4px;
  background: #e3f3ec;
  color: #183c31;
}
</style>
