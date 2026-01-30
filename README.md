def sum_negative_between_max_min(arr):
    """
    Находит сумму отрицательных элементов, расположенных строго между 
    максимальным и минимальным элементами массива.
    
    Параметры:
        arr (list): одномерный список чисел
    
    Возвращает:
        int/float: сумма отрицательных элементов между max и min;
                     0, если между ними нет элементов или нет отрицательных
    """
    if len(arr) < 2:
        return 0

    max_val = max(arr)
    min_val = min(arr)
    max_idx = arr.index(max_val)
    min_idx = arr.index(min_val)

    # Определяем границы участка «между»
    if max_idx < min_idx:
        start, end = max_idx + 1, min_idx
    else:
        start, end = min_idx + 1, max_idx

    if start >= end:
        return 0

    return sum(x for x in arr[start:end] if x < 0)



# Пример использования
if __name__ == "__main__":
    test_array = [5, -1, -4, 2, -5, 6, -2, 0]
    result = sum_negative_between_max_min(test_array)
    print(f"Сумма отрицательных между max и min: {result}")
