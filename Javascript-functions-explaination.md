# .map()

The map() method creates a new array with the results of calling a provided function on every element in the calling array.

    var array1 = [1, 4, 9, 16];
    // pass a function to map
    const map1 = array1.map(x => x * 2);
    console.log(array1);
    console.log(map1);
    // original array output  [1, 4, 9, 16]
    // expected output: Array [2, 8, 18, 32]

### Return value
A new array with each element being the result of the callback function.
### Reference
[Array.prototype.map()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map)

# .filter()
The filter() method creates a new array with all elements that pass the test implemented by the provided function.

    var words = ['spray', 'limit', 'elite', 'exuberant', 'destruction', 'present'];
    const result = words.filter(word => word.length > 6);
    console.log(result);
    // expected output: Array ["exuberant", "destruction", "present"]
### Return value
A new array with the elements that pass the test. If no elements pass the test, an **empty array** will be returned.
### Reference
[Array.prototype.filter()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)
