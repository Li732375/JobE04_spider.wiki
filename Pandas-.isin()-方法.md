# Pandas `.isin()` 方法

## 1. 常見錯誤：使用 `in` 運算符
   - 在 Pandas 中使用 `in` 運算符會出現錯誤：
     ```python
     # 這樣的寫法會導致錯誤
     data[data['column'] in valid_values]
     ```
   - 這是因為 `in` 運算符會檢查整個列，而不是每個元素。此方法無法直接處理 DataFrame 或 Series。

## 2. 正確使用 `.isin()` 方法
   - 使用 `.isin()` 方法來檢查某列的值是否包含於一組預定的有效值中。
     ```python
     # 正確寫法
     data[data['column'].isin(valid_values)]
     ```
   - `.isin()` 接受 list、tuple、set 等資料結構，會檢查每個元素是否在集合中。

## 3. `.isin()` 可以使用的資料結構：
   - **List**: `valid_values = ['A', 'B', 'C']`
   - **Tuple**: `valid_values = ('A', 'B', 'C')`
   - **Set**: `valid_values = {'A', 'B', 'C'}`

## 4. 組合多條件過濾
   - 在進行多條件過濾時，應使用括號包裹每一條件，並使用 `&` 或 `|` 結合：
     ```python
     # 多條件篩選 (AND)
     data[(data['column1'].isin(valid_values1)) & (data['column2'] > 10)]

     # 多條件篩選 (OR)
     data[(data['column1'].isin(valid_values1)) | (data['column2'] < 5)]
     ```

## 5. 使用邏輯運算符時要小心
   - 需要用括號包裹每個條件，避免運算順序錯誤。
   - 比如：
     ```python
     data[(data['column1'] == 'A') & (data['column2'] > 10)]
     ```

## 6. 反向過濾
   - 如果需要過濾掉某些值，可以使用 `~` 來反向過濾：
     ```python
     # 反向篩選，排除 'A', 'B', 'C'
     data[~data['column'].isin(['A', 'B', 'C'])]
     ```

## 撰寫注意事項：
   - 確保使用 `.isin()` 的資料型別是有效的（如 List、Tuple、Set）。
   - 使用邏輯運算符時要小心處理運算順序，並使用括號來確保正確執行。
   - `.isin()` 會返回布林值，方便進行過濾，但請確保條件的語法無誤，避免錯誤發生。

