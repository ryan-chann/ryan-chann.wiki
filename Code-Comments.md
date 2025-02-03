# Code Comments Best Practices
> Write comments **only when necessary**, always strive to refractor code before writing comments

## Situations To Use Comments
1. **Complex Logic**
   * Use comment to clarify intricate algorithms
    ```
    # Perform matrix multiplication using the Strassen algorithm
    result = strassen_multiply(matrix1, matrix2)
    ```

2. **Assumptions**
   * When assumptions are made while writing the code, explicitly mention them in the comments.
    ```
    //Assumes that the input array is sorted in ascending order
    function binarySearch(array, target) {
        ...
    }
    ```

3. **Warn of Potential Issues**
   * If any known issues or potential pitfalls within the code is identified, explicitly mention them in the code.
    ```
    // Warning: This method may cause a memory leak if not disposed properly
    public void InitializeResource() {
        ...
    }

4. **Add Contexts**
   * To describe the code with more details such as why it is done in a specific manner.

## Best Practices
1. Always place comments above the code they refer to, rather than inline
2. Keep comments up to date with the code changes
