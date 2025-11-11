# arrays.js 

// Arquivo: arrays.js

// 1. Criar e imprimir array de 0 a 1000
let array = Array.from({length: 1001}, (_, i) => i);
console.log("Array de 0 a 1000:");
console.log(array);

// 2. Criar e imprimir array contendo apenas os números pares
let arrayPares = array.filter(num => num % 2 === 0);
console.log("Array de números pares:");
console.log(arrayPares);

// 3. Criar e imprimir array contendo apenas os números ímpares
let arrayImpares = array.filter(num => num % 2 !== 0);
console.log("Array de números ímpares:");
console.log(arrayImpares);

// 4. Criar e imprimir array intercalado de pares e ímpares
let pares = array.filter(num => num % 2 === 0);
let impares = array.filter(num => num % 2 !== 0);
let intercalado = [];
for (let i = 0; i < pares.length; i++) {
  intercalado.push(pares[i]);
  if (impares[i] !== undefined) intercalado.push(impares[i]);
}
console.log("Array intercalado de pares e ímpares:");
console.log(intercalado);