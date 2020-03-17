# Стиль кода в языке C#
Требования к стилю кода на языке C#
## Стиль именования
### Таблица стилей именования
| Элемент | Стиль именования  |
| ------------ | ------------ |
| Типы и с пространства имён | **UpperCamelCase** |
| Интерфейсы | **IUpperCamelCase** |
| Типы-параметры | **TUpperCamelCase** |
| Методы | **UpperCamelCase** |
| Свойства | **UpperCamelCase** |
| События | **UpperCamelCase** |
| Локальные переменные | **lowerCamelCase** |
| Локальные константы | **lowerCamelCase** |
| Параметры | **lowerCamelCase** |
| Поля (не private) | **UpperCamelCase** |
| Поля (private) | **_lowerCamelCase** |
| Поля (static private)  | **_lowerCamelCase** |
| Константные поля (не private) | **UpperCamelCase**  |
| Константные поля (private) | **UpperCamelCase** |
| Поля (static readonly private) | **UpperCamelCase** |
| Поля (static readonly, не private) | **UpperCamelCase** |
| Элементы перечислений | **UpperCamelCase** |
| Локальные функции | **UpperCamelCase** |
| Прочее |  **UpperCamelCase** |

### Примеры с наиболее частыми элементами
Пространство имен, интерфейс, методы, типы-параметры, свойства:

```C#
    namespace EntropyCalculator.EntropyAnalyzers
    {
        interface IAnalysisResult<in T>
        {
            int GetCount(T value);
            double GetProbability(T value);
            int Length { get; }
            int TotalSumm { get; }
            void Add(T value);
            void Add(T value, int count);    
            double Entropy { get; }
        }
    }
```
	
Пространство имён, класс, приватное поле, свойства, индексатор, приватные и публичные методы, локальные переменные:
```C#
    namespace EntropyCalculator.EntropyAnalyzers
    {
        public class EntropyAnalysisResults<T> : IAnalysisResult<T>
        {
            private List<T> _valuesList;
            private List<int> _countList;
    
            public EntropyAnalysisResults()
            {
                ...
            }
    
            public EntropyAnalysisResults(IList<T> values, IList<int> countList)
            {
                ...
            }
    
            public int TotalSumm => GetCountListSumm();
			
	    public int Length => _valuesList.Count;
    
            public int this[T value] => GetCount(value);
			
	    public double Entropy => CalculateEntropy(2);
    
            public void Add(T value)
            {
                int index = _valuesList.IndexOf(value);
                ...
            }       
    
            public int GetCount(T value)
            {
                ...
            }            
    
            private int GetCountInternal(T value)
            {
                ...
            }
    
            private double CalculateEntropy(int logBase)
            {
               ...
            }
        }
    }
```